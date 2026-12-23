# AGENTS.md

Guidance for AI coding agents working in this repository.

## Cross-Agent File Layout

- Store skills in `.agents/skills/<name>/SKILL.md`, not `.claude/skills/`.
- Use `AGENTS.md` for agent context. When `CLAUDE.md` exists without an `AGENTS.md` in the same directory, rename it to `AGENTS.md`. If both exist, merge their instructions into `AGENTS.md` without losing distinct guidance before removing `CLAUDE.md`.
- Update references to migrated skill paths and renamed context files.

## Project Overview

Client-side React application that converts bookmark lists into bookmarkable data URLs. Each URL embeds its schema and loads the renderer from GitHub Pages. No backend; everything runs in the browser. Build artifacts are committed to the repo root for GitHub Pages deployment.

## Commands

```bash
npm test               # Run all tests
npm run lint           # oxlint static analysis
npm run test:watch     # Watch mode
npm run test:coverage  # Coverage thresholds are configured in vitest.config.js
npm run test:update-snapshots # Update inline snapshots once (optional test-file filters after --)
./build.sh             # Full build: install, lint, tests with coverage, build
npm run build          # Production build -> index.js / index.css / source maps at repo root
npm start              # HTTP server with CORS on port 8080
./dev.sh               # Watch mode, rebuilds every 3 seconds
npm run format         # oxfmt --write .
npm run format:check   # oxfmt --check .
```

Tests live in `test/` and run on Vitest with Happy DOM (Node 16+).

## Test Assertions

- Prefer `toMatchInlineSnapshot` over `toEqual` or `toMatchObject` for concise, deterministic objects, arrays, and multiline output when the complete value is the contract.
- Keep focused scalar, emptiness, identity, relational, error, and DOM/accessibility matchers when they communicate behavior more clearly. Retain explicit input-dependent expectations in table-driven and property tests.
- Snapshot only stable public output, not copied implementation logic, large source files, or incidental DOM structure. Match genuinely nondeterministic fields explicitly rather than weakening deterministic fields.
- Update snapshots with `npm run test:update-snapshots`; restrict updates with a test-file filter, for example `npm run test:update-snapshots -- test/utils.test.js`.
- Review every generated snapshot diff against the intended behavior before committing. Never accept updates merely to make a failing test pass; rerun tests without update mode afterward.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for the system map and file responsibilities. Keep `common.scss` changes synchronized with the `synle/bashrc` repo.

### Schema syntax

| Marker   | Meaning                   |
| -------- | ------------------------- |
| `!`      | Page title                |
| `#`      | Section header            |
| `\|`     | Same-tab link             |
| `\|\|\|` | New-tab link              |
| ` ``` `  | Code block                |
| `---`    | HTML block                |
| `:::`    | Nav block (nested schema) |
| `>>>`    | Tabs                      |
| `@`      | Custom favicon URL        |

Tabs bind by label: short-form `>>>Label` matches its content block (`:::Label`, ` ```Label `, or `---Label`) by trimmed label string. Legacy long-form `>>>Label\|tabId` still parses (explicit id wins). Schemas auto-migrate to short-form on first render and every save; migration is idempotent and scope-aware (see `test/migrate-schema.test.js`).

## Key Concepts

- **Data URLs** — generated bookmarks embed the schema and load the renderer from GitHub Pages. They do not store a rendered DOM snapshot. Service-worker caching does not guarantee offline rendering for data URLs.
- **NavBeforeLoad + schema cache** — consumer pages loading `index.js?hasCustomNavBeforeLoad=1` supply the schema through a `NavBeforeLoad` DOM event (`renderSchema(newSchema)` callback). Renders are cached stale-while-revalidate in localStorage under `navSchemaCache:<href>`. Cache is disabled for non-http(s) URLs and for `?newNav` / `?loadNav`.
- **Tab selection persistence** — selected tabs survive refresh via sessionStorage key `navTabSelection`, scoped by stable tab-id suffixes and cleared whenever the schema changes (`App.onSetSchema`). Anonymous generated blocks are not persisted.
- **CodeBlockWrapper** — collapsible code block, collapsed by default; content over 10 lines shows a preview plus a "Show More" link (the only per-block expand affordance). Alt+\ / Cmd+\ bulk-toggles all blocks via the `NavGenCodeBlockCollapseAll` custom event.
- **Monaco editor** — loaded from npm (`@monaco-editor/react`) with custom `nav-generator` language and light/dark themes. The editor shows a loading message while it initializes.
- **Version history** — IndexedDB database `VersionsDB`; snapshots auto-save deduplicated by value; restore via dedicated page.

## CI/CD

`.github/workflows/build-main.yml` runs on pushes and PRs to main/master. It calls the shared `build-and-commit-sh.yml` workflow with `amend-triggering-commit: true` and `deploy-to-pages: true`. The shared pipeline runs `build.sh` (refresh `common.scss` with size validation, install, lint, coverage tests, build), formats, then explicitly checks npm lint and coverage before amendment. On branch pushes only, generated changes amend the triggering commit while preserving its author and message, then push with an explicit `--force-with-lease` against the triggering SHA. Full-history checkout preserves ancestry; a newer remote commit rejects the push. PRs validate without committing or persisting checkout credentials. The shared workflow uploads the root as a Pages artifact and deploys only on pushes.

## Notes

- Pure JavaScript/JSX — no TypeScript.
- JSDoc comments are mandatory for all functions, components, and non-trivial code on every change.
- Custom HTML elements `<load>`, `<tabs>`, `<tab>` are used for styling.
- `javascript://` links execute through `new Function()`, not `eval()`.
- PRs merge with squash only — one commit per PR.
