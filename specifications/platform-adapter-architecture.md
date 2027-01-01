# Platform Adapter Architecture Specification

English | [日本語](platform-adapter-architecture.ja.md)

> Initial design baseline, not a list of implemented features. Use the [roadmap](../ROADMAP.md) for cross-project delivery order. The interfaces below are the reference conceptual examples, not finalized APIs.

- Filename: `platform-adapter-architecture.md`
- Type: Planning / Architecture Specification
- Scope: Docker Standalone, Docker Swarm, Kubernetes
- Related: [Management model](platform-management-model.md), [Docker specification](docker-standalone-swarm-platform-spec.md), [Kubernetes](kubernetes-future-support.md)

## 1. Purpose

Define a Platform Adapter architecture integrating Docker, Swarm and Kubernetes. The Control Plane provides a common management model and API; adapters handle platform-specific operations.

## 2. Design Goals

Manage multiple platform types through one UI; maintain a common model; preserve native features and constraints; minimize Control Plane changes when adding platforms; discover supported features dynamically via Capability; isolate failures by Platform Environment; enable future platform additions.

## 3. Non-goals

Initial requirements do not include complete automatic Compose-to-Kubernetes conversion, feature parity across platforms, identical internal resources, Kubernetes cluster provisioning, or implementing all adapters simultaneously. Abstract only concepts and operations that truly share semantics.

## 4. Overall Architecture

```text
                Management UI
                      |
                Go Control Plane
                      |
          Common Management Model
                      |
              Adapter Manager
                      |
        +-------------+-------------+
        |             |             |
   Docker Adapter  Swarm Adapter  Kubernetes Adapter
        |             |             |
     Go Agent      Go Agent      Kubernetes API
        |             |             |
   Docker Engine   Swarm Cluster  Kubernetes Cluster
```

Adapter Manager selects by Platform Type and Connection Type. This shows the initial direct route; see [three-layer architecture](three-layer-architecture.md) for future Controller integration.

## 5. Platform Type

`platform_type` identifies infrastructure, not connection/authentication: `docker_standalone`, `docker_swarm`, `kubernetes`.

## 6. Connection Type

Independent of Platform Type.

| Connection Type | Purpose |
| --- | --- |
| `docker_agent` | Docker Agent |
| `kubernetes_api` | Direct Kubernetes API |
| `kubernetes_agent` | Kubernetes-side Agent (future candidate) |

## 7. Adapter Responsibilities

Connection, environment information, health, capabilities, workload reads, deployment/resource operations, native error conversion, Observed State, Native Resource information. Control Plane owns users, Organizations, Projects, common authentication/authorization and audit.

## 8. Common Interfaces

Conceptual Go interfaces:

```go
type PlatformAdapter interface {
    InspectEnvironment(ctx context.Context) (*EnvironmentInfo, error)
    GetCapabilities(ctx context.Context) (*Capabilities, error)
    GetHealth(ctx context.Context) (*HealthStatus, error)
}
type WorkloadReader interface {
    ListWorkloads(ctx context.Context, req ListWorkloadsRequest) ([]Workload, error)
    GetWorkload(ctx context.Context, id string) (*Workload, error)
    GetWorkloadLogs(ctx context.Context, req LogsRequest) (LogStream, error)
}
type DeploymentOperator interface {
    Deploy(ctx context.Context, req DeployRequest) (*OperationResult, error)
    Update(ctx context.Context, req UpdateRequest) (*OperationResult, error)
    Delete(ctx context.Context, req DeleteRequest) (*OperationResult, error)
    Rollback(ctx context.Context, req RollbackRequest) (*OperationResult, error)
}
```

Design actual interfaces with sync/async and streaming semantics. Do not force every adapter to implement every interface.

## 9. Native Interfaces

Use platform-specific interfaces for operations that do not fit common semantics.

```go
type DockerSwarmOperations interface {
    ListNodes(ctx context.Context) ([]SwarmNode, error)
    ListServices(ctx context.Context) ([]SwarmService, error)
    ListTasks(ctx context.Context, serviceID string) ([]SwarmTask, error)
}
type KubernetesOperations interface {
    ListNamespaces(ctx context.Context) ([]Namespace, error)
    ListPods(ctx context.Context, namespace string) ([]Pod, error)
    ListDeployments(ctx context.Context, namespace string) ([]Deployment, error)
}
```

The Control Plane checks whether the adapter exposes the appropriate interface before invoking it.

## 10. Capability Model

Example identifiers:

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

