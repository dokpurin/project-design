# Architecture

English | [日本語](ARCHITECTURE.ja.md)

## Architecture baseline

Dokpurin separates **Control Plane**, **Controller Layer**, and **Platform Adapter Layer**. These are logical layers, not a requirement to deploy three separate services.

```mermaid
flowchart TD
  CP[Control Plane] --> CT[Controller Layer - future]
  CP -. Initial direct path .-> AM[Platform Adapter Interface]
  CT --> AM
  AM --> D[Docker Standalone Adapter]
  AM --> S[Swarm Adapter - planned]
  AM --> K[Kubernetes Adapter - future]
  D --> A[Go Agent / Docker Engine]
  S --> B[Go Agent / Swarm Cluster]
  K --> C[Kubernetes API]
```

The initial system omits the Controller Layer and uses the adapter interface directly. Later, controllers coordinate deployment, health, reconciliation and scaling. The adapter owns platform-specific execution, not policy decisions.

## Management model

Organization owns Projects and Platform Environments independently. A Project groups Applications and logical Application Environments. Applications contain logical Components. Deployment Targets bind applications or independent Shared Services to the appropriate Platform Environment and optional platform scope.

```mermaid
flowchart LR
  O[Organization] --> P[Project]
  O --> E[Platform Environment]
  P --> A[Application]
  P --> L[Application Environment]
  P --> SS[Shared Service]
  A --> DT[Deployment Target]
  SS --> DT
  L -. Context .-> DT
  DT --> E
```

One Platform Environment represents one Docker Engine or one independent cluster. Deployment Targets do not imply automatic portable deployment descriptors or storage migration. Shared database servers may serve several applications using separate databases, users and credentials.

## Runtime boundary

- Keep Platform Type separate from Connection Type.
- Determine available operations through Capability, including unknown/unsupported states, constraints and native/external dependencies.
- Use native interfaces for platform-specific resources.
- Share OCI artifacts; keep Compose, Swarm Stack and Kubernetes descriptors distinct.
- Separate Desired State from Observed State, including freshness and drift. Use asynchronous jobs for long-running operations and record results, retries and audit history.

## Proposed technology baseline

| Component | Direction |
| --- | --- |
| Management UI | Astro SSR |
| Control Plane and Docker Agent | Go |
| State and configuration | PostgreSQL |
| Jobs/cache/notifications | Redis |
| Image build | Build Worker / BuildKit |
| Image distribution | OCI Registry |
| HTTP/HTTPS routing | Traefik |
| API | REST / OpenAPI |

These choices are the inherited design baseline; concrete versions, deployment topology, registry ownership and upgrade mechanisms remain implementation decisions.

## Security and operations

Docker operations use an authenticated Agent connection rather than an externally exposed Docker socket. Prefer outbound agent connections and mutual authentication (such as mTLS). Scope credentials, verify peer identity, protect secrets at rest and in logs, authorize every sensitive API operation and record audit events. A Docker socket grants substantial host authority; agent placement and host trust must be explicitly documented.

Keep infrastructure failure boundaries independent. Backups must be restorable; storage and database consistency require service-specific design. Swarm migration is an explicit migration workflow, not a setting toggle.

## Detailed documents

- [Three-layer architecture](specifications/three-layer-architecture.md): layer responsibilities and staged adoption.
- [Management model](specifications/platform-management-model.md): logical ownership and resource relationships.
- [Platform adapter](specifications/platform-adapter-architecture.md): canonical conceptual interfaces and Capability.
- [Docker Standalone / Swarm](specifications/docker-standalone-swarm-platform-spec.md): execution requirements.
- [Future Kubernetes support](specifications/kubernetes-future-support.md): future integration plan.

The [roadmap](ROADMAP.md) defines the cross-project sequence. Detailed implementation sequences in specifications are local dependencies, not separate release commitments. Actual implementation must be verified against the code and tests.
