## Day 19

### Hardening Container Storage

Kubernetes v1.37 adds two alpha features that let you lock down writable volumes from inside the pod spec: `bindMountOptions` on a volume mount, and `mode` on an `emptyDir` volume. Both are opt-in and both are Linux-only.

#### The problem

A container with a read-only root filesystem is not actually safe if it has any writable volume attached. By default the runtime bind-mounts volumes without `noexec`, `nosuid`, or `nodev`, so a compromised process can download a binary into `/tmp`, `chmod +x` it, and run it. The read-only root filesystem never comes into play.

`emptyDir` is the worst offender because it is the most common writable volume and it is created with a hardcoded `0777` mode. Every process in the pod can read, write, and delete everything in it, no matter who created the file. That means one container in a multi-container pod can wipe another container's files, and `/tmp` does not behave like a normal Unix `/tmp` because the sticky bit is missing.

PersistentVolumes do have `mountOptions`, but those are filesystem-level flags applied by the CSI driver on the node. They do not reliably become bind-mount flags inside the container, so they were never a real answer to this.

#### What the two features do

- `bindMountOptions` — a list on a `volumeMount` that sets bind-mount flags (`noexec`, `nosuid`, `nodev`) for that mount inside the container. Works with `emptyDir`, PersistentVolumes, CSI volumes, projected volumes, ConfigMaps, Secrets, and more. Image volumes are the one exception.
- `emptyDir.mode` — sets the Unix permission mode used when the `emptyDir` directory is created, e.g. `0750` for owner/group only, or `01777` to add the sticky bit. Works with all `emptyDir` mediums: disk, `Memory` (tmpfs), and `HugePages`.

The sticky bit is the key trick for shared scratch space: with `01777`, anyone can create files in the directory, but only the file's owner (or root) can delete or rename them.

#### How to use it

Mount a scratch volume with execution and setuid disabled:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened-bindmount-pod
spec:
  os:
    name: linux
  containers:
    - name: hardened-app
      image: alpine:latest
      command: ["sleep", "3600"]
      securityContext:
        readOnlyRootFilesystem: true
      volumeMounts:
        - name: temp-storage
          mountPath: /tmp
          bindMountOptions:
            - noexec
            - nosuid
  volumes:
    - name: temp-storage
      emptyDir: {}
```

Give a shared `emptyDir` normal `/tmp` semantics:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened-emptydir-pod
spec:
  os:
    name: linux
  containers:
    - name: app-container
      image: alpine:latest
      command: ["sleep", "3600"]
      volumeMounts:
        - name: shared-tmp
          mountPath: /tmp
  volumes:
    - name: shared-tmp
      emptyDir:
        mode: 01777
```

#### Verifying it works

Exec into the pod and try to break out of the intended behaviour.

```bash
kubectl exec -it hardened-bindmount-pod -- sh
cd /tmp
echo '#!/bin/sh' > test.sh
echo 'echo "Executing untrusted code..."' >> test.sh
chmod +x test.sh
./test.sh
# sh: ./test.sh: Permission denied
```

The file exists and is executable, but the kernel refuses to run it because `MS_NOEXEC` is set on the bind mount.

```bash
kubectl exec -it hardened-emptydir-pod -- sh
ls -ld /tmp
# drwxrwxrwt ... /tmp   <- the 't' is the sticky bit
su -s /bin/sh -c "touch /tmp/guest_file" guest
su -s /bin/sh -c "rm /tmp/guest_file" nobody
# rm: can't remove '/tmp/guest_file': Operation not permitted
```

#### Things to know

- **Defaults are unchanged.** Omit the fields and you get the old behaviour, including `0777` on `emptyDir`.
- **Runtime support matters for `bindMountOptions`.** The container runtime must support the CRI `mount_options` field and advertise it via `runtimeFeatures`. The scheduler uses node-declared features to avoid placing the pod on an incompatible node, and the kubelet rejects the pod rather than silently dropping the flags. `emptyDir.mode` needs no runtime support.
- **Not the same as PV `mountOptions`.** PV options are applied by the CSI driver at the storage layer; `bindMountOptions` are applied by the runtime at the bind mount inside the container. Different layers, no conflict.
- **`fsGroup` wins.** If the pod security context sets `fsGroup`, the group permissions it applies override `emptyDir.mode`, the same way it overrides `defaultMode` on Secret and ConfigMap volumes.
- **Linux only.** `bindMountOptions` has no effect on Windows nodes, and `mode` is skipped there too.
- **Version skew.** If the API server has `EmptyDirVolumeMode` enabled but the kubelet does not, the field is accepted and ignored, falling back to `0777`.
- **Feature gates (alpha in v1.37).** Enable `VolumeBindMountOptions` and `EmptyDirVolumeMode` on both the API server and the kubelet.

