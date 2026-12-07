# Specs

Specs are the source of truth for product behavior. Specs say what the product does and why. Architecture docs say where the code lives. Keep the two apart.

## Workflow

- Read the matching spec before you change a feature.
- When behavior changes, update the spec in the same change. Keep acceptance criteria, API tables, and status in sync with the code.
- Write a new spec for a new behavior. List it in `docs/specs/README.md`.
- Keep the project `AGENTS.md` accurate when structure, routes, or commands change.

## Lifecycle

`docs/ideas.md` (raw idea) → `docs/future-specs/` (explored) → `docs/specs/` (decided or built).

## Status

| Status | Meaning |
| --- | --- |
| `proposed` | Decided, not built |
| `partial` | Core flow works. The spec lists the gaps. |
| `implemented` | Built, and matches the spec |
| `removed` | Removed on purpose. The spec keeps the reason. |
| `superseded` | Replaced. The spec links to the replacement. |

Do not leave built behavior marked `proposed`.

## Template

```markdown
# <Feature>

Status: proposed | partial | implemented | removed | superseded

## Goal

Why this feature exists, in 1–3 sentences.

## Behavior

What the user sees and what the system does. Acceptance criteria.

## Decision

The chosen approach. Rejected alternatives and why.

## Not in this version

Deferred work.
```
