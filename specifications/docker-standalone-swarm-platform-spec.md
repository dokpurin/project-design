# Docker Standalone / Docker Swarm Platform Specification

English | [日本語](docker-standalone-swarm-platform-spec.ja.md)

> Initial design baseline, not a list of implemented features. Use the [roadmap](../ROADMAP.md) for cross-project sequencing and [Adapter architecture](platform-adapter-architecture.md) for conceptual interfaces; snippets and local sequences are illustrative.

- Filename: `docker-standalone-swarm-platform-spec.md`
- Type: Planning / Architecture Specification
- Scope: Docker Standalone and Docker Swarm
- Related: [Management model](platform-management-model.md), [Adapter architecture](platform-adapter-architecture.md), [Kubernetes](kubernetes-future-support.md)

## 1. Purpose

Define the execution architecture and functional requirements of a PaaS managing Docker Standalone and Docker Swarm. The long-term goal is a common architecture integrating Docker, Swarm and Kubernetes. Prioritize Standalone, then Swarm, and eventually Kubernetes. Use a common management model and Platform Adapter rather than forcing native operations and resources into an identical structure.

## 2. Design Principles

1. Treat Standalone and Swarm as distinct Platform Types.
2. One Platform Environment represents one independent execution platform.
3. Manage multiple independent Swarm clusters.
4. Support standalone operation without Swarm as a first-class mode.
5. Use a Go Agent for Docker Engine operations in principle.
6. Never expose the Docker socket directly to external networks.
7. Separate Desired State and Observed State.
8. Execute long-running operations as asynchronous Jobs.
9. Isolate failures between Platform Environments.
10. Preserve extensibility for Kubernetes.

## 3. System Components

| Component | Role |
| --- | --- |
| Astro SSR Web UI | Management console |
| Go Control Plane | API, authorization, management data and Jobs |
| PostgreSQL | Management data, configuration, state and history |
| Redis | Job queue, cache, notifications and related tasks |
| Go Agent | Docker Engine communications and actions |
| Build Worker | Application build |
| BuildKit | Container image build |
| OCI Registry | Image storage |
| Traefik | HTTP/HTTPS routing |

Use authenticated communication, preferably Agent outbound connections to Control Plane with mutual authentication such as mTLS. Place the Standalone Agent at its managed Docker Engine; for Swarm, use an Agent on a Manager Node able to perform cluster operations.

## 4. Platform Environment

| Platform Type | Managed object |
| --- | --- |
| `docker_standalone` | One Docker Engine |
| `docker_swarm` | One independent Swarm Cluster |
| `kubernetes` | One Kubernetes cluster (future) |

Never merge distinct Swarm clusters into one logical cluster. Store connection information, authentication references, platform type/version, Capability, Health and Observed State.

## 5. Docker Runtime Adapter

