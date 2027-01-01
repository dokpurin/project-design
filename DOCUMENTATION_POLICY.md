# Documentation policy

English | [日本語](DOCUMENTATION_POLICY.ja.md)

## Language

English is the primary language. Maintain a Japanese counterpart for every project document: `name.md` and `name.ja.md` in the same directory. Include reciprocal language links near the top. Use English for identifiers and preferably code comments, issue titles and commit messages; English and Japanese discussion are both welcome. Preserve official legal text unchanged and label any translation as informational.

When changing a document, update its counterpart in the same change. If a discrepancy is found, do not silently invent a decision: resolve it against the accepted English document and record substantive changes. English text is the reference once reviewed and adopted. User-facing interfaces should be designed for i18n, with English as the default.

## Document hierarchy

| Location | Role |
| --- | --- |
| VISION.md | Project purpose and non-goals |
| ARCHITECTURE.md | Shared architecture and boundaries |
| ROADMAP.md | Cross-project delivery order |
| specifications/ | Reviewed design baseline; examples and unresolved items retain their stated status |
| decisions/ | Explicit architecture decisions (ADR) |
| proposals/ | Structured proposals under review |
| drafts/ | Exploratory notes; not implementation instructions |

Accepted decisions supersede older conflicting design text only within their explicit scope. Update affected specifications when a decision is adopted. The Platform Adapter specification is the reference for conceptual adapter interfaces; snippets in other documents illustrate responsibilities, not alternate API contracts. Implementation documents and tests describe current behavior; they cannot silently override the intended design. If they disagree, investigate and record the resolution.

## Change workflow

1. Identify the affected decisions, specifications, implementation repositories and language pair.
2. For a material change, write a proposal explaining motivation, alternatives, risks, migration and testing.
3. Review and record the accepted or rejected decision; do not claim approval on behalf of maintainers.
4. Update both language versions and relevant cross-references.
5. Verify Markdown links, terminology, examples and scope/status; update implementation planning separately.

## Status terminology

Use proposed, accepted, superseded, or rejected for decisions/proposals; planned, experimental, supported or deprecated for functionality; do not imply that an accepted design is an implemented feature.

Keep private endpoints, credentials and personal data out of the repository. Use clearly illustrative values in examples. License and governance are pending maintainer decisions.
