# AGENTS.md

Guidance for AI assistants implementing changes in this repository. OpenSpec workflow: see
`openspec/` (current specs in `openspec/specs/`, active changes in `openspec/changes/`) and the
committed `openspec-*` skills under `.agents/skills/` (linked from `.claude/skills/`).

## Repository Structure

This is the GitHub upstream repository for the Network Policy Operator (Qubership). The internal
Netcracker delivery repo is a separate GitLab project (`PROD.Platform.HA/network-policy-operator`)
that triggers this repository's `helm-charts-release.yaml` workflow, fetches the transfer image and
applies NC-specific chart overrides; do not duplicate that logic here.

```text
api/                                  # CRD Go types (NetworkPolicyConfig, RemoteClusterConfig, ExternalNamespace)
cmd/                                  # operator entry point
internal/controllers/{cnp,npc,ns,rclc} # Calico NetworkPolicy, config, namespace, remote-cluster controllers
charts/network-policy-operator/       # operator chart: deployment, RBAC, CRDs, resource-profiles, monitoring
charts/network-policy-operator-cr/    # CR chart: NetworkPolicyConfig, Tier, RemoteClusterConfig, DR secrets/tls
config/                               # kubebuilder manifests; CRDs regenerated into config/crd/bases
docs/public/                          # Design.md, Installation.md, Operations.md, Troubleshooting.md, Development.md
job/                                  # TLS certificate generation job image
docker-transfer/                      # transfer image with the charts
test/                                 # Go tests; e2e suites live on the feature/e2e_tests branch
.qubership/                           # image build + chart release configuration used by GitHub Actions
.github/workflows/                    # push.yml (images), helm-charts-release.yaml (charts), linters, PR checks
```

## What This Project Does

The operator watches `NetworkPolicyConfig` and Namespaces and generates Calico
(`projectcalico.org/v3`) NetworkPolicies per processed namespace (`allow-within-ns`, `allow-from-ns`,
`default-deny`, `restrict-service`). In DR mode `RemoteClusterConfig`/`ExternalNamespace` extend the
policies to pods and services of a remote cluster. Allowed sources come from the `allowed-from`
namespace annotation and `implicitNamespaces`; `namespacesRules` adds namespace-to-namespace
allowances. `allowAnnotation` is deprecated and is ignored when `namespacesRules` is not empty.

## Build

- `make build` — regenerate manifests and code, format, vet, build the manager.
- `make manifests` / `make generate` — regenerate CRDs/RBAC and deepcopy code; keep
  `charts/network-policy-operator/crds/` in sync with `config/crd/bases/`.
- `make docker-build` / `make docker-buildx` — build the operator image.
- Images are built and published by the GitHub `push.yml` workflow using the components in
  `.qubership/docker-build-config.cfg`; charts are released by `helm-charts-release.yaml` using
  `.qubership/helm-charts-release-config.yaml`. New images and tag pinning go into those files.

## Test

- `make test` — envtest-based Go tests (downloads `envtest` assets; excludes `test/e2e`).
- `make lint` — golangci-lint and yamllint.
- Chart changes: `helm lint charts/network-policy-operator` and
  `helm lint charts/network-policy-operator-cr`, plus `helm template` with the value combinations
  the change touches (for example `networkPolicies.enabled`, `networkPolicies.namespacesRules`,
  `dr.install`).
- Cluster-level e2e: the Ginkgo suites on `feature/e2e_tests` (`test/e2esta`, `test/e2edr`) need a
  Calico cluster and, for DR, two kubeconfigs; they are not part of PR CI.
- PR CI runs super-linter, markdownlint, link checker, conventional commits, PR title lint and the
  CLA check; run them locally before pushing where possible.
- A real Calico cluster is required for connectivity checks; there is no local harness.

## Implementation

- New chart values: add them to the relevant chart's `values.yaml` **and** `values.schema.json`, use
  them in a template, and document them in `docs/public/Installation.md`. The CR chart owns
  `networkPolicies.*` and `dr.*`; the operator chart owns the deployment, RBAC and CRDs.
- Keep `manager.rbac.role` / `manager.rbac.rolebinding` aligned between the two charts.
- CRD changes: edit the Go types, run `make manifests`, and update the chart CRD copies.
- `docs/` is the only documentation home; keep the Installation parameters table in sync.
- OpenSpec-generated skills under `.agents/skills/openspec-*` (and the `.claude/skills/openspec-*`
  links) come from `openspec update`; never edit them by hand. APM-deployed agent files under
  `.claude/` are generated from `agent-packages/` — edit the source, not the copy.

## Constraints

- The charts must keep rendering the same resources for all existing value combinations: with a new
  optional feature off, `helm template` output must not change.
- `values.schema.json` must stay in sync with `values.yaml`.
- The NPO installation requires Calico CNI; Calico 3.29+ uses Tiers (`defaultTier` created by the CR
  chart, `customTier` must have a higher order).
- `allowAnnotation` is deprecated; changes touching allowed sources must respect that
  `namespacesRules` disables it.
- DR requires the token/TLS Secret exchange between clusters (`docs/public/Installation.md`,
  Post-installation); do not assume it is automated.
- Backward compatibility of deployments is required; chart version bumps are handled by the release
  workflow.
- Generated files must not be edited by hand: `.claude/skills/*` (APM-deployed copies),
  `.agents/skills/openspec-*` and `.claude/skills/openspec-*` (OpenSpec-generated), CRDs generated by
  `make manifests`.
- Never commit credentials or registry tokens.
