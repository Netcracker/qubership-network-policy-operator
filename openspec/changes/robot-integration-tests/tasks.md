# Tasks

## 1. Test image

- [ ] 1.1 Create `integration-tests/` with a Dockerfile `FROM` an exact
  `qubership-docker-integration-tests` 0.6.x version, the Robot suites and fixtures; verify
  `docker build` succeeds and the image runs Robot against an empty suite
- [ ] 1.2 Add `network-policy-operator-integration-tests` to `.qubership/docker-build-config.cfg`
  (following the existing entries); verify the GitHub `push.yml` workflow publishes
  `ghcr.io/netcracker/network-policy-operator-integration-tests:<branch tag>` for `linux/amd64` and
  `linux/arm64`
- [ ] 1.3 Pin the test image tag in `.qubership/helm-charts-release-config.yaml` under the CR chart
  entry; verify the release workflow sets `integrationTests.image` with the release tag
- [ ] 1.4 Confirm with the delivery owners whether the image must also be promoted through the GitLab
  wrapper (`PROD.Platform.HA/network-policy-operator`, `manifest/description.yaml`); add it there if
  NC-internal clusters cannot pull from `ghcr.io`

## 2. Helm chart (`charts/network-policy-operator-cr`)

- [ ] 2.1 Add `integrationTests` values (`install`, `image`, `tags`, `timeout`, `resources`,
  `imagePullSecrets`, `namespaces.*`, `echoImage`, `clientImage`) and matching
  `values.schema.json` entries; verify `helm lint` passes and the schema rejects a non-boolean
  `install`
- [ ] 2.2 Add the test namespaces (source, annotated target with `networkPolicies.allowAnnotation`
  pointing at the source, plain target), their labels and the namespaced Roles and RoleBindings for
  the test ServiceAccount, rendered only when `integrationTests.install` is `true`; verify `helm
  template` with defaults renders exactly the same resources as `main`
- [ ] 2.3 Add the ServiceAccount and the single read-only ClusterRole (`get`/`list` on `netcracker.com`
  `networkpolicyconfigs`) with its binding; verify no other cluster-scoped resource is rendered
- [ ] 2.4 Add the test Deployment: one replica, `Recreate`, single container
  `network-policy-operator-integration-tests`, an annotation built from the release revision and a
  hash of the chart values (no timestamp or random value), env for the operator namespace, the
  NetworkPolicyConfig name and the three test namespaces, readiness probe on the result file,
  hardened security context with a read-only root filesystem and an `emptyDir` for the result,
  `integrationTests.imagePullSecrets` reused; verify `helm template` output with tests on and off
- [ ] 2.5 Document the `integrationTests` parameters and how to run the tests in
  `docs/public/Installation.md`; verify the documented values and defaults match `values.yaml`

## 3. Test suites

- [ ] 3.1 Add the operator pod check (Running/Ready) and the container hardening check; verify the
  pod check passes on a healthy install and fails naming the pod when the operator is scaled to 0
- [ ] 3.2 Add the NetworkPolicyConfig check (name, `enabled`, `allowAnnotation`, `controlPlane`,
  `implicitNamespaces`, `DefaultApplied`); verify it passes on a test install and skips with a
  reason when `networkPolicies.enabled` is `false`
- [ ] 3.3 Add the generated-policy check for each test namespace (wait for reconciliation, then
  assert `allow-within-ns`, `allow-from-ns`, `default-deny` and the generated label)
- [ ] 3.4 Add the within-namespace connectivity checks (pod to pod, pod to service, HTTP `200`)
- [ ] 3.5 Add the cross-namespace denied check against the plain target; skip it with a reason when
  the source is in `implicitNamespaces` or allowed by `namespacesRules`
- [ ] 3.6 Add the annotated-target allowed check; skip it with a reason when `namespacesRules` is not
  empty or `allowAnnotation` is empty
- [ ] 3.7 Add the `implicitNamespaces` allowed check (runs only when the source namespace is listed)
- [ ] 3.8 Add the `namespacesRules` allowed check (runs only when a rule covers the source and plain
  target)
- [ ] 3.9 Add the DR check (RemoteClusterConfig exists and reports the couple); skip when
  `dr.install` is `false`, and always state that the cross-cluster matrix is not run
- [ ] 3.10 Add cleanup of the suite's own pods, services and client pods in the run teardown and the
  stale-fixture sweep at run start; verify fixtures are gone after a passed and after a forced
  failing run, and that the test namespaces remain
- [ ] 3.11 Assign tags to every test and document them; verify a run with `integrationTests.tags`
  set runs only the tagged tests

## 4. Integration checks

- [ ] 4.1 Install both charts on a Calico test cluster with `integrationTests.install: true`; verify
  the test pod becomes Ready and its log ends with `RESULT: TESTS PASSED`
- [ ] 4.2 Upgrade the release; verify a new test pod replaces the old one and runs again
- [ ] 4.3 Force a failing test and, separately, a run longer than `integrationTests.timeout`; verify
  the pod stays not Ready and the log shows the failure or the time limit
- [ ] 4.4 Install with `networkPolicies.scope` limited to the test namespaces and with
  `namespacesRules` / `implicitNamespaces` configured for them; verify the corresponding checks run
  (not skipped) and pass, and the denied check is skipped with a reason where an allowance applies
- [ ] 4.5 Install in DR mode (`dr.install: true`) after the token/TLS Secret exchange; verify the DR
  check runs and the cross-cluster matrix is reported as not run
- [ ] 4.6 Install two releases in one cluster; verify the test namespaces do not collide and each
  suite leaves the other's resources alone
- [ ] 4.7 Uninstall with `integrationTests.install: true`; verify the test Deployment, Roles and test
  namespaces are removed
- [ ] 4.8 Run `helm lint` and `helm template` for both charts, `make test` and `make lint`; verify the
  repository CI (super-linter, markdownlint, link checker, conventional commits) passes before
  pushing the code PRs

## Workflow follow-up

- Get the SPEC PR approved before starting code PRs. Code PRs use a `feature/<name>` branch from
  `main` in this repository.
- In the last code PR, run `/opsx:verify`, sync the specs and archive this change.
- Hand over to QA (Oleksandr Iaresko): the values block, the switch of the nightly jobs from
  `.template_job_status_without_tests` to `.template_job_status`, and `TESTS_TIMEOUT`; the nightly
  keeps the install-variant checks (`enabled=false`, `implicitNamespaces`/`namespacesRules` changes
  with the update job) and the cross-cluster DR matrix.
- Add acceptance criteria derived from the spec scenarios to the CPCAP-17122 Acceptance Criteria
  field, stating which cases are deliberately outside the in-chart suite.