#### Why it matters in practice

- **No privilege escalation from writable mounts.** Even with a compromised app and a read-only root filesystem, a downloaded payload cannot be executed.
- **Safe shared workspaces.** CI/CD pods with a builder and a sidecar logger can share a volume without one container deleting the other's artifacts.
- **Least privilege for app data.** A database pod can set `0750` so only its own user and group can touch the temp storage, keeping sidecars out.

### Rethinking Container Image Distribution

A cold start is the time between "the scheduler picked a node" and "the process is serving requests". For ML workloads that gap is dominated by one thing: pulling the image. The write-up argues the real culprit is not the network but the image format itself, and that lazy, chunk-level distribution fixes it.

#### The problem

Modern ML images are huge. Once you add CUDA libraries, Python dependencies, and serving code, a PyTorch image is routinely 7–13 GB. The OCI format requires every byte of every layer to be downloaded, verified, and unpacked before the container process can start. There is no partial start and no streaming.

That format is inherited history. `tar` was written in 1979 for sequential magnetic tape, `gzip` in 1992 for streaming compression, and Docker in 2013 reused `tar.gz` because it was available and understood. The OCI spec then standardised it. So a format built for one-directional tape reads is still what packages a 20 GB image in 2026.

The consequences compound:

- **No random access.** A gzip stream must be decompressed from the beginning. Need one 4 KB config file at the end of a 200 MB layer? You decompress all 200 MB.
- **Deduplication only at layer granularity.** Change one byte in a layer and the whole layer hash changes, so the entire layer is re-downloaded and re-stored.
- **No cross-layer deduplication.** The same file in two layers is invisible to the distribution system, and compression makes identical content produce different bytes in different tar contexts.
- **Deleted files are not free.** A deletion is a whiteout marker in the upper layer; the original data still sits in the lower layer, still gets pulled, still takes disk.
- **Sequential unpacking.** Layers download in parallel but unpack one at a time. Parallelising just the unpack step on a 5.4 GB image reportedly cut pull time from 120 s to 40 s.

The 2016 Slacker paper (USENIX FAST) quantified the waste: pulling accounts for 76% of container start time, but only 6.4% of the downloaded data is ever read. Scale that to a 10 GB image and you download 10 GB so the container can touch roughly 640 MB at startup.

#### What the approach does

Instead of "download everything, then start", the model is "learn the filesystem layout, start immediately, fetch file content as it is read".

The image is split into two parts:

- **A metadata index** — a small binary file describing the whole filesystem tree: every directory, file name, permission bit, symlink target, and where each file's data lives. Typically hundreds of kilobytes, so it pulls in milliseconds.
- **Data blobs** — the actual file content, split into fixed-size chunks (usually 1 MB), each compressed independently with `zstd`, and packed sequentially into blobs.

Each chunk is identified by the SHA-256 of its uncompressed content. Identical chunks produce identical digests no matter which file, layer, or image they came from, so deduplication happens at chunk level rather than layer level. Only genuinely new chunks are transferred.

The index records, per chunk, the digest, which blob holds it, the byte offset, and the compressed size. That is enough to issue a precise HTTP `Range` request for exactly the bytes needed.

#### How it works

A container is just a Linux process pointed at a root directory with `pivot_root`. It only makes ordinary syscalls (`open`, `read`, `stat`) and does not care where the bytes come from. So anything that answers those syscalls correctly can serve the filesystem — local disk or a registry on the other side of the world.

Two ways to serve it:

- **FUSE (userspace daemon).** The kernel FUSE driver forwards filesystem operations to a daemon that looks up the chunk map, checks the local cache, and fetches on a miss. Simple and portable, but every read costs two kernel/userspace context switches, landing around 70–76% of native ext4 throughput on I/O-bound work.
- **In-kernel EROFS + fscache.** EROFS (merged in Linux 5.19) with the fscache subsystem keeps cache hits entirely in-kernel: page cache straight to the process, no daemon in the hot path. On a miss, fscache asks a userspace daemon to fetch the chunk, write it to cache, and wake the waiting process. This reaches 85–93% of ext4 on I/O benchmarks, matches ext4 on real workloads like kernel compilation, and is about 1.8x faster than ext4 on metadata operations because its on-disk layout is more compact.

Building such an image starts normally: same Dockerfile, same `docker build`. A conversion step then unpacks the resulting OCI layers, walks the files, splits them into ~1 MB chunks, compresses each with `zstd`, hashes them, and writes the index plus data blobs.

