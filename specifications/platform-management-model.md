# Platform Management Model Specification

English | [日本語](platform-management-model.ja.md)

> Initial design baseline, not a list of implemented features. Use the [roadmap](../ROADMAP.md) for cross-project delivery order and the [adapter specification](platform-adapter-architecture.md) for conceptual adapter interfaces. Local sequences and snippets are design examples, not independent release plans or API contracts.

- Filename: `platform-management-model.md`
- Type: Planning / Architecture Specification
- Scope: Docker Standalone, Docker Swarm, Kubernetes
- Related: [Docker specification](docker-standalone-swarm-platform-spec.md), [Adapter architecture](platform-adapter-architecture.md), [Future Kubernetes support](kubernetes-future-support.md)

## 1. Purpose

Define a common management model for integrating multiple execution platforms. Organization, Project, Application and Platform Environment are shared concepts independent of container execution technology. The long-term goal is a common architecture for Docker, Swarm and Kubernetes.

## 2. Design principles

1. Separate organizational/project structure from execution infrastructure.
2. Do not make Platform Environment a child of Project.
3. Use Deployment Target to associate applications with execution platforms.
4. Do not force platform-specific information into the shared model.
5. Manage Shared Services independently of applications.
6. Allow future Kubernetes integration.
7. Distinguish the logical model from its physical database implementation.

## 3. Management hierarchy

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
    ├── Docker Swarm
    └── Kubernetes
```

Organization owns Projects and Platform Environments separately; Deployment Target associates these independent management objects.

## 4. Organization

The top-level management unit. Responsibilities: users/members, Projects, Platform Environments, Organization Shared Services, common policies, permissions and audit records. Cross-organization resource sharing requires explicit sharing and authorization.

## 5. Project

A logical group of applications and related services. It contains Application Environments, Applications, Components, Project Shared Services, deployment settings, and environment variable/Secret references. It does not own the platform itself. A project's applications may target different Platform Environments for development and production.

## 6. Application Environment

A logical application environment, such as Development, Staging, Production or Testing. It does not identify a platform type or cluster. Production may target Docker Standalone or Kubernetes. Do not fix a one-to-one relationship with Platform Environment.

## 7. Application and Component

Application is a deployable management unit; Component is an individual logical execution element.

```text
Application: example-web
├── web
├── api
├── worker
└── scheduler
```

A Component is not identical to a physical resource: it may map to Docker Container/Service or Kubernetes Deployment/StatefulSet, and cardinality is not necessarily one-to-one.

## 8. Platform Environment

Management unit of actual workload infrastructure, owned by Organization independently of Project.

| Platform Type | Meaning |
| --- | --- |
| `docker_standalone` | One Docker Engine |
| `docker_swarm` | One independent Docker Swarm cluster |
| `kubernetes` | One Kubernetes cluster |

Example fields: name, Platform Type, connection method and endpoint, credential reference, platform version, health, capability, agent/API connection state, last synchronization time, platform metadata.

## 9. Platform Type and Runtime Mode

Identify platforms using `platform_type`.

```yaml
platform_type: docker_swarm
```

Values: `docker_standalone`, `docker_swarm`, `kubernetes`. Do not duplicate `runtime_mode` as a primary common identifier. Store it only when needed in Docker-specific metadata:

```yaml
platform_type: docker_swarm
platform_metadata:
  docker:
    runtime_mode: swarm
    swarm_cluster_id: "..."
```

This avoids imposing Docker's runtime mode on Kubernetes.

## 10. Connection Type

Connection method is independent of Platform Type. Examples: `docker_agent`, `kubernetes_api`, `kubernetes_agent`. Allow different connection methods for the same platform type; do not conflate them.

## 11. Deployment Target

Connects an Application or Shared Service to Platform Environment.

```text
Application
  └── Deployment Target
        ├── Platform Environment
        ├── Platform Scope
        └── Deployment Configuration
```

Fields may include Application/Shared Service ID, Platform Environment ID, Application Environment, platform scope (e.g. namespace), deployment configuration, Descriptor, resource limits, routing, and deployment state. One Application can have multiple targets and deploy to multiple platforms.

## 12. Shared Service

Independent lifecycle from Application. Examples: MariaDB, PostgreSQL, Redis, Object Storage, Message Broker.

| Type | Scope |
| --- | --- |
| Project Shared Service | Shared within a Project |
| Organization Shared Service | Shared within Organization |

A Shared Service has a Deployment Target. Sharing a database server still requires separate per-application databases, users and credentials. Applications obtain connection information through references rather than directly administering the service.

## 13. Environment Variables and Secrets

Distinguish ordinary configuration from secrets such as passwords, API tokens and private keys. Encrypt secrets at rest and prevent accidental exposure in UI, API and logs. Manage reference scope at Organization, Project, Application Environment, Application or Deployment Target. Adapters convert secrets to platform-appropriate formats.

## 14. Network and Storage

Manage logical requirements or references in the common model; delegate native creation and attachment to adapters.

| Concept | Docker | Kubernetes |
| --- | --- | --- |
| Network | Bridge / Overlay | CNI / Service |
| Persistent Storage | Volume | PersistentVolumeClaim |
| Routing | Proxy / Label | Ingress / Gateway |
| Secret | Docker Secret etc. | Kubernetes Secret |

Similar-looking resources are not necessarily behaviorally equivalent.

## 15. Platform Resource

An actual resource such as Docker Container, Service, Network or Volume; Kubernetes Deployment, Pod, Service or PVC. Separate it from logical Component. Store native resource ID, resource type, Native Reference and Observed State.

## 16. Desired State and Observed State

Desired State is the requested state; Observed State is the state obtained from the platform. Detect differences as drift. Store last synchronization and freshness; disconnected platforms must not be shown as having fresh observations.

## 17. Jobs and Deployment History

Long-running deployment, deletion, update and backup operations are Jobs. Record Job ID, Organization/Project, Platform Environment, actor, operation, status, start/end times, logs, errors and retry information. Maintain application deployment history separately from Job history.

## 18. Authorization Model

Scope permissions to Organization, Project, Platform Environment and Application.

| Example role | Responsibility |
| --- | --- |
| admin | Manage Organization |
| operator | Operate Platform Environment |
| developer | Develop/deploy Application |
| viewer | Read-only access |

Role names are preliminary; define the final permission matrix during implementation. Enforce authorization in the API, not just the UI.

## 19. Database Adoption

Design the initial database schema from the logical model defined in this document. Define data semantics, foreign keys and dependencies, API contracts, Platform Environment relationships, and user and permission relationships. Agree on the logical model before implementing the physical schema. For future schema changes, verify compatibility, data integrity and rollback procedures.

## 20. Local Implementation Sequence

1. Organize Organization and Project.
2. Separate Application Environment and Application.
3. Introduce common Platform Environment.
4. Introduce Deployment Target.
5. Implement independent Shared Service management.
6. Separate Platform Resource from logical Component.
7. Introduce Desired/Observed State.
8. Integrate the Platform Adapter.
9. Add Kubernetes-specific scope and resources.

## 21. Glossary

| Term | Meaning |
| --- | --- |
| Organization | Top-level management unit |
| Project | Application grouping |
| Application Environment | Logical development/production environment |
| Application | Deployable application |
| Component | Logical application element |
| Platform Environment | Infrastructure management unit |
| Platform Type | Kind of platform |
| Connection Type | Connection method |
| Deployment Target | Application placement configuration |
| Shared Service | Independently managed shared service |
| Platform Resource | Actual platform resource |
| Platform Scope | Scope within platform, e.g. namespace |
