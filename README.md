# Dev Guide

Working rules for AI agents and humans on software projects.

## How to use

Add this line to a project's `AGENTS.md` (or `CLAUDE.md`, or a Cursor rule):

```text
Follow the rules at https://nevcos.github.io/devguide/all.html. Rules in this file override them.
```

`all.html` holds every rule on one page. The pages below hold the same rules by topic.

## Precedence

1. The user's instruction in the current task.
2. The project's `AGENTS.md` and specs.
3. This guide.

When two rules conflict, follow the higher one and flag the conflict.

## Pages

| Page | Covers |
| --- | --- |
| [Communication](communication.md) | Chat answers, writing style, honest reporting |
| [Thinking](thinking.md) | Critical thinking, scope, simplicity |
| [Code](code.md) | Modules, naming, TypeScript, comments, errors, UI, tests |
| [Architecture](architecture.md) | Feature folders, layers, imports, performance |
| [Specs](specs.md) | Spec-driven workflow, status, template |
| [Workflow](workflow.md) | Verification, git, data safety |
| [Security and data](security.md) | Data storage, secrets, input and output |
| [Code review](review.md) | How to review a change |
| [All rules](all.md) | Every page on one page |
