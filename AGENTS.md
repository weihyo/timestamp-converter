# timestamp-converter

Unix timestamp converter browser extension for Microsoft Edge, built with React 19, TypeScript 6, Vite 8, CRXJS, ESLint 10, and Prettier 3.

## Entry Points

- Package manifest and scripts: [package.json](package.json) (Node.js version pinned in [.nvmrc](.nvmrc)).
- Development commands: [DEVELOPMENT.md](DEVELOPMENT.md).
- Extension structure and modules: [ARCHITECTURE.md](ARCHITECTURE.md).
- Product and UI design constraints: [PRODUCT.md](PRODUCT.md).
- Repository file and workflow checks: [hk.pkl](hk.pkl).

## Local Checks

Install dependencies with `npm ci` (or `npm install`) before running Node checks. Before committing or opening a PR, run:

- `npm run format:check`
- `npm run lint`
- `npm run type-check`
- `npm run build`
- `hk check --all`

`hk check --all` requires `hk` (see minimum version in [hk.pkl](hk.pkl)), `uv`, and `python3`; workflow changes also require `arbitre` and `shellcheck`. Keep checks and fixes separate, and review diffs after running `npm run lint:fix`, `npm run format`, or `hk fix`.

## Contributions

For any change intended for commit, read [contribute](.agents/skills/contribute/SKILL.md) before starting. Keep the [pinned copy](.agents/contribute.lock.json) unchanged between upgrades.

- Write PRs in English. No changelog is maintained.
- Run the [local checks](#local-checks) before opening or updating a PR.
- Before rebase merge to `main`, require the `CI` gate in [ci.yml](.github/workflows/ci.yml) to pass on the latest PR head.
