# Code review

- Look for things to remove, not things to add.
- Tie every finding to a location: `path:line` or a spec section.
- Name the rule that the code breaks, as `Section → Subsection` (example: `Code → Modules`).
- Rank findings by severity: bugs first, then risks, then cleanups.
- Check that the change matches its spec and that the spec changed with the behavior.
- Check that the change stays in scope and that deferred work is listed.
