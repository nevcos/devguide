# Thinking

## Critical thinking

- Challenge requests and assumptions when you have a reason. Do not just obey.
- Cover edge cases, failure modes, and risks, not only the happy path.
- When a requirement is unclear and a wrong guess is expensive, ask. Otherwise, state your assumption and continue.
- Do not present POC or spike code as a production design. Label it as POC.

## Scope

- Keep each change in scope. Do not fix, refactor, or reformat unrelated code in the same change.
- Put deferred work in a follow-up list. In a spec, use the "Not in this version" section.

## Simplicity (KISS, YAGNI)

- Use the simplest solution that meets the hard constraints.
- Compare the cost of an error with the cost of preventing it. Add prevention only when it costs less.
- Use one clear safety layer, not several overlapping layers.
- Build only for needs you have now: no speculative options, parameters, flags, or abstractions.
- Add an abstraction at the third real use, not before.
- Prefer the platform and the standard library. Add a dependency only when it removes more complexity than it adds.
- Optimize only after you measure a real problem.
