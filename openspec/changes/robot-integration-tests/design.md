# Design

## Context

See proposal.md for motivation and specs/integration-tests/spec.md for the required behaviour.

Constraints that shape the approach:

- The deployment consists of two charts: `network-policy-operator` (operator, RBAC, CRDs) and
  `network-policy-operator-cr` (NetworkPolicyConfig, Tier, RemoteClusterConfig). The CR chart holds
  `networkPolicies.*` and `dr.*`, so the test feature lives there; the operator chart is untouched.
- `NetworkPolicyConfig` is cluster-scoped; `RemoteClusterConfig` and `ExternalNamespace` are
  namespaced.
- With an empty `networkPolicies.scope`, the operator processes **all** namespaces and generates, per
  namespace, `allow-within-ns`, `allow-from-ns` and `default-deny` (ingress) plus `restrict-service`
  (egress allow), all Calico `projectcalico.org/v3` NetworkPolicies labeled as generated.
- `networkPolicies.allowAnnotation` is deprecated and is **ignored when `namespacesRules` is not
  empty** (docs: "The `allowAnnotation` will be omit if the `namespacesRules` option is not empty").
- Allowed sources of `allow-from-ns` are the namespaces from the annotation plus
  `implicitNamespaces`; `namespacesRules` adds namespace-to-namespace allowances.
- The cluster must use Calico CNI; enforcement happens at the data plane, so connectivity checks are
  the real assertion. Calico versions 3.29+ use Tiers; `defaultTier` is created by the CR chart.
- DR needs `RemoteClusterConfig` on both clusters and the token/TLS Secret exchange documented in
  `docs/public/Installation.md#post-installation`; the egress policies allow pod egress, so the test
  pod can still reach the API server.
- The existing `feature/e2e_tests` Ginkgo suites are out-of-cluster (Helm + kubectl + two
  kubeconfigs). Their scenarios and fixtures (`hashicorp/http-echo`, curl pods) are the reference,
  but they are not the delivery model.

## Goals / Non-Goals

**Goals:**

- Follow the established in-chart integration test model so the existing Infra.Automation result
  tooling works for NPO without special cases.
- Verify post-install behaviour, including real connectivity through Calico policies, without
  changing the installation.
- Least privilege: the suite needs no cluster-scoped writes; its only cluster-scoped permission is
  reading `NetworkPolicyConfig`.

**Non-Goals:**

- Install-variant checks: `networkPolicies.enabled=false`, changing `implicitNamespaces` or
  `namespacesRules` and running the update job. The suite cannot change its own installation; these
  stay in the nightly pipeline.
- The cross-cluster DR connectivity matrix (same/different namespace names, four combinations) and
  the TLS/token Secret exchange; only the presence and status of `RemoteClusterConfig` are checked.
- Certificate/secret renewal or survival across a rolling update, and a zero-downtime check.
- Modifying `NetworkPolicyConfig` or any other CR from the suite.

## Decisions

### Test Deployment instead of a Helm hook Job or `helm test`

The chart renders a one-replica Deployment (`Recreate` strategy) that runs the suite once at start,
then stays running and reports the result through its log and readiness probe. A pod annotation
built from the Helm release revision and a hash of the chart values changes on every install and
upgrade and is stable between renders of the same release, so it forces a new pod without the
permanent diff that a timestamp or random value would cause under Argo CD.

The test pod needs an API token, so the test ServiceAccount sets
`automountServiceAccountToken: true`. It runs with a read-only root filesystem and an `emptyDir` for
the result file, and reuses `integrationTests.imagePullSecrets` so it pulls from the same registry
as the component.

### The CR chart hosts the feature

The suite verifies the CRs (`NetworkPolicyConfig`, `RemoteClusterConfig`) and the policies the
operator generates from them, and the CR chart is installed after the operator chart in the same
namespace. Putting the tests in the CR chart keeps the feature next to the values it depends on
(`networkPolicies.*`, `dr.*`) and leaves the operator chart unchanged.

Alternative: the operator chart. Rejected: it has no `networkPolicies`/`dr` values and is installed
before the CRs exist, so the suite would have to wait for a second chart anyway.

### Test fixtures: namespaces, echo servers, client pods

The chart creates three test namespaces when the tests are enabled (`integrationTests.namespaces`,
names derived from the release, e.g. `<release>-npo-it-source`, overridable):

- the **source** namespace, from which client pods run;
- the **annotated target** namespace: labeled with `networkPolicies.allowAnnotation` pointing at the
  source namespace, so the annotation-based allowance can be exercised;
- the **plain target** namespace, without the annotation.

Each namespace carries a release-scoped test label and a Role for the test ServiceAccount. The suite
then creates a labeled echo server (Deployment + Service, `hashicorp/http-echo` by default) in each
target namespace and one-shot client pods (`alpine/curl` by default) that print the HTTP status code
to their log; the suite reads the log (`pods/log`) and deletes the pod after each check.

The test pod does not get `pods/exec`: the one-shot client pod matches the existing e2e pattern and
avoids a shell dependency inside the test image.

Alternatives considered:

- Suite creates the namespaces. Rejected: namespaces are cluster-scoped, so it would need
  cluster-scoped writes and its own cleanup of namespaces.
- `pods/exec` into a long-lived client. Rejected: extra permission and image-dependent shell tools.

