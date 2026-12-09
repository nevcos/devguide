---
title: Dev Guide
---

# Dev Guide
{: .no_toc}

Working rules for AI agents and humans on software projects.

* TOC
{:toc}

# How to use

Add this line to a project's `AGENTS.md` (or `CLAUDE.md`, or a Cursor rule):

```text
Follow the rules at https://nevcos.github.io/devguide/. Rules in this file override them.
```

## Precedence

1. The user's instruction in the current task.
2. The project's `AGENTS.md` and specs.
3. This guide.

When two rules conflict, follow the higher one and flag the conflict.

{% include communication.md %}

{% include thinking.md %}

{% include code.md %}

{% include architecture.md %}

{% include specs.md %}

{% include workflow.md %}

{% include security.md %}

{% include review.md %}
