# Gwitter

A microblogging widget that renders GitHub Issues as social-media-style posts using React 18 + TypeScript.

## Cursor Cloud specific instructions

### Services

| Service | Command | Notes |
|---------|---------|-------|
| Dev server | `pnpm dev` | Starts Rsbuild on port 3000 with HMR |

### Environment variables

The app requires a `.env` file in the project root (gitignored). Key variables:
- `GWITTER_TOKEN_1` / `GWITTER_TOKEN_2` — A GitHub PAT split in half (needed for API reads)
- `GWITTER_OWNER` / `GWITTER_REPO` — Target GitHub repo (e.g. `SimonAKing` / `Gwitter`)
- `GWITTER_CLIENT_ID` / `GWITTER_CLIENT_SECRET` — GitHub OAuth app credentials (optional, for login)

Without tokens the app starts but shows a 401 error. You can use the `gh auth token` output as a PAT by splitting it in half for `GWITTER_TOKEN_1` and `GWITTER_TOKEN_2`.

### Key commands

See `package.json` scripts. Summary:
- **Lint**: `pnpm lint` — ESLint 9 flat config. Pre-existing errors on `process` usage in `rsbuild.config.mjs`/`rollup.config.js` (missing node globals in ESLint config).
- **Build app**: `pnpm build` — Rsbuild production build
- **Build library**: `pnpm build:lib` — Rollup UMD+ESM output to `dist/`
- **Format**: `pnpm format` — Prettier

### Gotchas

- No automated test suite exists in this repo.
- The `core-js` build script is ignored by pnpm 10 by default; this is harmless.
- The library build (`pnpm build:lib`) takes ~40s due to Rollup bundling framer-motion.
