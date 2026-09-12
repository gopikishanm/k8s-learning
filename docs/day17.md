## Day 17

### Server Side Apply Kubernetes

When you run `kubectl apply -f`, the work always happens on the client side. Adding the `--server-side` flag moves that work to the server instead, which is what we call server-side apply (SSA).

A Kubernetes object is shared state. A single deployment can be changed by `kubectl`, `helm`, `argocd`, `webhooks`, and any of the built-in controllers.

A plain `kubectl apply` uses client-side apply (CSA). During this operation, `kubectl` makes multiple API calls to create a resource. To decide the final manifest, it performs a three-way merge across three sources: the last-applied configuration, the live manifest, and your current YAML. It then sends the result to the `api-server`.

With server-side apply, `kubectl` does not build the patch locally. Instead, it sends the desired state to the `api-server`, and the server decides what needs to change.

Under SSA, the `api-server` records which manager owns each applied field. A manager is identified by name, such as `helm`, `argocd`, or `kubectl`.

SSA relies on ownership-based merging. It looks at who declared what and makes decisions from there. For example, if you try to update the replicas of a deployment that was created with `kubectl` using a tool like `helm`, you get an explicit error explaining that the field has different owners. On the client side, these conflicts are resolved automatically and no error appears.

Helm adopted SSA by default for new releases after shipping Helm 4 in November 2025.

### Rebuilding a HIPAA CI/CD pipeline

Running HIPAA-compliant applications means embedding security controls at every step, from building the app all the way to running it in production.

The key steps are:

- Every image built is signed with Cosign using KMS-backed keys.
- All images carry a SLSA Level 3 provenance attestation that a downstream consumer can verify.
- Admission controllers running on Kubernetes reject any image without a valid Cosign signature.
- Security scanning happens during the build phase. Tools such as Snyk, SonarQube, and Trivy can scan application code.
- Every build produces a software bill of materials (SBOM) in SPDX format, signed alongside the image.
- Each build step emits structured JSON that is stored in an S3 evidence bucket.

### Benchmarking LLM Inference with Production Agent Traces

Inference Perf is a Kubernetes SIG tool for benchmarking GenAI inference. It handles over 10,000 QPS and reports a full set of metrics, including TTFT, TPOT, ITL, throughput, and goodput.

The main challenge with LLM inference today is figuring out which configuration to use for complex agentic workloads.

- Determine which serving configuration or provider performs better for a specific workload. For example, `llm-d` (a Kubernetes-native distributed inferencing framework) offers prefix cache-aware routing, KV-cache offloading, and disaggregated prefill/decode. It specifically targets long shared prefixes and large contexts, so it is not recommended for testing single-request benchmarks.
- Measure true end-to-end latency and the concurrency you can actually achieve.

Inference Perf supports LLM benchmarking using synthetic load, simulated conversations, and production trace replay.

The end-to-end workflow has the following stages:

- **Capture agent traces:** Collect them from local agents, or use existing datasets.
- **Build replay graphs:** Inference Perf loads the traces, extracts the LLM spans, and constructs a DAG for each session.
- **Replay:** Sessions are dispatched concurrently against the LLM endpoint.
- **Report:** Per-request metrics (TTFT, TPOT, ITL, throughput) and session-level metrics (end-to-end workflow latency, success rate) give you both micro and macro views of performance.

### Local Platform Engineering using vind, Sveltos and ArgoCD

Managing multiple clusters for different teams, each with its own customizations, is always a challenge as configurations keep changing. `Sveltos` solves this with a `ClusterProfile`: you define it once and say "deploy this to every cluster with this label." That lets you group clusters into batches and roll out a change while keeping the blast radius under control.

`Sveltos` runs on a management cluster and watches all the other clusters. Its `drift detection` catches any change applied manually and corrects it.

The trade-off is that this setup is a single point of control. If it goes down, nothing gets deployed or reconciled. And if secrets on the management cluster are compromised, the attacker gains access to every cluster.

### References

- [Server Side Apply Kubernetes](https://learnkube.com/server-side-apply-kubernetes)
- [Rebuilding a HIPAA CI/CD pipeline](https://dev.to/stonebridgetechsolutions/rebuilding-a-hipaa-cicd-pipeline-signed-promotion-opa-admission-and-audit-grade-evidence-39p3)
- [Benchmarking LLM Inference with Production Agent Traces](https://medium.com/inference-perf/benchmarking-llm-inference-with-production-agent-traces-f47f7f994aff)
- [Local Platform Engineering using vind, Sveltos and ArgoCD](https://itnext.io/local-platform-engineering-on-your-laptop-vind-sveltos-and-argocd-2b3e1341ebe7)