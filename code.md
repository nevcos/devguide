# Code

## Modules

- One module has one context. All exports of a module belong together.
- Keep a module at or below 200 lines. Aim for 100. CSS, SQL migrations, generated files, and lockfiles do not count.
- Split a large module by responsibility (view and hook, parse and fetch, read and write), not at an arbitrary line.
- Give each UI component its own module.
- Use named exports. Use a default export only when a framework requires it.
- Do not add barrel files (modules that only re-export). Import from the module that defines the symbol.

## Naming

- The file name is the primary export: `getUser` is in `getUser.ts`, `UserCard` is in `UserCard.tsx`, `type Order` is in `Order.ts`.
- Use camelCase for values (functions, constants, hooks). Use PascalCase for types, interfaces, classes, enums, and components.
- Do not use kebab-case or snake_case for TS/JS file names or identifiers. Exceptions: framework entry files, folder names, SQL migrations, database columns, environment variables, and HTTP paths.
- Keep database columns in snake_case and app types in camelCase. Map them once, at the data layer. Do not rename columns to match JS.

## TypeScript

- Use strict mode, with `noUnusedLocals` and `noUnusedParameters`.
- Do not use `any`. Use `unknown` and narrow it.
- Do not use `as` casts or `!` assertions to silence the compiler. Fix the type.
- Do not put types in JSDoc. TypeScript holds the types. Add `@param` only when a parameter needs a description that its name and type do not give.

## Comments

- Comment why, not what. Delete comments that repeat the code.
- Delete dead code. Do not comment it out; git keeps the history.
- Do not copy docs (README, specs) into comments. Link to them.

## Errors

- Fail loudly. Do not swallow errors. Do not add catch-all handlers that hide failures.
- Handle an error where the code can act on it: the route, the job, or the UI.
- Validate input at trust boundaries: HTTP requests, user input, and third-party data. Trust internal types after that.

## UI

- Layout, size, spacing, color, and type are CSS. Do not measure the page in JavaScript to restyle it.
- Keep styles next to their component. A global stylesheet holds only tokens, reset, and site-wide utilities.
- A component handles what the user sees and does. A named function handles the request. The component does not call `fetch` or read status codes, headers, or JSON.
- Use semantic HTML or an accessible component library before you build a custom widget.
- Do not add `useMemo` or `useCallback` by default. Add them after you measure a problem.

## Tests

- Test behavior through public interfaces, not implementation details.
- A bug fix includes a test that fails without the fix.
