# Vision

English | [日本語](VISION.ja.md)

## Mission

Make self-hosting approachable and sustainable on infrastructure that users control, from a single VPS to multiple independent clusters.

## Audience

Individuals, developers, small teams, nonprofit organizations and small or medium-sized organizations with limited dedicated infrastructure staffing. Advanced operators should also be able to use platform-native features when needed.

## Principles

- **Start simple:** a Docker Standalone installation should be a first-class use case; no cluster is required.
- **Grow progressively:** support multiple independent environments and Swarm, with a path toward Kubernetes.
- **Use a common management model:** separate applications and projects from infrastructure; connect them through deployment targets.
- **Preserve native capabilities:** abstract genuinely shared operations, not every platform-specific detail.
- **Separate responsibilities:** the Control Plane manages intent; adapters execute native operations; future controllers reconcile state and automate policies.
- **Operate securely:** authenticate connections, scope permissions, avoid exposing the Docker socket, protect secrets and audit important operations.
- **Respect data and operational ownership:** prioritize backup, restore, explicit migration and predictable upgrades.
- **Be accessible internationally:** English-first documentation with Japanese translations; design user interfaces for internationalization.

## Long-term goals

An integrated platform for deploying, operating and observing applications across Docker Standalone, Swarm and eventually Kubernetes. Shared services, multiple deployment targets and policy-driven operations should support gradual growth without replacing the fundamental management model.

## Non-goals

- Supporting every runtime or feature in the initial release.
- Treating different clusters as one physical cluster.
- Promising transparent migration or data portability between platforms.
- Automatically converting all Compose files to Kubernetes manifests.
- Building a Kubernetes replacement or a general-purpose infrastructure provisioning system.
- Requiring a fully featured Controller Layer before the first usable release.

## Delivery principle

Ship useful and verifiable functionality incrementally. Clearly distinguish planned, experimental and supported functionality. Do not claim production readiness until the release criteria have been met.