#### Measuring the difference

The comparison covered three startup modes on the same workload:

1. **Traditional OCI pull** — download and unpack everything before start.
2. **Lazy pull** — fetch metadata first, load file data on demand.
3. **Lazy pull + background prefetch** — on-demand reads plus prefetch to warm the rest of the image.

The test image was 4.87 GB (`nvidia/cuda:12.1.1-runtime-ubuntu22.04`), the registry ran locally to remove network variance, the instance was an AWS `g6.12xlarge`, and the workload was time to first inference with `stabilityai/stable-diffusion-2-1`.

Container start time alone is a misleading metric: the traditional path must move 4.87 GB while the lazy path only needs a ~15 MB metadata bootstrap. The meaningful number is time to first inference. Lazy containers take slightly longer between start and inference because some reads trigger fetches, but that penalty is small next to the pull time avoided, and prefetching shrinks it further by warming data while the app initialises.

#### Things to know

- **The format is the bottleneck, not just bandwidth.** Faster networks help, but they do not remove the "all bytes before start" constraint.
- **Chunking changes the dedup unit.** Layer-level dedup only helps when a whole layer is byte-identical; chunk-level dedup helps whenever any 1 MB region repeats, which is common across base OS packages, Python runtimes, and system libraries.
- **Integrity is continuous.** Chunks are content-addressed and verified on read, so a partially fetched image is still trustworthy.
- **No new registry required.** The design works with existing registries and tooling by using standard HTTP range requests.
- **The filesystem layer matters.** FUSE is easier to operate; EROFS + fscache is faster. The gap is real for I/O-heavy ML startup.
- **This is not a Kubernetes feature.** It is a distribution and runtime design; Kubernetes only sees a container that becomes ready sooner.

#### Why it matters in practice

- **Latency-sensitive AI.** Voice agents and realtime avatars fail on seconds of silence, so shaving the pull out of the critical path is the difference between a usable product and a broken one.
- **Spiky autoscaling.** When traffic spikes and new GPU nodes come up, the cluster has capacity but the workload is not ready. Faster startup means the capacity is actually usable.
- **Cost.** Short-lived, bursty GPU capacity only pays off if spin-up is fast; slow pulls force over-provisioning to hide the delay.

### Multi-Region Node Outage from an Unattended systemd Upgrade

A post-incident write-up of roughly 63 Kubernetes nodes across seven regions going unreachable at once, with no deployment or config change to blame. The root cause turned out to be a default OS behaviour quietly breaking the CNI, and the investigation was done with an LLM as a log-forensics assistant.

#### The issue

Nodes became completely unreachable: no ping, no SSH. Console access still worked, but the node could not reach its own default gateway. From the cluster's view the nodes were `NotReady` and pods sat in `Unknown`. A hard reboot fixed each one immediately.

The confusing part was the shape of the failure. There was no deployment, no config change, and no scheduled maintenance. It appeared independently in regions of different sizes, which initially looked like unrelated coincidental hardware faults. It was not — it was one correlated failure across the whole fleet.

#### What was diagnosed

The trigger was an unattended OS package upgrade. The daily `apt` upgrade job had automatically upgraded the `systemd` package, and the post-install hook ran `systemctl daemon-reexec`, causing PID 1 to re-execute itself.

That re-exec restarted `systemd-networkd`. On restart, `systemd-networkd` rescans every network interface and claims ownership of anything it has not been explicitly told to leave alone. At boot this is harmless, because the CNI's interfaces do not exist yet. But after a mid-life restart they do exist, so `systemd-networkd` silently took over `cilium_host`, `cilium_net`, `cilium_vxlan`, and the `lxc*` veth pairs.

From there the cascade was short:

- Interface state no longer matched the CNI's BPF maps.
- The routing table drifted away from what the CNI expected.
- The primary interface lost its DHCPv6 lease.
- etcd peer connections timed out, and the node isolated itself.

The reason it hit many regions at once is a default: the daily upgrade timer ships with a randomised delay of up to 60 minutes. Every node built from the same image, with the same timer defaults, pulled the same package inside the same hourly window. Same image plus same timer equals a fleet-wide correlated failure by design.

#### How it was identified

The runtime state was gone after reboot. All that remained was about a week of rotated OS logs — `kern.log`, `syslog`, `dmesg` — with the main syslog alone over 200 MB and hundreds of thousands of lines. The failure window was unknown and there was no change event to anchor on.

