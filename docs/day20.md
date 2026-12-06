## Day 20

### Eliminating Shared Production Kubeconfigs

A kubeconfig is usually treated as a convenience file — "just the cluster address". It is not. If it carries a client certificate or a token, the file *is* a production credential, and every copy of it logs in as the same person.

#### What the file actually contains

A kubeconfig has three parts: a cluster entry (API server URL plus the CA needed to verify it), a user entry (the credential), and a context that joins the two.

The user entry is the dangerous part. It holds either:

- `client-certificate-data` and `client-key-data` — a working X.509 certificate and its private key, or
- `token` — a bearer token, often a ServiceAccount token.

The `name:` field on the user entry is just a label. It grants nothing. The real identity comes from the certificate: the API server reads the certificate's Common Name as the username and its Organization as the group. A certificate with `CN=system:admin` and `O=system:masters` authenticates as cluster admin, and `kubectl auth can-i '*' '*' --all-namespaces` answers `yes` for anyone holding a copy.

So copying the file copies the login, not the address.

#### Why this is hard to undo

Each credential type fails differently when you try to remove access.

**Client certificates cannot be individually revoked.** Kubernetes has no list of cancelled client certificates. A certificate is accepted as long as it is signed by a trusted CA and has not expired. Deleting the `CertificateSigningRequest` that produced it only deletes the record of the request — the signed certificate keeps working until `notAfter`.

**RBAC can stop an ordinary identity, but not distinguish copies.** If a certificate maps to `alice` in group `platform-admins`, deleting the ClusterRoleBinding removes her permissions immediately. But if five people hold copies of Alice's kubeconfig, all five are `alice`, so the binding is all-or-nothing. RBAC authorises an identity it has already authenticated; it cannot tell which human is behind it.

**`system:masters` bypasses RBAC entirely.** No RoleBinding or ClusterRoleBinding can restrict it. The only ways out are waiting for expiry or removing the signing CA from the API server's trust list — which means rotating the CA for the whole cluster, invalidating every other client that trusts it (kubelet, kube-proxy, controller, and so on) and forcing a restart of every server and agent.

**ServiceAccount tokens are all-or-nothing too.** A short-lived token limits the blast radius, but you still cannot revoke one copy. Deleting and recreating the ServiceAccount changes its UID and invalidates every token issued under the old UID — all copies at once. There is also a short delay: the API server caches the authentication result for roughly ten seconds, so a deleted token can still be accepted briefly.

The pattern is consistent: shared credentials can only be revoked wholesale, and the delay is bounded by the credential's lifetime.

#### The fix: don't put the secret in the file

Swapping one shared secret for another does not help. The real fix is to stop storing a credential in the kubeconfig at all.

The `exec` field does this. Instead of a certificate or token, the user entry holds a *command*:

```yaml
users:
  - name: production-oidc
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1
        command: kubelogin
        args:
          - get-token
          - --oidc-issuer-url=https://login.example.com
          - --oidc-client-id=kubectl
        interactiveMode: IfAvailable
```

The file now contains an issuer URL, a client ID, and a command — login instructions, not login details. When `kubectl` needs a credential, it runs the plugin, which signs in whoever is at the keyboard through the company identity provider and returns a short-lived token with an expiry timestamp. `kubectl` reuses it until it expires or the API server returns `401`, then asks the plugin again.

On the cluster side, the API server must trust the issuer and client ID and map a token claim (commonly `email`) to a username. Those are API server flags, not kubeconfig settings.

The payoff is that two engineers with two kubeconfigs are two different identities to the API server, not two copies of one. They get separate RBAC permissions and separate audit log entries.

#### What offboarding looks like

Disabling an account in the identity provider stops that person from getting a *new* token. It does not invalidate the token already in their cache — the API server can verify a signed token without calling the provider. So access ends when the current token expires, not the moment the account is disabled.

