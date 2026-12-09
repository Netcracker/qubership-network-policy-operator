# Proposal

Ticket: CPCAP-17122 (test cases: CPCAP-15308).

## Why

The operator generates Calico NetworkPolicies from `NetworkPolicyConfig` and namespace annotations,
but a deployed installation cannot be verified from inside the cluster: today the checks are manual
(CPCAP-15308) or live in the out-of-cluster Ginkgo harness on `feature/e2e_tests` (Helm + kubectl +
two kubeconfigs). Kafka and OpenSearch ship Robot Framework integration tests as an in-chart test
Deployment, and Infra.Automation's `validate_tests_result.py` already reads their result. NPO should
get the same in-cluster check, while install-variant and multi-cluster checks stay in the nightly.

## What Changes

- New integration test image `network-policy-operator-integration-tests`, built on
  `qubership-docker-integration-tests`, with a Robot Framework suite that verifies a deployed NPO.
- The `network-policy-operator-cr` chart gets optional test resources (`integrationTests.install`,
  off by default): a one-replica test Deployment, a ServiceAccount with namespaced Roles, one
  read-only ClusterRole, and test namespaces created by the chart (source, annotated target, plain
  target), so the suite never needs cluster-scoped write access.
- The suite verifies:
  - the operator pod is Running and Ready, and the container is hardened;
  - `NetworkPolicyConfig` exists with the configured `enabled`, `allowAnnotation`, `controlPlane`
    and `implicitNamespaces`, and reports `DefaultApplied=True`;
  - the generated Calico policies (`allow-within-ns`, `allow-from-ns`, `default-deny`, generated
    label) exist in every test namespace;
  - connectivity inside a test namespace is allowed (pod to pod and pod to service);
  - cross-namespace traffic to a namespace that is not allowed is denied;
  - traffic to a namespace annotated with `allowed-from` is allowed (skipped when
    `namespacesRules` is configured, because the operator then ignores the annotation);
  - traffic from a namespace listed in `implicitNamespaces` is allowed (skipped otherwise);
  - traffic allowed by a `namespacesRules` entry is allowed (skipped otherwise);
  - when `dr.install` is `true`, `RemoteClusterConfig` exists and reports the cluster couple;
    cross-cluster connectivity is out of scope;
  - checks that do not apply to the installation are skipped with a logged reason.
- The result is reported in the test pod log (`RESULT:`) and through pod readiness; tag selection,
  timeout and resources are chart values; the suite's own pods and services are cleaned up.
- The test image is added to `.qubership/docker-build-config.cfg` and pinned in
  `.qubership/helm-charts-release-config.yaml`.
- `docs/public/Installation.md` documents the new values and how to run the tests.

Out of scope, kept in the nightly: `networkPolicies.enabled=false`, changing `implicitNamespaces`
or `namespacesRules` with the update job, the cross-cluster DR connectivity matrix, and survival
across a rolling update.

No breaking changes: with `integrationTests.install: false` (default) the chart renders the same
resources as before.

## Capabilities

### New Capabilities

- `integration-tests`: an optional in-cluster test suite, delivered with the
  `network-policy-operator-cr` chart, that verifies an installed NPO and reports the result in the
  test pod's log and readiness.

### Modified Capabilities

None.

## Impact

- New `integration-tests/` directory: Dockerfile, Robot suites, fixtures.
- Helm chart `charts/network-policy-operator-cr`: new templates (test Deployment, ServiceAccount,
  Roles, RoleBindings, ClusterRole, ClusterRoleBinding, test namespaces), new `integrationTests`
  values and `values.schema.json` entries.
- Build and release: `.qubership/docker-build-config.cfg` and
  `.qubership/helm-charts-release-config.yaml`.
- Docs: `docs/public/Installation.md`.
- No change to the Go operator code, the `network-policy-operator` chart, the CRDs or default
  rendering.
- Consumers: any deployment can enable the suite through `integrationTests` values; enabling it in
  the Infra.Automation nightly is a QA change in that repository.
