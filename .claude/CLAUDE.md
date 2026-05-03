# Claude AI Instructions for Supabase JS Libraries Monorepo

You are assisting with development in a unified Nx monorepo that consolidates all Supabase JavaScript SDKs. The project was migrated from 6 separate repositories into one Nx workspace, with **zero breaking changes** for consumers — every library keeps its original npm name and public API.

> **📚 Essential Documentation**: Always cross-reference these guides:
>
> - **[CONTRIBUTING.md](../CONTRIBUTING.md)** — Development guidelines, commit format, PR process
> - **[docs/TESTING.md](../docs/TESTING.md)** — Complete testing guide with Docker requirements
> - **[docs/RELEASE.md](../docs/RELEASE.md)** — Release workflows and versioning strategy
> - **[docs/MIGRATION.md](../docs/MIGRATION.md)** — Migration context from old repositories
> - **[docs/SECURITY.md](../docs/SECURITY.md)** — Security policies and responsible disclosure
> - **[docs/JSR_PUBLISHING.md](../docs/JSR_PUBLISHING.md)** — JSR (Deno registry) publishing

## Repository Architecture

### Monorepo Layout

```text
supabase-js/
├── packages/core/
│   ├── supabase-js/      # @supabase/supabase-js   – Main isomorphic client
│   ├── auth-js/          # @supabase/auth-js       – Authentication client
│   ├── postgrest-js/     # @supabase/postgrest-js  – PostgREST client
│   ├── realtime-js/      # @supabase/realtime-js   – Real-time subscriptions
│   ├── storage-js/       # @supabase/storage-js    – File storage client
│   └── functions-js/     # @supabase/functions-js  – Edge Functions client
├── docs/
│   ├── TESTING.md
│   ├── RELEASE.md
│   ├── MIGRATION.md
│   ├── SECURITY.md
│   └── JSR_PUBLISHING.md
├── scripts/              # Release & codegen automation (see below)
├── .github/workflows/    # CI/CD pipelines
├── .claude/              # Claude AI instructions (this file lives here)
├── nx.json               # Nx workspace + release configuration
├── tsconfig.base.json    # Base TypeScript configuration
├── tsconfig.json         # Root project references
├── commitlint.config.js  # Commit message validation
├── CHANGELOG.md          # Workspace changelog (per-package changelogs live in each package)
├── CONTRIBUTING.md
└── package.json          # Workspaces + dev tooling
```

### Scripts directory

`scripts/` contains release and codegen automation invoked from CI and via `npm run`:

- `release-canary.ts` — automated canary release on push to `master`
- `release-beta.ts` — beta prerelease for feature branches
- `release-stable.ts` — manual stable promotion
- `publish-to-jsr.ts` — publish packages to JSR (Deno registry)
- `publish-gotrue-legacy.ts` — legacy `@supabase/gotrue-js` mirror publish
- `update-version-files.ts` — keeps in-source version constants in sync with `package.json`
- `update-pkg-pr-urls.sh` — updates pkg.pr.new preview URLs on PRs
- `sync-common-types.js` — copies shared types between packages (`npm run codegen`)
- `generate-postgrest-types.js` — regenerates postgrest test types (`npm run codegen:postgrest`)
- `utils.ts` — shared helpers used by the release scripts

### GitHub workflows

The actual workflow files in `.github/workflows/` (referenced often in PR feedback):

- `ci.yml`, `ci-core.yml`, `ci-supabase-js.yml` — main CI pipelines
- `publish.yml` — **consolidated** stable + canary publishing on push to `master`/`develop` (and `workflow_dispatch` for stable)
- `preview-release.yml` — pkg.pr.new previews on PRs labeled `trigger: preview`
- `dogfood.yml` — downstream dogfooding after canary releases
- `integration-tests.yml`, `docs.yml`, `deprecate-version.yml`, `block-merge.yml`, `fix-lockfile.yml`, `label-issues.yml`, `patchback.yml`, `slack-notify.yml`, `stale.yml`, `sync-develop.yml`

> ⚠️ Older docs sometimes mention `main-ci-release.yml` or `release-stable.yml` — these no longer exist; everything is consolidated in `publish.yml`.

## Core Development Principles

### 1. Zero Breaking Changes

Every change must maintain full backward compatibility. The migration itself introduced no breaking changes — all packages kept their original npm names and APIs.