An LLM was used as a reasoning partner, not an autonomous agent: it proposed commands, engineers reviewed and ran every one, and every conclusion was checked against vendor documentation. The investigation narrowed in five steps:

1. **Orient in time.** Start with `kern.log`, the most reliable source for timing. The first read showed a 32-hour gap in kernel messages — the node had actually died the night before it was noticed, not that morning. That single observation reset the whole search window.
2. **Find the exact minute.** Instead of reading linearly, bucket error counts per minute with `awk` over the narrowed range. Errors went from 3 per minute to 247 to over 1,100 in under two minutes, pinning the failure to a specific minute.
3. **Read only the critical slice.** With the minute known, read just the ~50 lines around it out of the 200 MB file. That slice contained the whole story in an 11-second span: the daily upgrade starting, `systemd[1]: Reexecuting.`, `systemd-networkd` restarting, the CNI interfaces coming `Link UP` under `systemd-networkd`'s control, the DHCPv6 lease lost, and then an etcd peer `i/o timeout`.
4. **Form a hypothesis and verify it.** The re-exec line was identified as the trigger and the interface-ownership cascade as the mechanism. The explanation was cross-checked against the CNI's own documentation on `systemd-networkd` interference before being accepted.
5. **Confirm in a second region.** One node is not enough for a fleet-wide conclusion. Searching an independent region's logs found the identical sequence — same `systemd` version, same order of events, different node and timestamp. Only then was it treated as a real pattern.

The whole session took under an hour, against a realistic full working day for manual analysis.

#### The resolution

Two layers, containment first and prevention second.

Mark the CNI's interfaces as unmanaged so `systemd-networkd` can never claim them again:

```ini
# /etc/systemd/network/10-cilium.network
[Match]
Name=lxc* cilium_host cilium_net cilium_vxlan
[Link]
Unmanaged=yes
```

```bash
sudo systemctl reload systemd-networkd
```

Then stop critical packages from being upgraded out from under a running node, either by blacklisting them in the unattended-upgrades config:

```text
Unattended-Upgrade::Package-Blacklist {
  "systemd"; "libsystemd*"; "systemd-networkd"; "linux-image*";
};
```

or, for production nodes, by disabling the daily upgrade timer entirely and patching through a controlled pipeline: rebuild the node image, drain a small canary set, validate CNI and etcd health, then roll forward region by region.

#### Things to know

- **`daemon-reexec` looks harmless.** It is PID 1 re-executing itself, but it restarts dependents like `systemd-networkd` at a moment when CNI interfaces already exist.
- **`Unmanaged=yes` is baseline, not hardening.** Treat it as mandatory for `cilium_*` and `lxc*` interfaces on any node using `systemd-networkd`.
- **Defaults correlate at fleet scale.** The same image, timer, and repo will trigger the same failure on every node in the same hour. Stagger patches and use canaries.
- **Monitoring can go dark.** If observability runs on the nodes that fail, you learn about the outage from users rather than alerts. Design for that failure mode.
- **Sanitise before using a model.** Mask internal IPs and hostnames, work on offline copies, use OS-level logs only, and check the organisation's AI usage policy first.
- **The model did not solve it.** It compressed the search: pick the log source, bound the window, find the anomaly, isolate the slice, spot the repeat, propose hypotheses. Engineers still executed, verified, and decided.

#### Why it matters in practice

- **Default OS behaviour is not safe for specialised workloads.** A stock distro setting silently undermined the CNI, which had no way to defend itself.
- **Correlated failure is the real risk.** Individual node faults are routine; 63 nodes failing in the same hour because they share an image and a timer is a design problem.
- **Log forensics is a search problem.** Huge files with sparse signal reward narrowing the window first and reading narrowly, not reading more.

#### Checking your own fleet

```bash
# Is systemd-networkd managing the CNI's interfaces?
networkctl status cilium_host cilium_net cilium_vxlan

# Is the daily upgrade timer active?
systemctl list-timers | grep apt-daily

# When was systemd last upgraded?
grep -i "install systemd:" /var/log/dpkg.log*
```

If those interfaces report as managed and the upgrade timer is active, the same trap is one re-exec away.

### References

- [Hardening Container Storage](https://kubernetes.io/blog/2026/09/16/kubernetes-v1-37-hardening-container-storage/)
- [Rethinking Container Image Distribution](https://cerebrium.ai/blog/rethinking-container-image-distribution-to-eliminate-cold-starts)
- [How AI Helped Find the Root Cause of a Multi-Region Kubernetes Outage](https://medium.com/trendyol-tech/how-ai-helped-us-find-the-root-cause-of-a-multi-region-kubernetes-outage-01313454eb94)