That is the trade-off: a bounded delay for one person, instead of an all-or-nothing revocation for everyone. Short token lifetimes shrink the delay; extra revocation checks can remove it entirely.

#### Things to know

- **Treat any kubeconfig with a certificate or token as a production credential.** Store it, share it, and audit it accordingly.
- **The user `name:` is a label.** Identity comes from the certificate's CN/O or from the token's claims.
- **Revocation is always wholesale.** Deleting a CSR does nothing, RBAC removes permissions from an identity rather than from one holder, `system:masters` ignores RBAC entirely, and CA rotation invalidates every client trusting that CA.
- **ServiceAccount deletion is delayed.** Expect roughly ten seconds of cached authentication after the delete returns.
- **`exec` plugins run real programs.** A kubeconfig from an untrusted source can execute code on your machine — review the `command` and `args` before using it.

#### Why it matters in practice

- **Attribution.** Shared credentials make audit logs useless: every action is the same username.
- **Least privilege.** One shared admin certificate forces everyone to be admin, because permissions cannot be split.
- **Blast radius.** A leaked copy is indistinguishable from the legitimate holder, and cannot be cancelled alone.

### SSO-Backed kubectl Access Across Multiple Clusters

Once every engineer signs in with the company identity provider, the next question is what a single login token is allowed to reach. If development, staging, and production all trust the same issuer *and* the same audience, one cached token opens all three. The fix is not more login servers — it is choosing the audience carefully.

#### The setup

Three clusters, one identity provider. Each API server is configured with the issuer URL it trusts, the public keys to verify signatures, and the list of audiences it accepts. Engineers use one kubeconfig with three contexts, each pointing at a different cluster but the same `exec` login plugin.

The plugin asks the identity provider for a token using a **client ID**. The provider puts that client ID into the token's `aud` (audience) claim. So the client ID in the kubeconfig decides which clusters will accept the resulting token.

#### Authentication before authorisation

The API server makes two decisions in a fixed order, and the order explains everything else:

1. **Authentication** — is this token acceptable? Check the signature against the issuer's keys, check `iss` matches a trusted issuer, check `aud` contains an accepted audience. Failure returns `401 Unauthorized`, and the request never becomes a Kubernetes identity.
2. **Authorisation** — now that we know who this is, may they do this? RBAC evaluates the mapped username and groups. Failure returns `403 Forbidden`, and the error message names the user.

That is why a `Forbidden` error still says `User "alice@example.com" cannot list resource "pods"` — the cluster had already accepted the token and mapped it to Alice before RBAC said no. A `401` means the cluster never got that far.

#### One shared audience

If all three contexts use the same client ID, the plugin caches one token and reuses it everywhere. `kubectl auth whoami` returns Alice's email from development, staging, and production alike.

RBAC still applies per cluster, so the same token can read and delete in development, read only in staging, and do nothing in production. That looks safe, but it is not the boundary you want: the token *authenticated* to production. Anyone who copies it from Alice's workstation can authenticate as Alice to production until it expires, and then only RBAC stands in the way.

#### Separate audiences

Give each cluster its own client ID — `kubectl-development`, `kubectl-staging`, `kubectl-production` — and list only the matching one in each API server's authentication configuration. The identity provider is unchanged; only the accepted audience list differs.

Now a development token gets `200` from development and `401 Unauthorized` from staging and production. The rejection happens during authentication, before any username is mapped, so the error no longer names Alice. A copied development token is useless against production.

The API server config that drives this is small:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AuthenticationConfiguration
jwt:
  - issuer:
      url: https://login.example.com
    audiences:
      - kubectl-production
    audienceMatchPolicy: MatchAny
    claimMappings:
      username:
        claim: email
        prefix: ''