Do not use only a Boolean. Distinguish `supported`, `unsupported`, `unknown`. Include constraints, supported versions, resource types, native or emulated implementation, and external dependencies when needed. Determine capability using actual environment version/settings as well as adapter implementation.

## 11. Common Model and Native Resource

| Concept | Docker | Kubernetes |
| --- | --- | --- |
| Workload | Container / Service | Pod / Deployment etc. |
| Replica | Service replica | Deployment replicas |
| Persistent Storage | Volume | PVC etc. |
| Routing | Proxy labels | Ingress / Gateway |
| Secret | Docker Secret etc. | Kubernetes Secret |

Keep Native References to identify real resources. Logical Component and native resources may not be one-to-one.

## 12. Artifact and Deployment Descriptor

OCI images are shared artifacts; placement is separate.

```text
Application
├── OCI Image
└── Deployment Descriptor
    ├── Docker Compose
    ├── Swarm Stack
    └── Kubernetes Manifest / Helm
```

Using the same image does not make descriptors interchangeable. Select by Platform Type.

## 13. Docker Adapter

Go Agent communicates with Docker Engine. Do not expose Docker Socket externally; use outbound Agent connections and mutual authentication such as mTLS; minimize agent authority; validate Docker Engine/API versions; execute Swarm operations on a Manager. Handle Standalone and Swarm differences inside Docker adapter implementations or separate feature adapters.

## 14. Kubernetes Adapter

Use Kubernetes API as the preferred candidate. Use kubeconfig or a scoped ServiceAccount, TLS, least-privilege RBAC, encrypted credential storage, rotation, namespace/scope control and API version compatibility. Kubernetes Agent is not initially mandatory; evaluate based on network and operational needs.

## 15. Error Handling

Map errors to a common form:

```text
connection_failed
authentication_failed
authorization_denied
resource_not_found
unsupported_operation
invalid_configuration
operation_timeout
rate_limited
platform_unavailable
conflict
```

Native errors may be retained as diagnostic metadata; never expose secrets in errors or logs.

## 16. Jobs and Idempotency

Integrate deployment/deletion with job management. Aim for safe repeated requests where possible. Correlate Job ID, Operation ID, target resource and state. An operation may complete after timeout; check Observed State before retrying.

## 17. State Synchronization

Adapters obtain observations. Control Plane detects and records drift. Combine periodic polling, Agent events, Kubernetes Watch and manual synchronization. Express available observations and methods through Capability.

## 18. Security

Separate credentials by adapter, encrypt at rest, verify certificates, authorize server-side, avoid excessive privilege, audit operations, redact secrets from logs and control access per Platform Environment.

## 19. Proposed Go Package Layout

```text
internal/
├── platform/
│   ├── model/
│   ├── registry/
│   ├── capability/
│   ├── adapter/
│   └── service/
├── adapters/
│   ├── docker/
│   │   ├── standalone/
│   │   ├── swarm/
│   │   └── agent/
│   └── kubernetes/
│       ├── client/
│       ├── discovery/
│       └── adapter/
├── deployment/
├── workload/
├── jobs/
└── security/
```

Logical example only; determine the actual package layout during initial implementation design.

## 20. Versioning and Tests

Track supported platform versions. Test common adapter contract, per-platform integrations, capabilities, authentication/authorization, timeouts, disconnection, retries/idempotency, resource create/update/delete and compatibility. Incrementally add real Docker, Swarm and Kubernetes environments.

## 21. Local Adoption Sequence

| Stage | Scope |
| --- | --- |
| A | Docker Standalone adapter |
| B | Common boundary and Capability |
| C | Swarm adapter |
| D | Kubernetes connection/discovery |
| E | Kubernetes workload reads |
| F | Kubernetes deployment |
| G | Kubernetes operations |

Define interfaces as implementation progresses rather than generalizing everything up front.

## 22. Open Questions

Dynamic adapter registration; adapter versioning; workload model details; descriptor storage/validation; direct Kubernetes API versus agent; capability caching/refresh frequency; need for adapter plugins.

## 23. Glossary

| Term | Meaning |
| --- | --- |
| Platform Adapter | Native platform operation layer |
| Adapter Manager | Adapter selection mechanism |
| Capability | Available platform feature |
| Native Resource | Platform-specific resource |
| Native Reference | Reference identifying native resource |
| OCI Artifact | OCI image or other OCI object |
| Deployment Descriptor | Platform placement definition |
| Control Plane | Shared management and control |
