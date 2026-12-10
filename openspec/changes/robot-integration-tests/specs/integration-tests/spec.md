# Spec Delta

## Purpose

Lets anyone who deploys NPO with its Helm charts run an in-cluster test suite that verifies the
installation and read the result from the test pod, without access to the out-of-cluster e2e setups.
Enabling the tests requires the deploying user to be allowed to create the three test namespaces.

## ADDED Requirements

### Requirement: Integration tests are disabled by default

The `network-policy-operator-cr` chart SHALL NOT render any integration test resources unless
`integrationTests.install` is `true`.

#### Scenario: Default install

- **WHEN** the CR chart is installed with default values
- **THEN** no test Deployment, ServiceAccount, Roles, ClusterRole, bindings or test namespaces are
  created
- **AND** the rendered resources are the same as without the integration tests feature

#### Scenario: Integration tests enabled

- **WHEN** the CR chart is installed with `integrationTests.install: true`
- **THEN** an integration test Deployment with one replica is created in the operator namespace
- **AND** the test namespaces are created

### Requirement: Tests run on every install and upgrade

When integration tests are enabled, the test pod SHALL run the suite each time the Helm release is
installed or upgraded, against the operator version of that release.

#### Scenario: Run after install

- **WHEN** the CR chart is installed with `integrationTests.install: true`
- **THEN** the test pod runs the suite once the operator and the CRs are deployed

#### Scenario: Run after upgrade

- **WHEN** an existing release is upgraded with `integrationTests.install: true`
- **THEN** a new test pod replaces the previous one and runs the suite against the upgraded
  operator

### Requirement: Test result in the pod log

The test pod SHALL write to its log the test run summary with the number of tests run, passed and
failed, and a final line that states whether all selected tests passed.

#### Scenario: All tests pass

- **WHEN** every selected test passes
- **THEN** the log contains the summary with zero failed tests and a final line stating that the
  tests passed

#### Scenario: A test fails

- **WHEN** at least one selected test fails
- **THEN** the log contains the summary with the number of failed tests, the name and error of
  each failed test, and a final line stating that the tests failed

### Requirement: Test result in pod readiness

The test pod SHALL become Ready only after a run in which all selected tests passed, and SHALL stay
not Ready while the run is in progress or after a failed run.

#### Scenario: Passed run

- **WHEN** a run finishes with all selected tests passed
- **THEN** the test pod becomes Ready and stays running

#### Scenario: Failed or running

- **WHEN** a run is still in progress, or has finished with at least one failed test
- **THEN** the test pod is not Ready

### Requirement: Test selection by tags

The chart SHALL let the deployer select which tests run with `integrationTests.tags`, and SHALL run
all tests that apply to the installation when no tags are set.

#### Scenario: Tags set

- **WHEN** `integrationTests.tags` selects a subset of tests
- **THEN** only the selected tests run and appear in the summary

#### Scenario: No tags set

- **WHEN** `integrationTests.tags` is empty
- **THEN** all tests that apply to the installation run

### Requirement: Test run time limit

The test run SHALL stop after `integrationTests.timeout` and report the run as failed if it has not
finished by then.

#### Scenario: Run exceeds the limit

- **WHEN** a run takes longer than `integrationTests.timeout`
- **THEN** the run is stopped, the log states that the time limit was reached, and the pod is not
  Ready

### Requirement: Least-privilege access for tests

The test pod SHALL use its own ServiceAccount in the operator namespace, with namespaced Roles in
the operator namespace and in the test namespaces, and cluster-scoped access SHALL be limited to
reading `netcracker.com` `networkpolicyconfigs`.

#### Scenario: Test permissions

- **WHEN** integration tests are enabled
- **THEN** the test ServiceAccount can read pods and RemoteClusterConfigs in the operator namespace
- **AND** it can read, create and delete pods and services and read pod logs and Calico
  NetworkPolicies in the test namespaces
- **AND** it can read NetworkPolicyConfigs
- **AND** no ClusterRole or ClusterRoleBinding with other permissions is created for the tests

#### Scenario: No cluster-scoped writes

- **WHEN** the suite runs
- **THEN** it creates no cluster-scoped resource and modifies no NetworkPolicyConfig,
  RemoteClusterConfig or NetworkPolicy

### Requirement: Operator pods are verified

The suite SHALL verify that every operator pod of the installation is Running and Ready.

#### Scenario: Operator healthy

- **WHEN** all operator pods are Running and Ready
- **THEN** the pod check passes

#### Scenario: Operator not ready

- **WHEN** an operator pod is not Running or not Ready within the run time limit
- **THEN** the pod check fails and names the pod

#### Scenario: Multiple replicas

- **WHEN** the operator runs with more than one replica
- **THEN** every replica must be Running and Ready for the check to pass

### Requirement: NetworkPolicyConfig is verified

The suite SHALL verify that a NetworkPolicyConfig with the configured name exists, carries the
`enabled`, `allowAnnotation`, `controlPlane` and `implicitNamespaces` values the chart passed to the
suite, and reports the `DefaultApplied` condition.

#### Scenario: Configuration applied

- **WHEN** the suite reads the NetworkPolicyConfig named in the chart values
- **THEN** the resource exists and its spec matches the values passed in the chart environment
- **AND** the `DefaultApplied` condition is `True` within the run time limit

#### Scenario: Network policies disabled

- **WHEN** `networkPolicies.enabled` is `false`
- **THEN** the generated-policy and connectivity checks do not run, the log states the reason, and
  the run does not fail

### Requirement: Generated policies are verified

