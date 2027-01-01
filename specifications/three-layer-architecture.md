# Three-layer Architecture

English | [日本語](three-layer-architecture.ja.md)

> Initial design baseline, not a list of implemented features. Use the [roadmap](../ROADMAP.md) for project-wide sequence and [Platform Adapter architecture](platform-adapter-architecture.md) for conceptual adapter interfaces. Local phases and snippets are illustrative.

## 1. Document Scope

This document inherits the long-term architecture developed in docker-paas for Dokpurin. The three logical layers support multiple execution platforms including Docker Standalone, Swarm and Kubernetes through one management model. The initial release need not implement all layers: start with Control Plane and Platform Adapter Layer, leaving Controller Layer extensible. This is an initial design baseline, not a claim about existing code; verify consistency with detailed specifications and implementation.

## 2. Design Goals

The long-term goal is a common architecture integrating Docker, Swarm and Kubernetes.

- Separate the management model from native APIs and operations.
- Concentrate platform differences in adapters.
- Enable future automated deployment, recovery and scaling through controllers.
- Keep initial complexity low and extend progressively.
- Preserve platform-specific features through Capability and Native Interfaces instead of forced uniformity.

## 3. Architecture Overview

1. **Control Plane:** management model, APIs, authentication/authorization and policies.
2. **Controller Layer:** monitors state and reconciles Desired State with Observed State.
3. **Platform Adapter Layer:** encapsulates native APIs and resource operations behind interfaces.

```text
+--------------------------------------------------+
| Layer 1: Control Plane                           |
| Organization / Project / Application             |
| Platform Environment / Deployment Target         |
| API / Web UI / Authentication / Authorization    |
| Desired State / Policy Management                |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
| Layer 2: Controller Layer                        |
| Deployment / Health / Reconciliation             |
| Scaling / Resource Controllers                   |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
| Layer 3: Platform Adapter Layer                  |
| Docker Adapter | Swarm Adapter | Kubernetes Adapter
+--------------------------------------------------+
          |               |               |
          v               v               v
     Docker Engine   Swarm Cluster   Kubernetes API
```

Initial implementation omits Controller Layer and uses Platform Adapter Interface directly:

```text
Control Plane
  |
Platform Adapter Interface
  |
Docker Adapter
  |
Docker Engine
```

Retain adapter responsibilities and interfaces when inserting future controllers between Control Plane and adapters.

## 4. Layer 1: Control Plane

### 4.1 Responsibilities

Provide common management without exposing native API differences: Organization, Project, Application, Application Environment, Platform Environment registration, Deployment Targets, Shared Services, users/roles/permissions, API/UI, Desired State, policies, deployment/operation history and audit.

### 4.2 Management Model

Organization owns Projects and Platform Environments separately. Project manages Application and logical Application Environment; Platform Environment represents execution infrastructure. Deployment Targets associate Application/Shared Service with platform. Multiple Projects may use one Platform Environment.

### 4.3 Desired State

Manage user-requested state; illustrative example:

```yaml
application: web-app
deployment:
  image: example/web-app:v1.2.0
  replicas: 3
  resources:
    cpu: "1"
    memory: "512Mi"
```

Actual values and resource definition follow common model and adapter conversion. Control Plane avoids direct native API calls; initially call Adapter Interface and later normally request Controller operations.

## 5. Layer 2: Controller Layer

### 5.1 Responsibilities

Compare Desired State from Control Plane and Observed State from the platform, decide and coordinate needed operations using Platform Adapter Interface without platform-specific API dependency.

### 5.2 Controller Types

| Controller | Responsibility |
| --- | --- |
| Deployment | Coordinate deployment, update, deletion, rollback |
| Health | Workload status and health results |
| Reconciliation | Continuously resolve desired/observed differences |
| Scaling | Adjust replica counts according to policy |
| Resource | CPU, memory, storage operations |

Introduce incrementally based on need.

### 5.3 Desired and Observed State

Example: Desired replicas = 5, Observed replicas = 3. Scaling or Reconciliation Controller detects drift, requests change through Adapter, observes actual platform result, records convergence or unresolved state. Track in-progress, waiting and partial success as well as success/failure.

### 5.4 Auto Scaling

Scaling Controller adjusts Desired State using metrics and policies: CPU, memory, HTTP requests, response latency, worker queue length. Policy covers min/max replicas, scale-out/in thresholds, persistence, stabilization interval and rate of change.

Methods differ across infrastructure: PaaS-side control in Standalone, native service replica changes in Swarm and native integration such as HPA for Kubernetes. Separate horizontal workload scaling from host/cluster node scaling.

### 5.5 Execution Model

Combine event-driven and periodic observation. Design for idempotency, retry, timeout, backoff, concurrency control per resource, async Job tracking, operation/audit records, recovery after controller restart and independent environment failure boundaries.

## 6. Layer 3: Platform Adapter Layer

### 6.1 Responsibilities

Absorb differences in APIs, resource models, connection and operation methods. Do not embed Docker/Swarm/Kubernetes API details in Control Plane or controllers.

### 6.2 Adapter Types

