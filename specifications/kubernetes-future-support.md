# Future Kubernetes Support Specification

English | [日本語](kubernetes-future-support.ja.md)

> Future design, not an initial release requirement or implemented capability. Use [roadmap](../ROADMAP.md) for project delivery order and [Adapter architecture](platform-adapter-architecture.md) for conceptual interfaces.

- Filename: `kubernetes-future-support.md`
- Type: Planning / Future Architecture Specification
- Scope: Kubernetes
- Related: [Docker specification](docker-standalone-swarm-platform-spec.md), [Management model](platform-management-model.md), [Adapter architecture](platform-adapter-architecture.md)

## 1. Purpose

Define the future Kubernetes integration of Dokpurin. Prioritize Docker Standalone and Swarm. Separate execution platform concerns from the beginning to avoid extensive redesign of the management model or Control Plane when Kubernetes is added.

## 2. Principles

Build a common architecture for Docker, Swarm and Kubernetes. Treat Docker and Kubernetes as distinct Platform Types; share Control Plane and management model; isolate native operations in adapters; avoid forced commonality; share OCI images as artifacts; separate descriptors; preserve Namespace, RBAC, Storage and other native features; introduce Kubernetes incrementally.

## 3. Docker and Kubernetes

Docker refers to technology for building/running/managing containers, including Docker Engine and Swarm. Kubernetes orchestrates containerized workloads across a cluster. It can use containerd or CRI-O without Docker Engine. OCI-compliant images built with Docker can be used by Kubernetes. Separate shared container image artifacts, native runtime management, native deployment definitions and common application management.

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
          +------------+------------+
          |            |            |
     Docker Adapter  Swarm Adapter  Kubernetes Adapter
          |            |            |
       Go Agent     Go Agent      Kubernetes API
          |            |            |
     Docker Engine  Swarm Cluster  K8s Cluster
```

Select adapters based on Platform Environment. Preserve Organization, Project and Application structures. Future Controller Layer is described in the three-layer architecture.

## 5. Platform Environment

Register one cluster as one environment.

```yaml
name: production-k8s
platform_type: kubernetes
connection_type: kubernetes_api
platform_metadata:
  kubernetes:
    context: production
    default_namespace: default
```

Use `kubernetes` independently of Docker Runtime Mode. Store connection information, version, health, capabilities, credential reference and last synchronization.

## 6. Management Hierarchy

```text
Organization
├── Projects
│   ├── Application Environments
│   ├── Applications
│   └── Shared Services
└── Platform Environments
    ├── Docker Standalone
    ├── Docker Swarm
    └── Kubernetes
```

Project and Platform Environment remain independent. Deployment Target specifies placement. A single project can deploy to multiple Kubernetes clusters or to both Docker and Kubernetes.

## 7. Namespace

Namespace is a Kubernetes resource scope, not Application Environment. A logical Production environment may use several namespaces and one namespace may contain many applications. Do not force one-to-one mapping. Use Platform Scope in Deployment Target.

```yaml
platform_scope:
  kind: kubernetes_namespace
  name: production-web