When policies are enabled, the suite SHALL verify that each test namespace receives the generated
Calico NetworkPolicies.

#### Scenario: Policies generated

- **WHEN** the operator has reconciled a test namespace
- **THEN** the within-namespace, allowed-from and default-deny NetworkPolicies exist in it (with the
  Tier prefix when one is used)
- **AND** they carry the generated-policy label

#### Scenario: Default Tier in use

- **WHEN** the installation uses a `defaultTier`
- **THEN** the suite finds the policies by their generated label and the name suffix
  (`<defaultTier>.allow-within-ns`), so the check passes with or without a Tier

#### Scenario: Scope configured

- **WHEN** `networkPolicies.scope` is not empty
- **THEN** the test namespaces carry the same labels, the operator processes them, and the
  generated-policy checks run

### Requirement: Within-namespace connectivity is allowed

The suite SHALL verify that a client pod reaches an echo server in the same test namespace, both by
pod IP and by service.

#### Scenario: Pod to pod

- **WHEN** a client pod connects to the echo pod address in its own namespace
- **THEN** the connection succeeds with HTTP `200` within the run time limit

#### Scenario: Pod to service

- **WHEN** a client pod connects to the echo service in its own namespace
- **THEN** the connection succeeds with HTTP `200` within the run time limit

### Requirement: Cross-namespace connectivity is denied by default

When no allowance applies to the source namespace, the suite SHALL verify that traffic to a target
namespace is denied.

#### Scenario: Traffic denied

- **WHEN** a client pod in the source namespace connects to the echo pod address and the echo
  service in the plain target namespace
- **THEN** the connection fails within the run time limit

#### Scenario: An allowance applies

- **WHEN** the source namespace is listed in `implicitNamespaces`, or a `namespacesRules` entry
  allows it
- **THEN** the denied check does not run, the log states the reason, and the corresponding allowed
  check runs instead

### Requirement: Allowed-from annotation is honoured

When the operator honours the annotation (`namespacesRules` empty and `allowAnnotation` set), the
suite SHALL verify that an annotated target namespace accepts traffic from the source namespace.

#### Scenario: Annotated target

- **WHEN** a client pod in the source namespace connects to the echo pod address and the echo
  service in the annotated target namespace
- **THEN** the connection succeeds with HTTP `200` within the run time limit

#### Scenario: Annotation not applicable

- **WHEN** `namespacesRules` is not empty
- **THEN** the annotation check does not run and the log states the reason

#### Scenario: Annotation value is empty

- **WHEN** `allowAnnotation` is empty
- **THEN** the operator's built-in default `network-policy.netcracker.com/allowed-from` applies, the
  chart annotates the target namespace with it, and the check runs

### Requirement: implicitNamespaces is honoured

When the source namespace is listed in `implicitNamespaces`, the suite SHALL verify that traffic to
a namespace without an annotation is allowed.

#### Scenario: Source implicitly allowed

- **WHEN** the source namespace is in `implicitNamespaces`
- **THEN** a client pod in it reaches the echo pod address and the echo service in the plain target
  namespace with HTTP `200` within the run time limit

#### Scenario: Source not implicitly allowed

- **WHEN** the source namespace is not in `implicitNamespaces`
- **THEN** the check does not run and the log states the reason

### Requirement: namespacesRules is honoured

When a `namespacesRules` entry allows the source namespace to the plain target namespace, the suite
SHALL verify that the traffic is allowed.

#### Scenario: Rule allows the traffic

- **WHEN** a rule allows the source namespace to the plain target namespace
- **THEN** a client pod in the source namespace reaches the echo pod address and the echo service in
  the plain target namespace with HTTP `200` within the run time limit

#### Scenario: No rule for the traffic

- **WHEN** no rule allows the source namespace to the plain target namespace
- **THEN** the check does not run and the log states the reason

### Requirement: DR configuration is verified when installed

When `dr.install` is `true`, the suite SHALL verify that the RemoteClusterConfig exists and reports
the `Coupled` condition. Cross-cluster connectivity is out of scope.

#### Scenario: DR installed

- **WHEN** `dr.install` is `true`
- **THEN** the configured RemoteClusterConfig exists in the operator namespace
- **AND** its `Coupled` condition is `True` within the run time limit

#### Scenario: DR not installed

- **WHEN** `dr.install` is `false`
- **THEN** the DR checks do not run and the log states the reason

#### Scenario: Cross-cluster matrix not run

- **WHEN** the suite runs, in standalone or DR mode
- **THEN** it sends no traffic to another cluster and the log states that the cross-cluster matrix
  stays in the nightly

### Requirement: Test resources are cleaned up

The suite SHALL label the pods, services and client pods it creates and SHALL delete them when the
run finishes, whether the run passes or fails. The suite SHALL NOT delete the test namespaces, which
belong to the release.

#### Scenario: Run finishes

- **WHEN** a run finishes, whether passed or failed
- **THEN** the pods, services and client pods that the suite created are deleted
- **AND** the test namespaces and the network policies remain

#### Scenario: Stale fixtures from a previous run

- **WHEN** a run starts and labeled fixtures from an earlier run exist in the test namespaces
- **THEN** the suite deletes them before creating its own

### Requirement: Container hardening is verified

The suite SHALL verify that the operator container follows the platform container hardening rules
checked by the shared integration test base image.

#### Scenario: Hardened container

- **WHEN** the operator container runs with the security settings set by the chart
- **THEN** the container hardening check passes

#### Scenario: Hardening rule broken

- **WHEN** the operator container breaks a hardening rule
- **THEN** the container hardening check fails and names the container and the rule