### 2. Hybrid Release Model with Fixed Versioning

- **Canary** — every push to `master` publishes a prerelease (e.g. `2.105.2-canary.0`) tagged `canary`.
- **Beta** — feature branches can publish explicit beta versions (e.g. `2.106.0-beta.0`) via `workflow_dispatch`.
- **Stable** — maintainers manually promote a validated canary to the `latest` dist-tag.
- **Fixed Versioning** — every package in `packages/core/*` always shares the **same** version (currently in the `2.105.x` line).
- **Three dist-tags**: `latest` (stable), `canary` (prerelease), `next` (legacy).

The release configuration lives in `nx.json` under `release.projects: ["packages/core/*"]` with `projectsRelationship: "fixed"` and `version.conventionalCommits: true`.

### 3. Workspace Dependencies

Internal cross-package deps use the `*` protocol; Nx replaces them with the real version at release time.

```jsonc
// packages/core/supabase-js/package.json
{
  "dependencies": {
    "@supabase/auth-js": "*",
    "@supabase/realtime-js": "*",
    "@supabase/functions-js": "*",
    "@supabase/storage-js": "*",
    "@supabase/postgrest-js": "*"
  }
}
```

### 4. Affected-First Development

Use `nx affected` to build/lint only what changed. For tests, prefer the **per-package complete suites** (see Testing below) — they handle Docker setup/cleanup correctly.

### 5. Conventional Commits

Drives automated versioning. **Use the package short name as scope** (not the npm name):

| Right ✅                                    | Wrong ❌                                      |
| ------------------------------------------- | --------------------------------------------- |
| `fix(auth): resolve token refresh race`     | `fix(auth-js): resolve token refresh race`    |
| `feat(realtime): add presence support`      | `feat(realtime-js): add presence support`     |
| `feat(auth)!: remove deprecated method`     | `feat(auth-js)!: remove deprecated method`    |
| `chore(deps): update typescript to 5.8`     |                                               |

Allowed scopes (from `commitlint.config.js`): `auth`, `functions`, `postgrest`, `realtime`, `storage`, `supabase`, `repo`, `deps`, `ci`, `release`, `docs`, `scripts`, `misc`.

Always use the interactive tool — it prevents validation failures:

```bash
npm run commit
```

## Essential Commands

> Tip: prefix `nx` with the workspace package manager (`npm exec nx ...` or `npx nx ...`) so you don't depend on a globally installed CLI.

### Building

```bash
npx nx run-many --target=build --all     # Build all packages
npx nx build auth-js                      # Build a specific package
npx nx affected --target=build           # Build only affected
npx nx build supabase-js --watch         # Watch / dev mode
```

### Testing — package matrix

| Package      | Docker | Infrastructure                  | Recommended command                  | Notes                                                                       |
| ------------ | :----: | ------------------------------- | ------------------------------------ | --------------------------------------------------------------------------- |
| auth-js      |   ✅   | Supabase CLI (GoTrue + Postgres) | `npx nx test:auth auth-js`           | Has alternate `test:docker:*` chain using `infra/docker-compose.yml`       |
| storage-js   |   ✅   | Supabase CLI (Storage + PG + Kong) | `npx nx test:storage storage-js`     |                                                                             |
| postgrest-js |   ✅   | Supabase CLI (PostgREST + Postgres) | `npx nx test:ci:postgrest postgrest-js` | Also has `test:ci:v12` for PostgREST v12 compat tests                  |
| functions-js |   ✅   | Deno relay (testcontainers)     | `npx nx test functions-js`           | `test:ci` includes coverage                                                |
| realtime-js  |   ❌   | Mock WebSockets                 | `npx nx test realtime-js`            | `test:e2e` runs Playwright against the example chat app                    |
| supabase-js  |   ❌\* | Unit tests only                 | `npx nx test supabase-js`            | Full cross-platform suite below                                            |

\* `supabase-js` integration/Deno/edge-function targets need additional setup (see project.json).

The `nx test:auth` / `nx test:storage` / `nx test:ci:postgrest` targets are **orchestrators** that chain `test:clean-pre` → `test:infra` → `test:suite` → `test:clean-post`. For iterative dev, run those steps individually so you can re-run `test:suite` without restarting Docker:

