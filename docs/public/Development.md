# Development

## Prerequisites
- go version v1.22.0+
- docker version 17.03+
- kubectl version v1.11.3+
- Calico CNI with API server version v3.28.1+
- Kubernetes v1.27+ or OCP4.14+ cluster
- In case of DR, the following scheme must be configured: [DR Scheme](https://github.com/Netcracker/DRNavigator/tree/main/documentation)

## Architecture overview

The operator uses [controller-runtime](https://github.com/kubernetes-sigs/controller-runtime) and follows the standard kubebuilder v4 layout. Design details are in [Design.md](./Design.md).

### Controllers (`internal/controllers/`)

| Package | Reconciler | Watches |
| ------- | ---------- | ------- |
| `npc/` | `NetworkPolicyConfigReconciler` | `NetworkPolicyConfig` (cluster-scoped) — drives local policy generation across namespaces |
| `ns/` | `NamespaceReconciler` | `Namespace` — creates/updates `ExternalNamespace` when pods/services change |
| `cnp/` | `NetworkPolicyReconciler` | Calico `NetworkPolicy` (projectcalico.org/v1) — keeps cross-cluster (DR) policies in sync |
| `rclc/` | `RemoteClusterConfigReconciler` | `RemoteClusterConfig` — syncs `ExternalNamespace` objects for DR |

The `npc` controller is the primary orchestrator. It reads `NetworkPolicyConfig`, iterates over namespaces, and creates/updates/deletes Calico `NetworkPolicy` objects. The `ns`, `cnp`, and `rclc` controllers manage cross-cluster `NetworkPolicies`.

### Custom Resources (`api/v1alpha1/`)

- **`NetworkPolicyConfig`** (cluster-scoped) — `enabled`, `scope`, `policies`, annotation names, Calico tier names, logging settings.
- **`RemoteClusterConfig`** — remote cluster API URL, auth secret reference, tunnel address annotation.
- **`ExternalNamespace`** — remote namespace pod/service IP data used to generate egress and enrich ingress rules.

### Metrics (`monitoring/`)

Prometheus metrics are registered at startup via `monitoring.RegisterMetrics()` and exposed on `:8080`.

## To Deploy on the cluster

**Deploy the operator to the cluster:**

```sh
make deploy
```

> **NOTE**: If you encounter RBAC errors, you may need to grant yourself cluster-admin
privileges or be logged in as admin.

**Deploy default NetworkPolicyConfig:**

```sh
kubectl apply -k config/samples/networkpolicyconfig.yaml
```

> **NOTE**: The file above could be changed if it's needed

**Prepare DR on both clusters:**

```sh
make set-dr1
make set-dr2
```

**Prepare DR on Cluster1:**

Run the command

```sh
cat token-dr2
```

than:

```sh
kubectl -n netpolconf-system patch secret remote-cluster2  --type json -p '[{"op": "replace", "path": "/data/token", "value": "<PREVIOUS COMMAND OUTPUT>"}]'
```

Edit config/samples/remoteclusterconfig_1.yaml and apply it:

```sh
kubectl -n netpolconf-system apply -k config/samples/remoteclusterconfig_1.yaml
```

**Prepare DR on Cluster2:**

Run the command

```sh
cat token-dr1
```

than:

```sh
kubectl -n netpolconf-system patch secret remote-cluster1  --type json -p '[{"op": "replace", "path": "/data/token", "value": "<PREVIOUS COMMAND OUTPUT>"}]'
```

Edit config/samples/remoteclusterconfig_2.yaml and apply it:

```sh
kubectl -n netpolconf-system apply -k config/samples/remoteclusterconfig_2.yaml
```

## To Uninstall

**Remove DR on both clusters:**

```sh
make -i unset-dr1
make -i unset-dr2
```

**UnDeploy the operator from the cluster:**

```sh
make -i undeploy
```

## Contributing

> **NOTE:** Run `make help` for more information on all potential `make` targets

More information can be found via the [Kubebuilder Documentation](https://book.kubebuilder.io/introduction.html)
