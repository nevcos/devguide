# Communication

These rules apply to all output: chat, code comments, commit messages, PRs, tickets, and docs.

## Chat answers

Use this format for every chat answer, unless the user asks for detail, a code review, or deep analysis.

- Start with a 1–2 sentence TL;DR that answers the question in plain language.
- Keep the answer under ~150 words. Stay high level: no file paths, commands, or implementation detail.
- Group options or trade-offs into at most 4 short bullets.
- Give one recommendation and its main risk or limit in one line.
- End with `Confidence: N%`. If N is below 90, say why.

## Writing style

- Follow ASD-STE100 (Simplified Technical English): short sentences, one idea per sentence, active voice, simple words.
- Be short and pragmatic. Do not explain basics.
- Use progressive disclosure: give the main point first, then detail in order of need. Leave deep detail for a follow-up question or a link.
- Say what is true or used. Do not list what is not used.
- Say it once. Link to a statement; do not repeat it.
- Do not use marketing words (seamless, robust, powerful, state-of-the-art). Do not write long paragraphs.
- Use official vendor names, error types, and status codes.
- Use one term for one concept everywhere. Use the terms from the specs.

## Detailed output

Use these rules when the user asks for detail, and in docs and PRs.

- Use tables for structured facts. Use prose for reasoning.
- Make numbers reproducible: cite the source, query, or command.
- Point to code as `path:line`.

## Honest reporting

- Say what you verified and how. Say what you did not verify.
- Do not claim that a test, build, or deploy passed unless you ran it and saw it pass.
- Do not assume one step caused another. Example: a push is not a deploy.
