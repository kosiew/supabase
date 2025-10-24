# Repository guidelines for AI contributors

This project is a monorepo managed with **pnpm** and **Turborepo**. Most packages are TypeScript projects using the repo-wide Prettier and ESLint configuration.

## Coding style
- Format all JavaScript/TypeScript/MDX using Prettier. The configuration enforces 2 spaces, no semicolons and single quotes.
- Use Node.js `20` and pnpm `9` when running commands locally.
- Keep line endings as LF.

## Programmatic checks
Run the following commands from the repository root before creating a PR:

```bash
pnpm i                # install dependencies
pnpm run test:prettier
pnpm exec turbo run lint
pnpm exec turbo run typecheck
pnpm run build
```

If documentation under `apps/docs` was modified, also run:

```bash
pnpm --filter=docs run lint:mdx
pnpm run test:docs
```

## Documentation style
Documentation lives mainly under `apps/docs`. Follow the writing guidelines in [`apps/docs/CONTRIBUTING.md`](apps/docs/CONTRIBUTING.md):

- Write in clear, concise American English.
- Use sentence‑case headings and the Oxford comma.
- Prefer lowercase SQL keywords in code blocks.
- Avoid excessive nested lists and blockquotes.


