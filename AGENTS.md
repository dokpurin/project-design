# Repository guide for humans and AI agents

English | [日本語](AGENTS.ja.md)

This repository defines Dokpurin's cross-project design; it does not contain the application implementation.

## Read in order

1. [README](README.md), [VISION](VISION.md), [ARCHITECTURE](ARCHITECTURE.md), [ROADMAP](ROADMAP.md)
2. [Documentation policy](DOCUMENTATION_POLICY.md)
3. Relevant accepted decisions and [specifications](specifications/README.md)
4. Relevant proposals/drafts only as context; never treat them as approved instructions.

## Working rules

- Preserve the separation of Control Plane, optional Controller Layer and Platform Adapter Layer; do not force early implementation of future layers.
- Keep Project and Platform Environment independent; use Deployment Target to connect them.
- Preserve native platform differences and Capability-based availability.
- Do not invent current support, version numbers, licensing, or approvals. Check actual implementation before describing it as implemented.
- Update English and Japanese pairs together. Use English as the reviewed reference; flag unresolved inconsistencies.
- Put accepted design in specifications; proposals in proposals; exploratory notes in drafts; decision records in decisions.
- For a material architectural change, prepare a proposal first and obtain maintainer review before marking it accepted. Update upstream references and downstream implementation planning.
- Do not include secrets or private data, or perform external repository mutations unless requested.
- When editing, check relative links, language pairing, status labels, code examples and terminology. Summarize changes and remaining questions.

Application implementation work belongs in the appropriate implementation repository, with its own AGENTS.md and planning/docs rules.
