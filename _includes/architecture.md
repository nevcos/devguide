# Architecture

## Feature folders

- Organize code by feature, not by file type. A feature owns its routes, rules, data access, and UI.
- Put code in the feature that owns the behavior. Use `shared/` only when no single feature owns it.
- Put pure rules (types, calculations, validation) in `domain/`. Domain code has no I/O and no framework imports. Move a rule to `domain/` when two or more features use it.
- Keep the entry file thin. It only mounts the features.

## Layers

A function lives in exactly one layer.

| Layer | Does | Does not |
| --- | --- | --- |
| HTTP (route handler) | Reads the request, calls the application, returns the response. One handler per file. | Business rules, SQL |
| Application (service) | Business rules, orchestration, cache | SQL, HTTP details |
| Data (store, database client) | SQL with bound parameters | Status codes, cache, business rules |
| Client (third-party API) | HTTP calls to one external service | Database access |

## Imports

- Import only downward: app, then features, then `shared/`, then `domain/`. `shared/` and `domain/` never import a feature.
- A feature may import another feature. The import graph must have no cycles.
- When two features need the same rule, move it to `domain/`. When they need the same table, put the SQL in one shared data module.
- Enforce these rules with a linter (`import/no-cycle`, boundary rules), not by review alone.

## Performance

Performance is a standing requirement, not polish.

- Keep the interactive request path cheap. Read stored data. Do not call a third-party API for each row.
- Refresh expensive data off the request path: on a schedule, in a queue, or on write.
- Cap list sizes and payloads. Do not select large fields for list views.
- Batch database reads. Do not run one query per row (N+1).
- Do not poll to keep data fresh unless the spec requires it.
- Respect external API quotas. Cache responses and count calls.
- Measure before you add work to the request path.