```bash
npx nx test:infra auth-js
npx nx test:suite auth-js          # repeat as needed
npx nx test:clean-post auth-js     # when done
```

### supabase-js extra targets

```bash
npx nx test:all supabase-js                  # types + unit + integration + browser
npx nx test:unit supabase-js
npx nx test:integration supabase-js
npx nx test:integration:browser supabase-js  # requires Deno
npx nx test:supabase:setup supabase-js       # boot a local Supabase stack
npx nx test:supabase:stop supabase-js
npx nx test:deno:integration supabase-js
npx nx test:deno:edge-functions supabase-js
npx nx test:deno:cors-validation supabase-js
npx nx test:deno:cors-http-methods supabase-js
npx nx test:deno:cors-errors supabase-js
npx nx test:deno:all supabase-js
npx nx test:types supabase-js
npx nx test:coverage supabase-js
```

### Code quality

```bash
npx nx run-many --target=lint --all
npx nx lint storage-js
npx nx format                    # Auto-format
npx nx format:check              # Verify formatting in CI
npx nx typecheck supabase-js     # TS typecheck (provided by @nx/js/typescript plugin)
```

### Codegen

```bash
npm run codegen                  # Sync shared types into supabase-js
npm run codegen:check            # CI: fail if codegen output is stale
npm run codegen:postgrest        # Regenerate postgrest test types
npm run codegen:check:postgrest
```

### Documentation (TypeDoc)

```bash
npx nx docs auth-js              # HTML docs
npx nx docs:json auth-js         # JSON spec consumed by supabase.com/docs
npx nx run-many --target=docs:json --all
```

### Analysis & debugging

```bash
npx nx graph                     # Interactive dependency graph
npx nx show projects             # List all projects
npx nx show project auth-js      # Project details
npx nx affected --graph          # Visualize affected
npx nx reset                     # Clear Nx cache
```

## TypeScript Configuration

### Base config (`tsconfig.base.json`)

```jsonc
{
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "declarationMap": true,
    "importHelpers": true,
    "isolatedModules": true,
    "lib": ["es2022"],
    "moduleResolution": "bundler",
    "noEmitOnError": true,
    "noFallthroughCasesInSwitch": true,
    "skipLibCheck": true,
    "strict": true,
    "target": "es2022"
  }
}
```

### Root project references (`tsconfig.json`)

References the five core libraries that are part of the typecheck graph:

```jsonc
{
  "extends": "./tsconfig.base.json",
  "files": [],
  "references": [
    { "path": "./packages/core/functions-js" },
    { "path": "./packages/core/postgrest-js" },
    { "path": "./packages/core/realtime-js" },
    { "path": "./packages/core/storage-js" },
    { "path": "./packages/core/auth-js" }
  ]
}
```

> Note: `supabase-js` is **not** in the root references list — it builds via `tsdown` and has its own typecheck pipeline.

### Per-package configs

Each core package keeps `module: "CommonJS"` for backward compatibility, overrides `moduleResolution: "Node"` (required for CommonJS), and disables `isolatedModules`/`noImplicitOverride` since legacy code doesn't use `export type`/`override`. `supabase-js` uses `tsdown` to ship dual ESM/CJS with `.d.mts` + `.d.cts` outputs.

When adding a new package:

1. Set `composite: true` and `declaration: true`.
2. Add a `references` entry for each internal dependency.
3. If CommonJS, override `moduleResolution: "Node"` and disable strict isolated-modules options.
4. Run `npx nx sync` to update the root `tsconfig.json` automatically.

## Testing Infrastructure

### Unit tests (Jest)

- Location: `packages/core/<lib>/test/`
- Mirror the source structure
- Mock external dependencies; assert on public APIs

### Integration tests

Auth, Storage, and PostgREST use the Supabase CLI (`npx supabase start --workdir test`). Auth-js additionally has a Docker-Compose path under `infra/docker-compose.yml` exposed via `test:docker:*` targets:

```bash
npx nx test:docker:infra auth-js
npx nx test:docker:suite auth-js
npx nx test:docker:clean-post auth-js
```

Functions-js uses **testcontainers** (no manual setup); realtime-js uses mock WebSockets.

### Cross-platform tests (supabase-js)

Run against Node.js, Next.js (SSR), Expo (RN), Bun, Deno, and browsers (Playwright/Puppeteer). See the `test:deno:*` targets and `packages/core/supabase-js/test/` for runners.

