# @ankhorage/kubernetes

## 0.9.2

### Patch Changes

- 5aae581: Update infrastructure contracts to the current version.

## 0.9.1

### Patch Changes

- 48cd31a: Add canonical repository metadata for tooling and managed-agent consumers.

## 0.9.0

### Minor Changes

- 27a49cd: Require the canonical Contracts 26 infrastructure workload and credential contracts, and publish Node ESM-safe internal module specifiers.

## 0.8.2

### Patch Changes

- 5277af2: Consume the Contracts 22 canonical workload port, file, persistence, and dependency registries.

## 0.8.1

### Patch Changes

- 307bb2a: Honor explicit resource-scoped deletion confirmation for persistent Kubernetes resources whose safe default retention is `retain`.

## 0.8.0

### Minor Changes

- fa62391: Seed explicitly opted-in persistent volumes from workload image contents before Kubernetes workload startup.

## 0.7.3

### Patch Changes

- 97fccc2: Allow transient Deployment `CrashLoopBackOff` states to recover within a bounded readiness grace period while keeping hard startup failures immediately fatal.

## 0.7.2

### Patch Changes

- 37db3df: Gate Kubernetes reconciliation on readiness-relevant workload dependencies so dependent resources are not applied before their dependencies are ready.

## 0.7.1

### Patch Changes

- c334787: Fail fast on terminal Kubernetes workload readiness failures and share one timeout budget across the readiness run.

## 0.7.0

### Minor Changes

- 2d8c1c9: Project an optional published workload port as an exact Kubernetes host port.

## 0.6.0

### Minor Changes

- ad29e61: Materialize workload templates containing privileged segments only at the Kubernetes apply boundary.

## 0.5.0

### Minor Changes

- dc009b7: Materialize keyed control-plane credentials only at the Kubernetes API apply boundary.

## 0.4.0

### Minor Changes

- e3c0081: Add a shell-free, authenticated kubectl API adapter for concrete Kubernetes runtime integrations.

## 0.3.0

### Minor Changes

- cc70cf4: Export the API-independent Kubernetes desired-resource projection for complete pre-cluster runtime planning and consume the current Contracts runtime boundary.

## 0.2.0

### Minor Changes

- 77fdbe4: Implement provider-neutral Kubernetes workload projection, reconciliation, lifecycle status, outputs, readiness, runtime secret materialization, and safe owned-resource removal.

## 0.1.0

### Minor Changes

- 198dfe9: Publish the initial provider-neutral infrastructure package foundation.

## 0.0.0

Initial unpublished package state.
