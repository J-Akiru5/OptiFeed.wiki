> **Generated mirror — do not edit this page.**
> Source: [`package.json`](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/package.json) at `53716c9` (2026-11-02).
> Commands are read from the repository's package.json; run them before a pull request.
> Open a pull request against `develop` to change the canonical file.

# Quality gates

CI runs these on every pull request into `develop`. Run the cheap ones locally
first; the full list is in [`package.json`](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/package.json).

| Command | What it proves |
| --- | --- |
| `pnpm self-check` | Migration, schema and repository invariants |
| `pnpm lint` | Biome formatting and lint |
| `pnpm typecheck` | TypeScript across the workspace |
| `pnpm api:check` | Every API route declares its guard and its endpoint entry |
| `pnpm --filter web test:coverage` | Unit and integration tests with the coverage gate |
| `pnpm --filter web test:e2e` | Playwright against a local Supabase stack |
| `pnpm --filter web i18n:tl-coverage` | Tagalog catalogue coverage |

## Testing guides

- [End-to-end tests](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/docs/e2e.md)
- [Internationalisation](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/docs/i18n.md)
- [Quality pass, 2026-10-22](https://github.com/J-Akiru5/OptiFeed/blob/53716c9/docs/quality-pass-2026-10-22.md)
