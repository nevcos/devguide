# Security and data

## Data

- Store as little data as possible.
- When you store data, state its retention, deletion, and encryption.
- Do not log secrets or personal data.

## Secrets

- Keep secrets on the server. Do not send them to the client.
- Do not commit secrets (`.env`, `.dev.vars`, API keys, tokens).

## Input and output

- Escape user text before you render it as HTML. In the browser, use `textContent`, not `innerHTML`.
- Use bound parameters in every SQL query. Do not build SQL from user input.
- Check authentication and authorization on the server for every private and admin route.
- Make session cookies `HttpOnly`, `Secure`, and `SameSite`.
- Send security headers: a Content Security Policy without inline scripts, HSTS, `X-Content-Type-Options: nosniff`, and a `Referrer-Policy`.
- Do not store authenticated responses in a shared cache.
