## Day 16

### Enterprise Multi-Cluster Management

Kubernetes has become the standard way to deploy APIs. At a large enterprise, microservices often grow into a sprawl: one cluster per tenant, each with its own rollout process. That approach quickly turns infrastructure management into a nightmare.

`vcluster` offers a simpler path. It runs a Kubernetes cluster inside a namespace, complete with its own API server and etcd, while still using the worker nodes of the host cluster to run pods. This lets you isolate tenants cleanly at the namespace level.

`Kargo GitOps` handles application updates across environments. It works with `stages` (your environments) and `freights` (a commit ID, a version, or a set of Helm charts) so that changes can be promoted safely using GitOps principles.

Using `vcluster` removes the overhead of running many physical EKS clusters, which cuts costs. It also keeps tenant workloads fully isolated from one another and shrinks the blast radius when something goes wrong.

### Securing CI/CD Pipelines Lessons from Cilium

Cilium is a networking solution built for Kubernetes pods. Because it runs at the kernel level, it is critical to keep malicious code out of its codebase.

Here are some recommendations for any open-source project that runs CI/CD on GitHub Actions:

- Only verified organization members can trigger builds from PR comments, and only for an explicit allow-list of workflows.
- Trusted code is loaded from the base branch, while the PR code is passed in as build context for the Docker build.
- Any change under `.github/` requires review from the security-focused CI team.
- CI dependencies are pinned by `@sha256` digest. `Renovate` pins the digests and picks up new releases after a 5-day delay.
- CodeQL enforces explicit `permissions:` on every workflow.
- Every release is signed with `Sigstore Cosign` so consumers can verify the image.

Cilium keeps an eye on the `GitHub 2026 Actions Security Roadmap` to make continuous improvements.

### Kubernetes SPDY to Websockets

Four `kubectl` commands need a connection that stays open and streams data as it arrives:

- `kubectl exec`
- `kubectl port-forward`
- `kubectl attach` — unlike `exec`, this attaches to a process that is already running
- `kubectl cp`

Kubernetes moved away from SPDY because of proxy compatibility issues. SPDY is now obsolete, and WebTransport is still in the draft stage.

### References

- [Enterprise Multi-Cluster Management](https://taofeekaoyusuf.medium.com/architecting-next-generation-infrastructure-enterprise-multi-cluster-management-using-rancher-fd024a400c87)
- [Securing CI/CD Pipelines Lessons from Cilium](https://cilium.io/blog/2026/05/06/securing-cicd-open-source-lessons-from-cilium/#separating-trusted-and-untrusted-code-in-ci)
- [Github 2026 Actions Security Roadmap](https://github.blog/news-insights/product-news/whats-coming-to-our-github-actions-2026-security-roadmap/)
- [Kubernetes SPDY to Websockets](https://kftray.app/blog/kubernetes-spdy-to-websockets)