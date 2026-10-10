## Day 18

### Google Cloud Spanner as an etcd Replacement

Every write to etcd increments a single global integer. While this happens, the row stays locked and every transaction has to wait its turn. At large scale, that waiting becomes a real bottleneck.

The GKE team solved this with Google Cloud Spanner in a proprietary solution. The key idea is simple: use timestamps as revisions instead of an integer. Spanner offers `PENDING_COMMIT_TIMESTAMP()`, a TrueTime-based timestamp that is assigned at commit time and is unique and strictly increasing across all transactions.

### Distributed Consensus at Scale in GKE

Most microservices are stateless. Instead of holding state themselves, they rely on a centralized service to manage it for them.

Distributed consensus is how multiple independent computers (or nodes) in a network agree on a single value, data state, or course of action, even when some nodes fail or the network slows down.

Apache ZooKeeper is a battle-tested way to achieve distributed consensus, but it is fundamentally limited by disk I/O.

The earlier Paxos algorithm was designed to reach consensus across a network of unreliable processors. ZooKeeper uses a specialized protocol derived from Paxos called the ZooKeeper Atomic Broadcast (ZAB) protocol.

Google Cloud Z4D instances are built to handle massive, I/O-intensive workloads.

### Volcano for AI Workload Scheduling

Kubernetes' default schedulers use a `first-come, first-served` approach, which works well for APIs. Modern AI workloads, however, run as multiple pods that need to start and communicate at exactly the same time.

AI workloads usually need all of their pods scheduled together, or not at all. The default scheduler places pods based on whatever capacity is available and then waits indefinitely for more capacity to free up before scheduling the rest. The result is wasted capacity.

Volcano solves this with a concept called gang scheduling, which allocates resources to a whole group of pods at once.

The following are its core components:

- Volcano Scheduler: The decision-making engine
- ControllerManager: The daemon that manages the lifecycle of Volcano-specific CRDs
- Admission Controller: Validates job configurations

### References

- [Google Cloud Spanner as etcd replacement](https://dev.to/n0rm4l/we-replaced-etcd-with-google-cloud-spanner-heres-what-happened-2e9a)
- [Distributed Consensus at Scale in GKE](https://hackernoon.com/distributed-consensus-at-scale-running-zookeeper-on-gke-with-local-ssd-z4d)