## Library-Specific Notes

| Library      | Key constraints                                                                         |
| ------------ | --------------------------------------------------------------------------------------- |
| supabase-js  | Aggregates everything; default integration testing target; cross-platform matrix        |
| auth-js      | Security-critical; complex session/refresh logic; Docker integration tests             |
| postgrest-js | Pure HTTP client; large generated-types test surface (`test/types.generated.ts`)       |
| realtime-js  | WebSocket / Phoenix protocol; timing-sensitive — mock time when possible                |
| storage-js   | Platform-specific file handling; uploads via signed URLs                                |
| functions-js | Smallest surface area; uses Deno relay through testcontainers                           |

## Release Process

### Day-to-day (canary)

Every commit on `master` automatically:

1. Runs `release-canary.ts` (in `publish.yml`).
2. Computes the version bump from conventional commits.
3. Creates a prerelease (e.g. `2.105.2-canary.0`).
4. Updates each `package.json` (replacing `*` with the resolved version).
5. Publishes all `packages/core/*` to npm with the `canary` dist-tag.
6. Triggers `dogfood.yml` to verify against downstream consumers.

### Stable promotion (manual)

Maintainers run the `Publish releases` workflow with `version_specifier`, or locally:

```bash
npm run release-stable          # Wraps scripts/release-stable.ts
# Underlying nx commands you may see used:
npx nx release --dry-run                         # Preview
npx nx release --tag=latest --yes                # Promote to stable
npx nx release --specifier=2.105.2 --tag=latest  # Promote a specific version
```

### Beta releases (feature branches)

```bash
npm run release-beta            # Wraps scripts/release-beta.ts
```

Or trigger `publish.yml` via `workflow_dispatch` with `beta_version`.

### Changelog format

Per-package changelogs live next to each package; the workspace `CHANGELOG.md` aggregates everything. Packages with no user-facing changes render as:

```markdown
## @supabase/auth-js 2.105.1 (2026-04-28)

_No user-facing changes in this release._
```

## Common Pitfalls

### 1. Hardcoding internal versions

```jsonc
// ❌
"@supabase/auth-js": "2.105.1"
// ✅
"@supabase/auth-js": "*"
```

### 2. Running npm directly inside a package

```bash
# ❌
cd packages/core/auth-js && npm test
# ✅
npx nx test:auth auth-js
```

### 3. `nx run-many --target=test --all`

There is no shared `test` target across all packages — auth/storage/postgrest use orchestrator targets. Run the per-package suites from the matrix above.

### 4. Wrong commit scope

```bash
# ❌  commitlint will reject
git commit -m "fix(auth-js): resolve token issue"
# ✅
git commit -m "fix(auth): resolve token issue"
```

### 5. Bypassing the commit tool

```bash
# ❌
git commit -m "fix bug"            # No scope → fails commitlint
# ✅
npm run commit                     # Interactive, validated
```

### 6. Skipping cross-library tests

When changing a sub-package that `supabase-js` depends on, run the supabase-js test suite too — that's where integration regressions surface.

### 7. Breaking the public API

```typescript
// ❌  Don't change existing signatures
- signIn(email: string): Promise<void>
+ signIn(credentials: Credentials): Promise<void>

// ✅  Add new + deprecate old
signIn(credentials: Credentials): Promise<void>
/** @deprecated Use signIn(credentials) instead */
signInWithEmail(email: string): Promise<void> { return this.signIn({ email }) }
```

If a break is unavoidable, use `feat(auth)!: …` with a `BREAKING CHANGE:` footer.

## Pull Request Workflow