### Applicability is derived from the installation, not assumed

The suite reads `NetworkPolicyConfig` and decides what applies:

- `enabled: false` → the generated-policy and connectivity checks are skipped with a reason (the
  product is intentionally disabled for the installation);
- `namespacesRules` non-empty or `allowAnnotation` empty → the annotation check is skipped (the
  operator ignores the annotation);
- the source namespace is listed in `implicitNamespaces` → the "denied" check is skipped (implicitly
  allowed traffic is expected) and the implicit-namespaces check runs;
- a `namespacesRules` entry allows the source → the "denied" check is skipped and the rules check
  runs.

No environment flags duplicate these facts; the CR is the source of truth.

### Connectivity assertions

Before probing, the suite waits until the generated Calico NetworkPolicies exist in the test
namespaces, so it does not race the operator's reconciliation. A check is:

- allowed: the client pod log contains HTTP `200` within the timeout;
- denied: the client pod cannot connect (non-zero curl exit, no `200`) within the timeout.

Both pod-to-pod (echo pod IP, port 5678) and pod-to-service (service ClusterIP, port 8080) are
checked.

### Authentication and permissions

- The test ServiceAccount `network-policy-operator-integration-tests` runs in the operator
  namespace.
- A namespaced Role in the operator namespace allows `get`/`list` on pods and
  `netcracker.com` `remoteclusterconfigs`, and `get` on `pods/log`.
- A namespaced Role in each test namespace allows `get`/`list`/`create`/`delete` on pods and
  services, `get` on `pods/log`, and `get`/`list` on `projectcalico.org` `networkpolicies`.
- A ClusterRole allows only `get`/`list` on `netcracker.com` `networkpolicyconfigs`, bound with a
  ClusterRoleBinding.
- The suite never writes a cluster-scoped resource and never modifies `NetworkPolicyConfig`,
  `RemoteClusterConfig` or any policy.

Alternative: a cluster-wide Role for pods and services across all namespaces. Rejected: unnecessary
when the test namespaces are known.

### Result format

The pod has a single container whose name contains `tests`
(`network-policy-operator-integration-tests`). Its log contains the standard Robot summary and a
final `RESULT: TESTS PASSED` or `RESULT: TESTS FAILED` line; the readiness probe checks the result
file, so the pod is Ready only after a passing run. This is the contract Infra.Automation's
`validate_tests_result.py` already reads for Kafka and OpenSearch.

### Values

| Value | Default | Purpose |
| --- | --- | --- |
| `integrationTests.install` | `false` | Render the test resources |
| `integrationTests.image` | `ghcr.io/netcracker/network-policy-operator-integration-tests:<release>` | Test image |
| `integrationTests.tags` | `""` | Robot tag expression; empty runs all applicable tests |
| `integrationTests.timeout` | `300` | Seconds before the run is stopped and reported as failed |
| `integrationTests.resources` | small requests/limits | Test container resources |
| `integrationTests.imagePullSecrets` | `[]` | Pull secrets for the test and probe images |
| `integrationTests.namespaces.source` | `<release>-npo-it-source` | Source namespace |
| `integrationTests.namespaces.targetAnnotated` | `<release>-npo-it-annotated` | Annotated target namespace |
| `integrationTests.namespaces.targetPlain` | `<release>-npo-it-plain` | Plain target namespace |
| `integrationTests.echoImage` | `hashicorp/http-echo:1.0` | Echo server image |
| `integrationTests.clientImage` | `alpine/curl` | One-shot client image |

Names follow Kafka's chart (`integrationTests.install/tags/timeout`). `values.schema.json` gets
matching entries.

### Image build and release

`integration-tests/` holds the Dockerfile, Robot suites and fixtures. The image is added as a
component in `.qubership/docker-build-config.cfg`, so the GitHub `push.yml` workflow builds and
publishes it to `ghcr.io/netcracker`, and its tag is pinned in
`.qubership/helm-charts-release-config.yaml` (CR chart entry) so it ships with the component. The
GitLab delivery wrapper picks the charts up from the transfer image; no change is expected there.

## Risks / Trade-offs

- [Test namespaces are removed with the release] → They contain only test fixtures, names are
  prefixed and release-derived, and the docs warn not to point them at existing namespaces.
- [Generated default-deny policies could interfere with the test pod] → Egress is allowed by the
  generated `restrict-service` policy, so the test pod reaches the API server; only ingress is
  gated, and the suite does not receive traffic. If egress policies change, the deployment task must
  add the operator namespace to the allowed set.
- [Annotation coverage disappears when `namespacesRules` is set] → The check skips with a logged
  reason; the rules check covers that configuration instead.
- [Skipped checks hide real problems] → Each skip logs its reason, and the standalone matrix still
  exercises denied and allowed paths.
- [The cluster is not Calico] → The NPO installation requires Calico; connectivity checks fail
  visibly rather than skipping.
- [Two releases in one cluster] → Namespace names are release-derived and the test label includes
  the release name, so installations do not collide.
- [The test pod keeps running after the run] → Small resource requests; off by default.
- [The base image changes its entrypoint or result format] → Pin an exact base image version and
  update it on purpose.

## Migration Plan

No migration. The feature is off by default. To use it, set `integrationTests.install: true`; to
remove it, set it back to `false` and upgrade, which deletes the test resources and the test
namespaces created by the chart.
