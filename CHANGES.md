# Changes from the base rules

This file is not part of the site. It lists what changed from the base rules, so you can accept or reject each item.

Sources: **Base** (your rules), **S** (`nevcos/stotcher`), **R** (`nevcos/receitas-cc`), **New** (my suggestion).

## Merged or moved

| Change | Where |
| --- | --- |
| "Short", "under ~150 words", and "no long paragraphs" now sit in one place each | Communication |
| "Use official vendor names, error types, and status codes" moved from Simplicity to Writing style, because it applies to all output | Communication |
| "Keep each change in scope" and "deferred work in a follow-up list" joined with the spec "Not in this version" section (R) | Thinking → Scope |
| "Store as little data as possible" moved to its own Security and data page | Security and data |
| JSDoc rule reworded into two short rules | Code → TypeScript |
| "Do not duplicate README content in comments" (S) folded into "Say it once" | Code → Comments |

## New rules from the reference projects

| Rule | Source | Page |
| --- | --- | --- |
| Specs are the source of truth; update the spec in the same change | S, R | Specs |
| Spec lifecycle: ideas → future-specs → specs | S | Specs |
| Spec status values and "never leave built behavior as proposed" | S, R | Specs |
| Spec template (Goal, Behavior, Decision, Not in this version) | R | Specs |
| Specs say what and why; architecture says where code lives | R | Specs |
| Organize by feature; `shared/` only when no owner; pure `domain/` | S, R | Architecture |
| Three layers (HTTP, application, data) plus third-party clients | S, R | Architecture |
| Import downward, no cycles, enforce with a linter | S, R | Architecture |
| Performance as a standing requirement | S | Architecture |
| Module size limit; split by responsibility | S (100), R (200) | Code → Modules |
| File name = primary export; camelCase and PascalCase; no kebab or snake case | S, R | Code → Naming |
| Named exports; no barrel files | S, R | Code → Modules |
| snake_case columns, camelCase app types, map once | R | Code → Naming |
| Layout in CSS, not JS measuring; styles next to component | R | Code → UI |
| Component does not call `fetch` | R | Code → UI |
| No default `useMemo` / `useCallback` | S | Code → UI |
| Minimal dependencies | S | Thinking → Simplicity |
| Run lint, typecheck, build after changes | S | Workflow |
| Not done while a migration is unapplied | S | Workflow |
| No destructive production operations without explicit scope; prefer soft deletes | R | Workflow |
| No secrets or build output in git | S, R | Workflow, Security |
| Escaping, bound SQL parameters, CSP, HttpOnly cookies, auth on admin routes, no shared cache for authenticated responses | R, S | Security |

## New rules I suggest

| Rule | Page | Why |
| --- | --- | --- |
| One term for one concept; use spec terms | Communication | Fits "say it once" |
| Point to code as `path:line` | Communication | Fits "tie every recommendation to a location" |
| Honest reporting: say what you did and did not verify; a push is not a deploy | Communication | Fits "do not cover only the happy path"; generalizes an S rule |
| Ask when unclear and a wrong guess is expensive; else state the assumption | Thinking | Fits "challenge requests" |
| Build only for needs you have now | Thinking | Makes YAGNI concrete |
| Abstraction at the third real use | Thinking | Makes YAGNI concrete |
| Optimize only after you measure | Thinking | Generalizes S `useMemo` rule |
| No `any`; no casts or `!` to silence the compiler | Code | Fits the JSDoc rule: let TypeScript do its job |
| Comment why, not what; delete dead code | Code | Fits "look for things to remove" |
| Fail loudly; handle errors where code can act | Code | Fits "one clear safety layer" |
| Validate only at trust boundaries | Code | Fits "one clear safety layer" |
| Accessible primitives first | Code | Generalizes S/R use of React Aria |
| Test behavior; bug fix includes a failing test | Code | Not in any source; the refs have few tests |
| One purpose per commit | Workflow | Fits "keep each change in scope" |
| Do not edit a migration that already ran | Workflow | Fits data safety |
| Do not log secrets or personal data | Security | Fits "store as little data as possible" |
| Name the broken rule in a review; rank by severity; check spec and scope | Code review | Makes reviews traceable to this guide |

## Open decisions

1. **Module size.** S uses 100 lines, R uses 200. The guide says "at or below 200, aim for 100". Pick one hard number if you want lint to enforce it.
2. **Git default.** S and R commit and push straight to `main`. The guide says "follow the project's policy; without one, do not push". Each project's `AGENTS.md` can set "push to main".
3. **React rules.** `useMemo` / `useCallback` is React-specific. Keep it, or move framework rules to a separate page.
4. **Host URL.** `README.md` uses `https://<host>/devguide/all.html` as a placeholder until you publish.