Execute Docker operations through the Runtime Adapter. Conceptual example (the [adapter specification](platform-adapter-architecture.md#8-common-interfaces) defines the reference conceptual signatures):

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

Separate common and native interfaces; do not force Docker-specific operations into shared interfaces.

## 6. Standalone and Swarm Differences

| Feature | Docker Standalone | Docker Swarm |
| --- | --- | --- |
| Container | Supported | Runs as Task |
| Compose | Supported | Stack deployment with supported descriptor subset |
| Service | No Swarm Service | Supported |
| Node management | Single Engine | Supported |
| Replicas | External control etc. | Supported |
| Placement | No Swarm placement | Supported |
| Overlay network | Different from normal standalone networking | Supported |
| Rolling update | Custom control | Service functionality |
| Cluster scheduling | Not supported | Supported |

Distinguish unavailable features in the UI. Do not pretend unsupported features exist.

## 7. Detecting Swarm Mode

Use observed Docker Engine state, not just UI settings.

- `inactive`: not in Swarm.
- `active`: joined Swarm.
- `pending` etc.: requires state confirmation.
- `unknown`: unavailable, e.g. Agent disconnected.

Warn on a Runtime Mode Mismatch between management data and actual state. Swarm init, join and leave are not initial requirements; register clusters prepared by administrators. Verify the Agent is on a Manager when manager operations are required.

## 8. Switching Between Standalone and Swarm

Treat switching as explicit migration rather than a setting conversion:

1. Inspect current infrastructure.
2. Back up applications and data.
3. Prepare destination Platform Environment.
4. Verify settings and Deployment Descriptor.
5. Redeploy to destination.
6. Verify data and communication paths.
7. Switch DNS/routing.
8. Stop or delete the source.

Distinguish migration from ordinary Update operations.

## 9. Management Hierarchy

```text
Organization
├── Projects
│   ├── Application Environments
│   ├── Applications
│   │   └── Components
│   └── Project Shared Services
│
└── Platform Environments
    ├── Docker Standalone
    └── Docker Swarm
```

Project and Platform Environment are independent. A Deployment Target associates Application or Shared Service with a Platform Environment. Multiple projects may use an environment; one project may deploy to multiple environments.

## 10. Shared Service

Manage database and other Shared Services independently from component lifecycle, e.g. MariaDB, PostgreSQL, Redis, Object Storage, Message Broker. Support Project-level and Organization-level sharing. Use separate databases, users and credentials for each application on a shared database server.

## 11. Deployment

Manage deployment as a Job:

1. Accept deployment request.
2. Authenticate and authorize.
3. Validate Deployment Target.
4. Validate Capability.
5. Build or retrieve image.
6. Validate Deployment Descriptor.
7. Deploy through Runtime Adapter.
8. Obtain Observed State.
9. Record outcome.
10. Notify Job completion.

Standalone uses Container or Compose; Swarm uses Service or Stack. Record status, start/end time, logs, errors, retry count and requester.

## 12. API

Prefer REST API documented with OpenAPI.

```text
/api/v1/organizations
/api/v1/projects
/api/v1/platform-environments
/api/v1/applications
/api/v1/deployment-targets
/api/v1/deployments
/api/v1/jobs
```

Native operations may use separate APIs. Define initial API contracts using the common management model; consider compatibility for future API changes. Long-running operations return Job IDs for separate status retrieval.

## 13. Network and Storage

Standalone uses Bridge or other appropriate networks; Swarm uses Overlay or other supported networks. Do not implicitly share networks across Platform Environments. Storage must respect placement. Swarm local volumes are node-dependent and do not guarantee data availability after rescheduling. Consider shared/distributed storage and backup/restore when needed.

## 14. Security

Do not expose Docker Socket. Authenticate/encrypt Agent-Control Plane communication; issue per-agent credentials; never store secrets as plaintext in DB; authorize each API; validate Job input; prevent shell injection; audit important actions; support Agent revocation and credential rotation.

## 15. Desired State and Observed State

Separate requested and observed states, recording differences as Drift. Combine polling and event notifications. Preserve last observation time during disconnection so stale data is not mistaken for current state.

## 16. Failure Handling

Isolate environments and distinguish Agent disconnect, Docker Engine outage, Swarm Manager failure, registry connectivity and deployment failure. Manage timeout, retry, cancellation and manual reruns; never blindly retry destructive operations.

## 17. Initial Release Scope

Prioritize Standalone registration/connectivity, Docker Engine information, container listing/detail, Compose deployments, image management, basic network/volume information, Jobs, logs, secrets and audit records. Swarm adds Node, Service, Task and Stack information and basic operations. Automatic Swarm cluster setup, HA, distributed storage and Kubernetes are not initial requirements.

## 18. Local Implementation Phases

| Phase | Scope |
| --- | --- |
| 1 | Control Plane and Docker Standalone |
| 2 | Agent and Runtime Adapter |
| 3 | Application and Deployment management |
| 4 | Swarm |
| 5 | Shared Service and operations |
| 6 | Common boundaries for future Kubernetes |

## 19. Open Questions

Agent auto-update; Build Worker placement/scaling; registry ownership; multiple Swarm Managers; standard volume backup approach; Traefik management scope; descriptor versioning; initial database schema and future schema migration policy.

## 20. Glossary

| Term | Meaning |
| --- | --- |
| Control Plane | Management APIs, state and Jobs |
| Agent | Program connected to platform to execute actions |
| Platform Environment | One execution platform |
| Platform Type | Kind of execution platform |
| Runtime Adapter | Abstraction of platform-specific actions |
| Capability | Available platform function |
| Deployment Target | Placement of application/service |
| Desired State | Requested state |
| Observed State | Actual observed state |
| Shared Service | Independent service used by multiple applications |
| Job | Asynchronous operation |