| Adapter | Connection target | Operations |
| --- | --- | --- |
| Docker | Docker Engine | Container, Image, Volume, Network |
| Swarm | Swarm Manager | Service, Task, Node, Network |
| Kubernetes | Kubernetes API | Pod, Deployment, Service, PVC |

Kubernetes does not need Docker Engine and has an independent adapter.

### 6.3 Common Interfaces

Represent shared operations. Conceptual example (see [adapter specification](platform-adapter-architecture.md#8-common-interfaces) for reference conceptual signatures):

```go
type PlatformAdapter interface {
    InspectEnvironment(ctx context.Context) (*EnvironmentInfo, error)
    GetCapabilities(ctx context.Context) (*Capabilities, error)
    GetHealth(ctx context.Context) (*HealthStatus, error)
}
type DeploymentOperator interface {
    Deploy(ctx context.Context, req DeployRequest) (*OperationResult, error)
    Update(ctx context.Context, req UpdateRequest) (*OperationResult, error)
    Delete(ctx context.Context, req DeleteRequest) (*OperationResult, error)
    Rollback(ctx context.Context, req RollbackRequest) (*OperationResult, error)
}
type ScalingOperator interface {
    Scale(ctx context.Context, req ScaleRequest) error
}
```

Actual API must address asynchronous jobs, result/error classification, idempotency, cancellation and timeout. The example is not a finalized interface.

### 6.4 Capability

Discover platform/version-dependent features. Examples:

```text
workload.read
workload.logs.read
deployment.create
deployment.update
deployment.rollback
scaling.replicas
rolling_update
persistent_storage
network.manage
routing.ingress
secret.manage
node.read
events.read
metrics.read
```

Distinguish supported, unsupported and unknown; where relevant expose constraints, version dependency, native/emulated implementation and external dependencies.

### 6.5 Native Interface

Offer native operations that do not fit shared semantics. Do not hide important platform capabilities or distort their meaning for uniformity.

## 7. Layer Dependencies and Communication

Normal dependency direction: Control Plane → Controller Layer → Platform Adapter Layer. Initially permit Control Plane → Platform Adapter Layer. After controllers are introduced, route ordinary execution requests through them. Reverse state and event notifications must use explicit interfaces, events or state persistence. Avoid coupling to internal implementation of another layer.

## 8. Initial Implementation and Extension

### 8.1 Initial Scope

Implement Control Plane model/API and adapter interface; implement Docker Standalone adapter, and Swarm adapter as needed. Controller Layer is not initially mandatory; allow direct access to adapter interface.

### 8.2 Initial Extension Points

Separate interface and native implementation, Desired/Observed State, Capability checks, typed operation requests/results, asynchronous operation model, error/retry classification, operation/audit records, idempotent adapter design. Reserve necessary extension points without overbuilding a future controller infrastructure.

### 8.3 Local Implementation Phases

| Phase | Scope |
| --- | --- |
| 1 | Control Plane and Docker Standalone Adapter |
| 2 | Deployment / Health Controller |
| 3 | Reconciliation Controller |
| 4 | Swarm Adapter / Scaling Controller |
| 5 | Monitoring / Metrics / Auto Scaling |
| 6 | Kubernetes Adapter |
| 7 | Native Kubernetes integration |

This is a technical sequence candidate, to be adjusted with implementation and global roadmap priorities.

## 9. Constraints and Caveats

### 9.1 No policy decisions in adapters

Adapters obtain data and execute native operations. Control Plane policy or controllers decide whether to scale or recover.

### 9.2 No native APIs in controllers

Use common interfaces; handle native differences through Adapter and Capability.

### 9.3 Avoid complete homogenization

Use both common model and Native Interfaces where semantics or constraints differ.

### 9.4 Distinguish scaling targets

Application replicas and host/cluster node count have different lifecycles and permissions. Initial autoscaling targets workloads; node autoscaling requires separate design.

### 9.5 Shared Services

Databases cannot always scale like web applications. Consider integrity, replication and failover; define behavior per service type.

## 10. Related Specifications

| Document | Responsibility |
| --- | --- |
| This document | Layer responsibilities, dependencies and staged adoption |
| [Management model](platform-management-model.md) | Organization, Project, Application, Platform Environment |
| [Platform Adapter](platform-adapter-architecture.md) | Adapter interfaces, Capability, connection and operation |
| [Docker Standalone / Swarm](docker-standalone-swarm-platform-spec.md) | Detailed runtime requirements |
| [Future Kubernetes](kubernetes-future-support.md) | Integration sequence, API/resources/native functions |

If documents and code differ, check priorities among accepted specifications, implementation and planning documents before changing implementation.

## 11. Adoption Policy

1. Adopt Control Plane, Controller Layer and Platform Adapter Layer as the long-term architecture.
2. Begin with two logical layers: Control Plane and Platform Adapter Layer.
3. Account for interface, Capability, Desired/Observed State and operation results early.
4. Introduce controllers progressively based on actual needs.
5. Controllers use shared interfaces rather than native API dependencies.
6. Preserve native features using Capability and Native Interfaces; avoid overgeneralization.
7. Make autoscaling, automatic recovery and continuous reconciliation core future controller functions.

Keep early development manageable while enabling integrated multi-platform and automated operation in the future.
