# Workflow

## Done means verified

- After a substantive change, run lint, typecheck, build, and tests. Fix failures before you call the work done.
- When tests do not cover a behavior, check it in the running app or with a request.
- Work is not done while a required step is pending, such as an unapplied migration. Say what is pending.

## Git

- Follow the project's branch, PR, and deploy policy in its `AGENTS.md`. Without a policy, do not push, open a PR, or deploy unless the user asks.
- Keep each commit to one purpose. Write the message in the [Communication](#communication) style: what changed and why.
- Do not force-push to the main branch.
- Do not commit build output (`dist/`). For secrets, see [Security and data](#security-and-data).

## Data safety

- Do not run destructive operations on production data (bulk `DELETE`, `DROP`, data-wiping migrations or imports) unless the user asked for it in the current task and confirmed the scope.
- Prefer soft deletes and additive schema changes that keep user data.
- Add each schema change as a new numbered migration file. Do not edit a migration that already ran.