```

`MatchAny` means one matching audience is enough. `claimMappings` is what turns the token's `email` claim into the Kubernetes username — and it only runs after the issuer, signature, and audience checks pass.

#### The kubeconfig trap

Separate audiences mean one user entry per audience, because each entry carries its own `--oidc-client-id`. That introduces a subtle failure when kubeconfigs are merged.

Kubeconfig merging keeps the **first** value for a duplicate key. If the development file and the staging file both name their user entry `oidc`, merging them keeps development's `oidc` and silently drops staging's. The staging context survives, still points at the name `oidc`, and therefore requests a *development* token. Staging rejects it with `401`, and the context name looks perfectly correct.

The fix is to give every user entry a unique name (`oidc-development`, `oidc-staging`, `oidc-production`) and point each context at the matching one.

#### Choosing a layout

- **One shared audience** — simplest kubeconfig, one cached token, but a copied token authenticates everywhere.
- **Per-cluster audiences** — strongest separation, but three client IDs, three user entries, and three cached tokens per engineer.
- **Non-production plus production** — the usual compromise: development and staging share `kubectl-nonproduction`, production accepts only `kubectl-production`. Two tokens, and a copied non-production token cannot touch production.
- **A separate identity provider for production** — only when production must trust a different issuer and key set. It works, but adds another service to run, expose, rotate keys for, and monitor.

Pick the smallest number of audiences that keeps a copied token out of the clusters where it must not work.

#### Things to know

- **`aud` is the boundary, not RBAC.** RBAC decides what an identity may do; the audience decides whether the cluster recognises the identity at all.
- **The identity provider is shared; the accepted audience list is per cluster.** You rarely need a second login service.
- **Test both directions.** Before shipping a kubeconfig, verify one token against a cluster that must accept it and one that must reject it.

#### Why it matters in practice

- **Blast radius.** A stolen laptop or a copied token cache should not be a production credential.
- **Scale.** As clusters multiply, per-cluster audiences plus unique user entries keep the kubeconfig predictable instead of quietly wrong.

### SIGTERM Doesn't Mean "Stop"

A post-mortem style write-up of rebuilding liveness, readiness, and graceful shutdown for a high-throughput payments service. The core insight is small and easy to miss: `SIGTERM` is not an instruction to stop serving. It is an instruction to *start telling Kubernetes you are not ready, and keep serving until Kubernetes believes you*.

#### The issue

The service had one health endpoint, `/health`, which pinged the database. Kubernetes used it for **both** the liveness and the readiness probe. That single decision caused two unrelated-looking classes of incident.

**Incident A — a 40-second database blip became a multi-minute outage.** The database failed over briefly. `/health` returned 500. The liveness probe failed three times, so Kubernetes concluded the container was broken and killed it. The pod restarted cold — empty connection pools, cold caches — immediately tried the same sick database, failed again, and repeated. Across every pod, simultaneously. The restart storm also piled reconnection load onto a database that was already struggling. The service amplified the incident it was trying to survive.

**Incident B — every deploy dropped requests.** On rollout, Kubernetes sends `SIGTERM` and the process immediately shut down its HTTP server. But Kubernetes was still telling the rest of the cluster that the pod existed. The list of pod IPs behind a Service (the `EndpointSlice`) is cached per node and per sidecar proxy, and removing an entry propagates across the cluster over hundreds of milliseconds to seconds. During that window, load balancers kept sending traffic to a pod that had already stopped accepting connections — connection refused, 502/503. On a card-authorisation path, that is real declined transactions.

Both incidents share one root cause: **one signal was answering three different questions.**

#### What was diagnosed

Kubernetes has no single "health check". It has three probes, and each asks a different question with a very different consequence:

| Probe | Question | Failure consequence |
|---|---|---|
| Liveness | Is this process wedged? | **Restart** — violent, discards in-flight work, thundering-herd reconnects |
| Readiness | Should this pod receive traffic? | **Traffic removal** — cheap, instant, reversible |
| Startup | Has it finished booting? | Delays the other two; prevents slow starts being killed |

The rule that follows from this:

> **Liveness checks only things inside the process. Readiness checks the outside world.**

Liveness must never touch a database, cache, or downstream service. Readiness must check exactly those things. A database outage is not a reason to restart your process — restarting does not fix the database and destroys everything the process had usefully accumulated. It *is* an excellent reason to stop sending that pod traffic.

The deploy problem is the same mistake in a different place: treating `SIGTERM` as "stop now" instead of "stop being ready, then finish".

#### How it was fixed

**1. A dedicated health listener on its own port.** Health endpoints moved to a second HTTP server inside the same process, on a separate port from business traffic. Sharing a listener means the health endpoint inherits every failure mode of that traffic:

- **Saturation** — under load the request queue backs up, the probe waits in the same queue, times out, and Kubernetes restarts a pod that was merely busy, removing capacity exactly when it was needed.
- **Middleware** — request timeouts, tracing, panic recovery, tenancy resolution: each is a chance for a health check to fail for reasons unrelated to health.
- **Shutdown** — the killer. During graceful shutdown you deliberately stop accepting new connections on the app server, but you must keep answering probes until the very end. One listener cannot do both.

Hard constraint: the health listener must live in the **same process** as the application. Never a sidecar — a sidecar will happily return `200 OK` while the app beside it is dead. That is not a health check, it is a liar with good uptime.

**2. A loopback prober, because the health server is now isolated.** Since the health server no longer shares the app's listener, it actively probes the app over `localhost` on a short interval (500 ms) with a short timeout (1 s), and stores the result in memory. The probe target is the dumbest endpoint in the codebase — no DB, no cache, no downstream — just proof that the HTTP serving loop is answering.

Three details that matter:

- **Disable keep-alives.** Reusing one TCP connection means a broken *accept* loop can still look healthy on that one lucky socket. A fresh connection each time tests the path real clients use.
- **Start pessimistic.** Assume unhealthy until a real round trip succeeds. Otherwise there is a race where the pod advertises readiness for a few milliseconds before anything has verified it can serve.
- **Pessimism has a sharp edge.** If the prober's own config is invalid (typo'd URL, zero interval) and it just logs a warning and returns, nothing ever sets the flag again — readiness never passes and the pod silently never joins the load balancer. A one-character typo becomes an outage. Make that path fatal at startup or alert loudly.

The timing invariant: `prober interval (500ms) << prober timeout (1s) < kubelet probe period (5s)`. The internal loop must be an order of magnitude faster than the external probe, so when Kubernetes asks "are you alive?" the answer is already sitting in memory. **A probe handler reads a flag; it does not conduct an investigation.**

**3. State as atomic flags, not a mutex.** Probe handlers read shared state on a latency-critical path. A handler that can *wait* on a lock can be starved — and a starved liveness handler is indistinguishable from a dead process. That is a self-destruct button. Atomics read and write without any goroutine ever blocking.

**4. The order of checks is load-bearing.** Readiness evaluates cheapest-first:

1. **Draining?** Return 503 immediately — and deliberately skip dependency checks, because the answer is already known and asking would waste drain budget.
2. **Still booting?** Return 503. Cheap, and it does not count as a failure for the restart counter.
3. **Is our own serving loop alive?** In-memory flag set by the prober.
4. **Only now touch the network.** Most expensive check last.

Every early return is a network call not made. During a rollout hundreds of pods drain at once; if each ran a full dependency sweep on every readiness probe while draining, the database would be hammered with pointless pings at the exact moment the cluster is least stable.

Liveness, by contrast, has no database, no cache, no downstream, no I/O — just flags. And critically: **liveness returns 200 while draining.** Draining is a healthy state. If liveness failed during shutdown, Kubernetes would `SIGKILL` the container mid-drain and destroy the in-flight requests you were carefully finishing.

**5. Dependency checks run in parallel and bounded.** The readiness probe has a hard budget: the kubelet's `timeoutSeconds`. Five dependencies checked sequentially at up to a second each produces a probe that times out under exactly the partial-degradation conditions it exists to detect. So checks run concurrently, each with its own ceiling, and *all* failures are collected rather than short-circuiting. Total latency becomes `max(latencies)` instead of `sum`, and the 503 body names every failing dependency at once — a debuggable health check instead of `{"status":"error"}`.

**6. A circuit breaker for zombie pods.** Separating liveness from readiness creates a new failure mode: a pod whose connection pool is permanently corrupted. Liveness passes (the process runs, `/ping` answers), readiness fails forever, and Kubernetes does nothing — ever. That is a zombie: it counts against replica count, consumes memory and CPU, serves zero traffic, and sits there until a human notices.

The fix is a narrow, delayed coupling: sustained, uninterrupted readiness failure eventually escalates into a liveness failure and a restart. A single readiness success resets the counter, so a transient blip never trips it.

Two subtleties worth more than the mechanism:

- **The counter is driven by requests, not time.** `time-to-trip = threshold × kubelet readiness periodSeconds`. With a threshold of 60 and `periodSeconds: 5`, that is 5 minutes. Drop the period to 2 s to make draining more responsive and you have silently made the breaker trip in 2 minutes. Two independent clocks — the prober drives the in-memory flag, the kubelet drives the counter — and it is easy to reason from the wrong one.
- **Not every 503 is a failure.** The `draining` and `starting` branches return 503 *without* incrementing. A booting pod is not faulted and a draining pod is about to exit; counting those would mean every slow start and every deploy nudged the fleet toward self-inflicted restarts.

Also: if you alias an old endpoint to the new handler, it inherits the side effects — including ones added later. An external monitor polling an aliased `/health` feeds the same restart counter as the kubelet, multiplying the effective trip rate.

**7. Shutdown is a choreography, not a single call.** The order is the whole point:

1. **Set draining first, before anything else.** Readiness starts returning 503 immediately, so Kubernetes begins removing the pod from endpoints while it is still fully serving.
2. **Drain the business listener with a bounded timeout.** Stop accepting new connections, let in-flight handlers finish.
3. **Release resources.** Close caches, and release distributed locks and idempotency keys. This is correctness, not politeness: a key left "in flight" until TTL means a legitimate client retry landing on a healthy pod gets rejected as a duplicate of a request that never completed. An ungraceful exit creates a correctness problem, not just an availability one.
4. **Flush logs last**, or the story of the shutdown dies with the process.
5. **Shut the health server down last, on a detached context.** If the health server dies with the app, probes hit a closed port — which is a connection error, not "draining" — and Kubernetes may escalate to `SIGKILL`, cutting the drain short. First thing up, last thing down.

**8. Measure the drain, or the grace period is a guess.** Record shutdown duration as a histogram, then set `terminationGracePeriodSeconds ≈ p99(drain) × 1.5`. Better still, alert when p99 drain exceeds 80% of the grace period — that catches a release that made shutdown slower *before* deploys start getting killed, converting a future incident into a ticket.

#### Workers: Same Probes, Different Semantics

Message consumers share the health package but the semantics shift.

- **Readiness means "should I accept new work?"** There is no inbound load balancer, so readiness becomes a work-intake gate and a rollout signal: a canary will not promote a worker that never reports ready.
- **The in-flight message must not be cancelled.** When `SIGTERM` cancels the parent context, the dequeue loop should stop instantly — but cancelling the message currently being processed aborts its acknowledgement. The work completes and the ack is lost, so the queue redelivers a message you already processed. The fix is a detached context (`context.WithoutCancel`) with its own timeout, created *at shutdown*.
- **At-least-once delivery means handlers must be idempotent.** Not "should be". Must.

Two real bugs found while fact-checking the design, both of which survived code review:

- **The drain budget expired before it was ever used.** The detached context was created at the top of the consume loop — at pod startup — so its 10-second clock started then. Hours later when `SIGTERM` arrived, the deadline was already closed, the `select` took that branch immediately, and the drain returned without waiting for in-flight work at all. It failed in the most deceptive way possible: the log line said "drain deadline exceeded", which reads exactly like a legitimately slow drain under load.
- **The detached context arrived one message too late.** The worker chose its context when it *pulled* a message, not when it *used* it. A message pulled while healthy held the cancellable context; then `SIGTERM` landed and every downstream call for that in-flight message — including the final acknowledgement — was cancelled. The mechanism protected exactly the messages sitting in the channel buffer and failed for the ones actually in flight.

Why they survived review: neither is a typo. Both had accurate comments, used the correct API, had bounded timeouts and a `WaitGroup`, and were unit-tested. They survived because nothing exercises the two seconds after `SIGTERM`, and because their failures logged something that looked entirely reasonable.

There is also an honest gap: worker liveness currently proves the admin HTTP server responds, not that the consume loop is consuming. A worker whose handler deadlocks will answer `/ping` cheerfully forever while processing zero messages. The compensating control is queue-depth and oldest-message-age alerting, which catches a stalled consumer from outside regardless of what liveness thinks.

#### Things to know

- **Liveness and readiness are opposites in temperament.** Liveness should fear false positives (a wrong answer costs a restart); readiness should fear false negatives (a wrong answer costs a bad request). Tuning them with one shared YAML block guarantees one of them is wrong.
- **`detection delay ≈ periodSeconds × failureThreshold`.** At 5 × 3 that is up to 15 seconds during which a bad pod still receives traffic.
- **The startup probe needs a generous threshold.** A shared `failureThreshold: 3` gives ~15 seconds of boot headroom; a pod that warms up slower gets killed during startup, which then looks like a crash loop rather than a slow boot. The probe added to protect slow starts had been configured to punish them.
- **The code was designed carefully; the YAML was copy-pasted; the YAML is what runs.** If your probe block has a single `failureThreshold`, read the chart that consumes it before trusting any of the three numbers.

#### How to test it

Health checks pass in CI and fail in production, because CI has no `SIGTERM`, no latency, and no load. Three layers:

1. **Unit-test the state machine.** The handlers are pure functions of flags, so the whole truth table is testable with no infrastructure — including "liveness stays 200 while draining", which is the regression guard for an unexplained 5xx spike during deploys months later.
2. **Integration-test on an ephemeral port.** Start the real health server on `:0`, flip flags, assert real HTTP responses. Catches wiring mistakes: a route on the wrong server, a nil checker, an alias that drifted.
3. **Drain-test under load.** The only test that finds shutdown bugs, and the only one that tells you what the grace period should be. Drive traffic at 25%, 75%, and 100% of peak; send `SIGTERM` to one pod while it is under load; measure time to first readiness 503, time until the last in-flight request completes, and for workers time until the last message is acknowledged. Assert zero dropped requests and zero duplicate processing. Read p99 drain off the histogram and set the grace period from it. Re-run every release and alert on regression.

#### Why it matters in practice

- **A database blip is a paragraph in a postmortem, or it is an outage.** The difference is whether liveness touches the database.
- **Deploys become boring.** Zero-downtime depends on `SIGTERM` meaning "stop being ready", not "stop working" — and shutdown bugs stay invisible because they run for two seconds and log plausibly.
- **Zombie pods stop hiding.** Without a breaker, a permanently broken pod silently consumes capacity and serves nothing.

### References

- [How to Eliminate Shared Production Kubeconfigs](https://goteleport.com/blog/how-to-eliminate-shared-production-kubeconfigs/)
- [SSO-Backed kubectl Access Across Multiple Clusters](https://goteleport.com/blog/sso-backed-kubectl-access-multiple-clusters/)
- [SIGTERM Doesn't Mean "Stop"](https://medium.com/@amanzoot/sigterm-doesnt-mean-stop-d9d72eebf4b8)