```

Define separately whether Dokpurin creates/deletes namespaces or references existing ones.

## 8. Kubernetes Adapter

Responsibilities: cluster connectivity/information, Namespace, Node, Workload, Pod, Event, log, deployment operations, Service, Storage, Secret, rollback and capability discovery. Handle API version and resource type differences within Adapter.

## 9. Workload Management

Candidates: Deployment, StatefulSet, DaemonSet, Job, CronJob and Pod. Do not unify all operation models. Deployment and StatefulSet have distinct update and storage behavior requiring native operations. Treat Pods as execution units created by higher-level workloads where applicable.

## 10. Deployment Descriptor

Separate from Compose/Swarm Stack. Candidates: Kubernetes Manifest, Helm Chart, Kustomize. Initial Kubernetes integration may apply manifests first; add Helm progressively. Do not assume automatic Compose-to-Manifest conversion. Validate differences in Network, Volume, Secret, Routing and Health Check.

## 11. OCI Registry

Docker and Kubernetes may use a common OCI Registry. Build Worker/BuildKit are preferred build candidates. Scope registry pull credentials appropriately, e.g. to namespace. Pin image digest when needed rather than depending only on tags.

## 12. Network and Routing

| Concept | Docker | Kubernetes |
| --- | --- | --- |
| Container communication | Docker Network | Pod Network |
| Service connection | Container / Service | Kubernetes Service |
| External access | Traefik etc. | Ingress / Gateway |
| Network controls | Docker Network | NetworkPolicy etc. |

CNI plugins provide Kubernetes networking. Manage shared routing intent in the platform; delegate actual configuration to Kubernetes Adapter or external ingress controller.

## 13. Storage

PersistentVolumeClaim is not identical to Docker Volume. Use common Persistent Storage intent and native Storage Class/volume management in adapters. Consider Storage Class, access mode, size, expansion, snapshot, backup/restore, availability zone placement constraints. Stateful services such as databases require separate operations and backup policies.

## 14. Capability

Derive from cluster version, permissions and settings. Examples:

```text
workload.read
workload.logs.read
deployment.create
deployment.update
deployment.rollback
scaling.replicas
persistent_storage
routing.ingress
secret.manage
node.read
events.read
metrics.read
```

Disable/hide unavailable UI actions and also check permission and availability server-side.

## 15. Authentication and Authorization

Use kubeconfig or ServiceAccount. Prefer TLS, least-privilege RBAC, scoped ServiceAccounts, encrypted credentials at rest, rotation, namespace-level authorization and operation logging. Avoid unnecessary cluster-admin rights. Initially grant only required permissions, not full cluster control.

## 16. Monitoring and Synchronization

Candidate observations: cluster health, node status, Pod status, deployment status, replica count, events, container logs, resource usage. Metrics may require external Metrics Server/Prometheus; represent such dependencies through Capability. Compare Desired/Observed State to detect drift or anomalies.

## 17. Cluster Provisioning

Initially exclude Kubernetes cluster creation/deletion. Register existing clusters, connect, monitor and deploy first. Consider provisioning separately once a need is established.

## 18. Local Adoption Plan

| Phase | Scope |
| --- | --- |
| 1 | Register Kubernetes cluster |
| 2 | Read cluster/node/namespace |
| 3 | Read workload/Pod/event/log |
| 4 | Deploy manifests |
| 5 | Helm / Kustomize |
| 6 | Scaling / rollback |
| 7 | Storage / routing |
| 8 | Metrics / backup / operations |

Make each phase independently implementable and verifiable.

## 19. Preparation During Docker Development

1. Common Platform Environment.
2. Separate Platform Type and Connection Type.
3. Clear Runtime Adapter boundary.
4. Capability model.
5. Platform-specific Deployment Descriptors.
6. Separate OCI image from native placement definition.
7. Separate Desired and Observed State.
8. Common Job and Deployment history.
9. Independent Shared Service management.
10. Native Resource references.

This preparation avoids blocking future integrations; it does not require implementing Kubernetes early.

## 20. Open Questions

Minimum Kubernetes version; kubeconfig/ServiceAccount management; namespace creation/deletion permissions; Helm priority; Ingress/Gateway API; Storage Class scope; external metrics dependencies; cluster provisioning need; Kubernetes Agent need; multi-tenancy boundaries and RBAC.

## 21. Related Documents

[Docker Standalone / Swarm](docker-standalone-swarm-platform-spec.md), [Management model](platform-management-model.md), [Adapter architecture](platform-adapter-architecture.md), this future integration specification.

## 22. Glossary

| Term | Meaning |
| --- | --- |
| Kubernetes Cluster | Kubernetes execution infrastructure |
| Namespace | Resource management scope |
| Workload | Application execution unit |
| Pod | Smallest deployable Kubernetes execution unit |
| Deployment | Declarative workload management resource |
| StatefulSet | Stateful workload management resource |
| Service | Network access to Pods |
| Ingress | External HTTP/HTTPS access rules |
| PersistentVolumeClaim | Persistent storage request |
| RBAC | Role-based access control |
| Helm | Kubernetes application package manager |
| CNI | Container network interface |
