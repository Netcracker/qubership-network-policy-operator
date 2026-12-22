# AGENTS.md

Guidance for coding agents working in this repository.

QuberShip Network Policy Operator is a Kubebuilder v4 / controller-runtime
operator that manages Calico `NetworkPolicy` resources from custom resources
and namespace annotations. Multi-cluster (DR) support uses `RemoteClusterConfig`
and synced `ExternalNamespace` objects.

Architecture, install parameters, operations, and troubleshooting live in
`docs/public/` — keep this file to executable rules and short pointers.

## Docs map

| Topic | Path |
| ----- | ---- |
| Design / architecture | [docs/public/Design.md](docs/public/Design.md) |
| Chart parameters / install | [docs/public/Installation.md](docs/public/Installation.md) |
| Day-2 operations | [docs/public/Operations.md](docs/public/Operations.md) |
| Local deploy / DR setup | [docs/public/Development.md](docs/public/Development.md) |
| Troubleshooting | [docs/public/Troubleshooting.md](docs/public/Troubleshooting.md) |

## Repository layout

- `api/v1alpha1/` — CRD Go types (`NetworkPolicyConfig`, `RemoteClusterConfig`, `ExternalNamespace`)
- `internal/controllers/` — reconcilers: `npc/`, `ns/`, `cnp/`, `rclc/`
- `charts/network-policy-operator/` — operator Deployment chart
- `charts/network-policy-operator-cr/` — NetworkPolicyConfig + DR CR chart
- `config/` — kubebuilder manifests, samples, RBAC
- `monitoring/` — Prometheus metrics registered at startup (`:8080`)

## Commands

```sh
# Build (also runs manifests, generate, fmt, vet) — pass: exit 0, bin/manager exists
make build

# Unit tests (envtest K8s 1.28.3, excludes e2e) — pass: exit 0, cover.out produced
make test
go test ./internal/controllers/npc/... -v   # single package

# Lint — pass: exit 0
make lint
make lint-fix

# Codegen — required after API types or kubebuilder RBAC markers change
make generate    # pass: exit 0; updates api/v1alpha1/zz_generated.deepcopy.go
make manifests   # pass: exit 0; updates config/crd/bases/ and config/rbac/
```

### Cluster-mutating commands (do not run unless the user asks)

`make install`, `make deploy`, `make undeploy`, `make run`, and any
`kubectl apply` / `helm install` change the cluster pointed to by the current
kubeconfig. Do not run them unless the user explicitly requests it.

## Compatibility rules

All changes MUST be backward compatible.

### CRDs (`api/v1alpha1/`, group `netcracker.com`)

- Add new functionality only through **new optional fields**.
- Do not rename, remove, or change the semantics/shape of existing fields.
- Do not introduce a new API version unless the user explicitly approves a
  breaking change.
- After editing anything under `api/`, run `make generate` and `make manifests`.
  Pass: both exit 0; generated files under `api/v1alpha1/zz_generated.deepcopy.go`,
  `config/crd/bases/`, and `config/rbac/` match the type/RBAC changes.
- Do not hand-edit generated files; regenerate them.

### Labels and annotations (treat as API)

These keys are part of the operator contract. Do not rename or remove them
without an explicit user-approved breaking change:

| Key | Kind | Role |
| --- | ---- | ---- |
| `network-policy.netcracker.com/generated` | label | Operator-managed Calico NetworkPolicy |
| `network-policy.netcracker.com/egress-svc` | label | Egress service policy |
| `network-policy.netcracker.com/target-policy` | label | Cross-cluster target policy (`ens-netpol`) |
| `network-policy.netcracker.com/origin-policy` | annotation | Origin policy reference for DR sync |
| `network-policy.netcracker.com/allowed-from` | annotation | Default allow-list annotation key |
| `network-policy.netcracker.com/collecting-logs` | label | Per-namespace log collection scope |
| `network-policy.netcracker.com/exclude-from-external-namespace` | annotation | Skip ExternalNamespace sync |
| `network-policy.netcracker.com/finalizer` | finalizer | RemoteClusterConfig cleanup |

Configurable annotation/label **names** in `NetworkPolicyConfig` (for example
`spec.allowAnnotation`, `spec.logs.namespaceScope`) may change via CR values;
the default string values above remain the public defaults.

### Helm charts

- Every new `values.yaml` parameter MUST have a sensible default.
- Do not break existing values files or rename parameters without approval.
- Charts: `charts/network-policy-operator`, `charts/network-policy-operator-cr`.

## Chart test

Trigger: after any change under `charts/network-policy-operator/` or
`charts/network-policy-operator-cr/` (templates, values, schema, Chart.yaml).

Pass: every command exits 0.

```sh
helm template npo charts/network-policy-operator -n network-policy-operator
helm template npo-cr charts/network-policy-operator-cr -n network-policy-operator
helm template npo-cr charts/network-policy-operator-cr -n network-policy-operator \
  --set dr.install=true \
  --set dr.localCluster.api=cluster-1.example.com:6443 \
  --set dr.localCluster.name=cluster-1 \
  --set dr.localCluster.secret=cluster-1-secret \
  --set dr.remoteClusters[0].name=cluster-2 \
  --set dr.remoteClusters[0].api=cluster-2.example.com:6443 \
  --set dr.remoteClusters[0].secret=cluster-2-secret
```

## Documentation and schema updates

Trigger: `charts/network-policy-operator/values.yaml` or
`charts/network-policy-operator-cr/values.yaml` changed.

1. Update the matching parameter table in
   [docs/public/Installation.md](docs/public/Installation.md)
   (`network-policy-operator` Chart Values or
   `network-policy-operator-cr` Chart Values).
2. Update the matching
   `charts/<chart>/values.schema.json` so new/changed keys are reflected.
3. Run the Chart test commands above — all must exit 0.

## Unit tests

Trigger: change under `api/`, `internal/`, or `monitoring/`.

```sh
make test
# or a focused package, e.g.:
go test ./internal/controllers/<pkg>/... -v
```

Pass: exit 0.
