# Roadmap

English | [日本語](ROADMAP.ja.md)

This is an initial delivery plan, not a schedule or a release-status report. No dates or version numbers are committed. Advancement depends on verified readiness.

| Stage | Planned scope | Exit criteria |
| --- | --- | --- |
| 0 — Design baseline | Agree on logical model, layer boundaries, licensing, repository setup and security model; define the initial implementation scope | Decisions recorded; initial implementation requirements identified |
| 1 — Docker foundation | Control Plane, authenticated Go Agent, Standalone Adapter, platform registration, capability discovery, jobs, basic resources, secrets, logs and audit | A single Docker host can be registered and operated securely; contract and integration tests pass |
| 2 — Application delivery | Project/Application/Environment/Deployment Target, Compose deployment, image build/pull, domain routing, HTTPS, update and operational status | Representative web app deployed end to end; errors, retries and failure recovery tested |
| 3 — Swarm and multiple environments | Independent Swarm clusters, service/task/node/stack operations, native rolling updates, multiple environments, explicit migration | Standalone and Swarm work independently; migration and failure boundaries verified |
| 4 — Operational maturity | Shared Services, backup and restore, monitoring, upgrade and rollback procedures, scoped roles and alerts | Restore and upgrade rehearsals; security and operational tests; documentation |
| 5 — Automated operations | Introduce Deployment/Health/Reconciliation Controllers and metrics-based Scaling Controller progressively | Safe reconciliation, idempotency, conflict handling, limits and ownership tested |
| 6 — Kubernetes integration | Register existing cluster, read resources, deploy manifests, then Helm/Kustomize, routing/storage and native scaling integration | Capability and RBAC verified against supported Kubernetes versions |

Stages describe cross-project priorities, not rigid implementation dependencies. Selected operations, shared services, backup and controller features may be introduced earlier where needed for a safe usable release. The Controller Layer is not mandatory for Stage 1–2. Establish job and adapter contracts early without prebuilding the future controller system.

## Release readiness

Before calling a release production-ready, define a supported platform/version matrix; test installation and safe upgrade/rollback, authentication and authorization, secrets, backup/restore, failure handling and deployment operations; provide documentation in English and Japanese; establish a coordinated vulnerability reporting channel. Do not claim that Swarm or Kubernetes is supported until its tests and documentation are ready.

## Explicitly unresolved

Licensing and governance, exact version policy, minimum runtime versions, Agent upgrades, credential rotation implementation, registry ownership, backup method and consistency guarantees, proxy scope, controller ownership rules, and Kubernetes provisioning. Record decisions in the decision log rather than silently treating candidates as commitments.

## Technical sequencing

The detailed specifications describe local implementation dependencies; the stages above are the shared roadmap. Implementation status should be tracked through repository issues and verified against code.
