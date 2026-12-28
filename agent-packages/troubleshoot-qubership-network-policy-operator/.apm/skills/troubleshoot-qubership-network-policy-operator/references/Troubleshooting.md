<!-- #GFCFilterMarkerStart# -->
# Network Policy Operator Troubleshooting Guide
- [Calico API Unavailability](#calico-api-unavailability)
- [HostNetwork Pods cannot reach other Pods](#hostnetwork-pods-cannot-reach-other-pods)
- [Blocked Cross-Namespace Connectivity After Default Install](#blocked-cross-namespace-connectivity-after-default-install)
- [DR Authentication Errors](#dr-authentication-errors)
<!-- #GFCFilterMarkerEnd# -->
This guide provides information on errors troubleshooting for Network Policy Operator.

## Calico API Unavailability

### Description

The Network Policy operator has error messages like the following:

```text
2026-08-20T06:50:23Z    ERROR   controller-runtime.source.EventHandler  if kind is a CRD, it should be installed before calling Start  {"kind": "NetworkPolicy.projectcalico.org", "error": "no matches for kind \"NetworkPolicy\" in version \"projectcalico.org/v3\""}
```

### Root Cause

The Calico API server hasn't been installed

### How to Resolve

1. Install Calico API server
2. Restart Network Policy operator

## HostNetwork Pods cannot reach other Pods

### Description

Pod that are using HostNetwork can't reach usual pods after the Network Policy has been created. For instance some webhook unavailable.

### Root Cause

The IPPool incorrect configuration

### How to Resolve

1. Check the installation guide [configuration](https://github.com/Netcracker/qubership-network-policy-operator/blob/main/docs/public/Installation.md#overall-calico-cni-configuration). Set `ipipMode` correctly.
2. Restart all of the calico-nodes pods one by one
3. Restart Network Policy operator

## Blocked Cross-Namespace Connectivity After Default Install

### Description

After installing Network Policy Operator with default values, connections between application namespaces fail. Traffic to or from system namespaces such as `gateway-system` may also be blocked.

### Root Cause

With an empty `scope`, Network Policy Operator applies restrictive Calico NetworkPolicies to all namespaces. Namespaces that are not covered by `controlPlane` get deny-by-default ingress. Namespaces that must reach other namespaces without per-namespace annotations must be listed in `implicitNamespaces`.

If a required system namespace (for example `gateway-system`) is missing from those lists, generated NetworkPolicies break cross-namespace connectivity.

### How to Resolve

1. Extend `networkPolicies.controlPlane` with the missing namespace prefix so ingress to that namespace is not restricted.
2. If the namespace must reach other namespaces by default (same pattern as `ingress-nginx`), also add it to `networkPolicies.implicitNamespaces`.
3. Specify the **full** comma-separated list when updating values or the `NetworkPolicyConfig` CR. The operator replaces the configured string; it does not merge only the newly added prefixes.

Example Helm values:

```yaml
networkPolicies:
  controlPlane: "kube-,openshift,calico,tigera,ingress-nginx,gateway-system"
  implicitNamespaces: "openshift-monitoring,platform-monitoring,ingress-nginx,openshift-ingress,gateway-system"
```

Example live remediation:

```sh
kubectl patch networkpolicyconfig default --type=merge -p '{"spec":{"controlPlane":"kube-,openshift,calico,tigera,ingress-nginx,gateway-system","implicitNamespaces":"openshift-monitoring,platform-monitoring,ingress-nginx,openshift-ingress,gateway-system"}}'
```

## DR Authentication Errors

### Description

The DR interaction does not work due to the authentication error, for example:

```shell
2025-07-14T15:41:26Z ERROR Failed to get list of RemoteClusterConfigs {"error": "remoteclusterconfigs.netcracker.com is forbidden: User \"cluster-2-secret-tls\" cannot list resource \"remoteclusterconfigs\" in API group \"netcracker.com\" in the namespace \"network-policy-operator\""}
github.com/Netcracker/qubership-network-policy-operator/internal/controllers/rclc.(*RemoteClusterConfigReconciler).GetCouple
/workspace/internal/controllers/rclc/remoteclusterconfig_controller.go:397
github.com/Netcracker/qubership-network-policy-operator/internal/controllers/rclc.(*RemoteClusterConfigReconciler).Reconcile
/workspace/internal/controllers/rclc/remoteclusterconfig_controller.go:180
sigs.k8s.io/controller-runtime/pkg/internal/controller.(*Controller).Reconcile
/go/pkg/mod/sigs.k8s.io/controller-runtime@v0.18.4/pkg/internal/controller/controller.go:114
sigs.k8s.io/controller-runtime/pkg/internal/controller.(*Controller).reconcileHandler
/go/pkg/mod/sigs.k8s.io/controller-runtime@v0.18.4/pkg/internal/controller/controller.go:311
sigs.k8s.io/controller-runtime/pkg/internal/controller.(*Controller).processNextWorkItem
/go/pkg/mod/sigs.k8s.io/controller-runtime@v0.18.4/pkg/internal/controller/controller.go:261
sigs.k8s.io/controller-runtime/pkg/internal/controller.(*Controller).Start.func2.2
/go/pkg/mod/sigs.k8s.io/controller-runtime@v0.18.4/pkg/internal/controller/controller.go:222
2025-07-14T15:41:26Z INFO Failed to get couple for 'remoteclusterconfig-ocp-cert-2' RemoteClusterConfig: remoteclusterconfigs.netcracker.com is forbidden: User "cluster-2-secret-tls" cannot list resource "remoteclusterconfigs" in API group "netcracker.com" in the namespace "network-policy-operator" {"controller":
"remoteclusterconfig", "controllerGroup": "netcracker.com", "controllerKind": "RemoteClusterConfig", "RemoteClusterConfig": {"name":"remoteclusterconfig-ocp-cert-2","namespace":"network-policy-operator"}, "namespace": "network-policy-operator", "name": "remoteclusterconfig-ocp-cert-2", "reconcileID": "60b39a34-1b3e-4c68-ab95-a330e3ddcca5"}
2025-07-14T15:41:26Z INFO RemoteClusterConfig Reconciler loop has been finished {"controller": "remoteclusterconfig", "controllerGroup": "netcracker.com", "controllerKind": "RemoteClusterConfig", "RemoteClusterConfig": {"name":"remoteclusterconfig-ocp-cert-2","namespace":"network-policy-operator"}, "namespace":
"network-policy-operator", "name": "remoteclusterconfig-ocp-cert-2", "reconcileID": "60b39a34-1b3e-4c68-ab95-a330e3ddcca5"}
2025-07-14T15:41:26Z ERROR Reconciler error {"controller": "remoteclusterconfig", "controllerGroup": "netcracker.com", "controllerKind": "RemoteClusterConfig", "RemoteClusterConfig": {"name":"remoteclusterconfig-ocp-cert-2","namespace":"network-policy-operator"}, "namespace": "network-policy-operator", "name":
"remoteclusterconfig-ocp-cert-2", "reconcileID": "60b39a34-1b3e-4c68-ab95-a330e3ddcca5", "error": "identification error"}
```

### Root Cause

**Undefined**

### How to Resolve

The resoltion information for the DR authentication errors is specified below.

1. Check if the [DR Preparation](https://github.com/Netcracker/qubership-network-policy-operator/blob/main/docs/public/Installation.md#dr-preparation) has been fulfilled.
2. In case of TLS authentication usage, it could be known issue. The fix is to add `-tls` suffix in the DR `RoleBinding` in Network Policy Operator namespace, for example:

The original notation:

```yaml
...
- apiGroup: rbac.authorization.k8s.io
  kind: User
  name: cluster-2-secret
```

The valid notation:

```yaml
...
- apiGroup: rbac.authorization.k8s.io
  kind: User
  name: cluster-2-secret-tls
```