> See [CONTRIBUTING.md](../CONTRIBUTING.md#pull-request-process) for the full process.

### Before opening a PR

```bash
git checkout master && git pull upstream master
git checkout your-branch && git rebase master

npx nx format
npx nx affected --target=lint
npx nx affected --target=build
# Run the relevant per-package test suite(s):
npx nx test:auth auth-js          # if auth-js changed
npx nx test:storage storage-js    # if storage-js changed
# ...etc
npm run commit
```

### PR requirements

- ✅ At least 1 approving review from a code owner (see `CODEOWNERS`)
- ✅ All status checks green
- ✅ No conflicts with `master`
- ✅ Squash merge only (enforced)

### Preview releases

To get a pkg.pr.new preview build for a PR:

1. Open the PR.
2. Ask a maintainer to add the `trigger: preview` label.
3. The bot comments install instructions when the build is ready.

## When Providing Code Suggestions

1. **Think monorepo-wide** — a fix in `auth-js` may need integration tests in `supabase-js`.
2. **Use `nx`, never bare `npm` inside a package directory.**
3. **Suggest the correct per-package test suite** — don't recommend `nx test` for packages that need orchestrators.
4. **Respect fixed versioning** — never bump one package independently.
5. **Maintain compatibility** — additive changes only; deprecate before removing.
6. **Be aware of Docker requirements** — auth/storage/postgrest/functions need it.
7. **Follow existing patterns** — file layout, naming, error handling.
8. **Update JSDoc + READMEs** when changing public APIs.
9. **Write conventional commits** with the short scope (`auth`, not `auth-js`).
10. **Run `npm run codegen`** when changing shared types in supabase-js.

## Quick Decision Tree

**Q: Where does this code belong?**

- Auth → `packages/core/auth-js/`
- DB queries → `packages/core/postgrest-js/`
- Realtime / channels → `packages/core/realtime-js/`
- File storage → `packages/core/storage-js/`
- Edge Functions → `packages/core/functions-js/`
- Cross-cutting integration → `packages/core/supabase-js/`

**Q: How do I test this change?**

1. Add a unit test in the source library's `test/` folder.
2. If it touches `supabase-js`, add an integration test there.
3. Run the per-package suite: `npx nx test:auth auth-js` (etc.)
4. Run `npx nx affected --target=build` and `npx nx affected --target=lint`.

**Q: How will this be released?**

- Push to `master` → automatic canary on `canary` dist-tag.
- A maintainer promotes a validated canary to `latest` via `publish.yml`.
- All packages bump together; unchanged packages render "No user-facing changes".

## Branch & Repository Info

- Repo: `github.com/supabase/supabase-js`
- Default branch: `master`
- Historical note: original `functions-js` and `storage-js` repos used `main`; everything else used `master`. Useful when reading pre-monorepo git history.

## Key Reference Links

- **[../README.md](../README.md)** — Repository overview & install instructions
- **[../CONTRIBUTING.md](../CONTRIBUTING.md)** — Full contribution guide
- **[../docs/TESTING.md](../docs/TESTING.md)** — Per-package testing details
- **[../docs/RELEASE.md](../docs/RELEASE.md)** — Release operation manual
- **[../docs/MIGRATION.md](../docs/MIGRATION.md)** — Migration history
- **[../docs/SECURITY.md](../docs/SECURITY.md)** — Security policy
- **[../docs/JSR_PUBLISHING.md](../docs/JSR_PUBLISHING.md)** — JSR publishing
- **[Supabase Docs](https://supabase.com/docs)** • **[Nx Docs](https://nx.dev)** • **[Conventional Commits](https://www.conventionalcommits.org/)**

<!-- nx configuration start-->
<!-- Leave the start & end comments to automatically receive updates. -->

## General Guidelines for working with Nx

- For navigating/exploring the workspace, invoke the `nx-workspace` skill first - it has patterns for querying projects, targets, and dependencies
- When running tasks (for example build, lint, test, e2e, etc.), always prefer running the task through `nx` (i.e. `nx run`, `nx run-many`, `nx affected`) instead of using the underlying tooling directly
- Prefix nx commands with the workspace's package manager (e.g., `pnpm nx build`, `npm exec nx test`) - avoids using globally installed CLI
- You have access to the Nx MCP server and its tools, use them to help the user
- For Nx plugin best practices, check `node_modules/@nx/<plugin>/PLUGIN.md`. Not all plugins have this file - proceed without it if unavailable.
- NEVER guess CLI flags - always check nx_docs or `--help` first when unsure

## Scaffolding & Generators

- For scaffolding tasks (creating apps, libs, project structure, setup), ALWAYS invoke the `nx-generate` skill FIRST before exploring or calling MCP tools

## When to use nx_docs

- USE for: advanced config options, unfamiliar flags, migration guides, plugin configuration, edge cases
- DON'T USE for: basic generator syntax (`nx g @nx/react:app`), standard commands, things you already know
- The `nx-generate` skill handles generator discovery internally - don't call nx_docs just to look up generator syntax

<!-- nx configuration end-->
