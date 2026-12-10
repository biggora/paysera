# Contributing to @biggora/paysera

Thanks for contributing to the Paysera Checkout V3 SDK. Changes should preserve the public client API, OAuth behavior, and NestJS adapter.

## Bug reports

Include the package version, Node.js version, operating system, a minimal reproduction, expected and actual behavior, and a redacted request or response shape when relevant. Never include client secrets, access tokens, or customer data.

## Pull requests

- Explain the user-facing change and affected API surface.
- Add or update tests in `test/` for new behavior.
- Update the README and changelog for public API changes.
- Keep webhook parsing behavior explicit; do not claim signature verification unless the upstream contract is documented.
- Run `npm test`, `npm run typecheck`, and `npm run build` before opening the pull request.

## Code style

- Use TypeScript with two-space indentation and the existing formatting conventions.
- Keep resource methods, exported types, and NestJS providers aligned.
- Do not commit credentials, generated build output, or unrelated formatting changes.
