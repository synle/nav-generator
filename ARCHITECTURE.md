# nav-generator — Architecture

## High-Level Overview

`nav-generator` is a client-side React 19 single-page app. It turns a custom plain-text schema of titles, headers, links, tabs, code blocks, HTML blocks, and nested nav blocks into a navigation page. The app serializes the schema into a `data:text/html,...` URL that loads the renderer. A browser bookmark stores the schema, not a snapshot of the rendered DOM or renderer code.

The app is hosted as a static site on GitHub Pages (`synle.github.io/nav-generator`). At runtime:

1. `index.html` is the local entry point, and `index.template.html` is the deployed entry point. Both load `index.js`, the IIFE bundle that Vite builds from `index.jsx`.
2. `index.jsx` renders the editor (`@monaco-editor/react`), parses the schema through helpers in `utils.js`, syntax-highlights code blocks with `prismjs`, and generates and previews the `data:` URL bookmark.
3. `sw-nav.js` registers as a service worker for offline support. Vite stamps a fresh `CACHE_VERSION` into it on every build so activation invalidates old caches.
4. Short-form tabs (`>>>Label`) bind to matching labeled code, HTML, or nav blocks. Legacy long-form tabs (`>>>Label|tabId`) remain accepted and migrate to short-form on render and save through `migrateSchemaToShortForm` in `utils.js`.

The app has no server or server-side API. Version history uses browser IndexedDB. Features run in the browser.

## Key Directories

- `/` — Flat repository. Source (`index.jsx`, `utils.js`, `sw-nav.js`, `tv-mode.js`, and `tv-mode-toggle.jsx`), styles (`index.scss` and `common.scss`), build config (`vite.config.js` and `vitest.config.js`), and HTML entry points live at the root.
- `test/` — Vitest tests (`*.test.js`), `setup.js` for Happy DOM bootstrap, and `README.md` for test conventions.
- `.github/workflows/` — CI workflows: `build-main.yml` (build and Pages deploy), `cleanup-artifacts.yml`, and `cleanup-pr-artifacts.yml`.

## Important Files

- `index.jsx` — The React app: schema parsing and rendering, Monaco editor, search, clipboard and download flows, and `data:` URL bookmark generation. TV/touch behavior lives in `tv-mode.js` and `tv-mode-toggle.jsx`.
- `utils.js` — Pure helpers for schema parsing, TV-link and TV-directive recognition, search regex construction (including the `/` fuzzy prefix), and short-form tab migration. Tests cover these helpers independently.
- `sw-nav.js` — Service worker with a 7-day cache TTL. The Vite plugin stamps a fresh `CACHE_VERSION` at `closeBundle`, which gives each build a unique `CACHE_NAME`.
- `index.html` — Local development shell. It loads `index.js` directly and skips service-worker registration on `localhost:8080`.
- `index.template.html` — Production shell deployed to GitHub Pages. It also loads `https://synle.github.io/nav-generator/index.js?hasCustomNavBeforeLoad=1` so generated `data:` URL bookmarks can detect wrapper mode.
- `vite.config.js` — Vite library build configuration. It uses `formats: ["iife"]`, `entry: "index.jsx"`, `outDir: "."`, `emptyOutDir: false`, source maps, and minification. Its `updateServiceWorker` plugin stamps the service-worker build timestamp.
- `vitest.config.js` and `test/setup.js` — Vitest configuration with Happy DOM and v8 coverage through `@vitest/coverage-v8`.
- `build.sh` — CI build script. It downloads `common.scss` from the shared `synle/bashrc` repository with size validation, rejecting empty files and files under 50% of the current size. It runs `npm install`, oxlint, coverage tests, then `npm run build`. It also writes the coverage report to `$GITHUB_STEP_SUMMARY` when that variable is set.
- `dev.sh` — Thin shim around the shared `synle/workflows` development watcher. It watches `*.json *.scss *.jsx *.js` and runs `npm run start`.
- `tv-mode.js` and `tv-mode-toggle.jsx` — Implement the per-origin TV/touch preference, keyboard shortcut, initial focus behavior, and Settings control.
- `package.json` — Declares the Vite build and Vitest scripts. It remains `private: true`; runtime dependencies include React 19, Monaco Editor, and Prism.
- `common.scss` — Shared base styles from `synle/bashrc`. `build.sh` attempts to refresh the committed snapshot; the snapshot remains available if the fetch fails.

## Build & Release Flow

- **Local development** — `dev.sh` invokes the shared watcher from `synle/workflows` and serves the repository root through `http-server` (`npm run start`). `index.html` is the local entry point. Service-worker registration is skipped on `localhost:8080`.
- **CI** — `.github/workflows/build-main.yml` runs on pushes and pull requests to `main` or `master`. It calls the shared `build-and-commit-sh.yml` workflow with `amend-triggering-commit: true` and `deploy-to-pages: true`. The shared pipeline:
  1. Checks out full history and installs dependencies with `npm ci`.
  2. Runs `build.sh`, which refreshes `common.scss` with size validation, installs dependencies, runs lint and coverage tests, then builds with Vite. The output stays at the repository root, and the Vite plugin stamps `sw-nav.js`.
  3. Formats the repository and explicitly checks lint and coverage before amendment because `build.sh` does not stop on every intermediate failure.
  4. On pushes only, amends generated changes into the triggering commit while preserving its author and message. It then force-pushes with an explicit lease against the triggering SHA. A newer remote commit rejects the push, and full history preserves ancestry. Pull requests validate without committing or persisting checkout credentials.
  5. Push builds upload the root as the Pages artifact and deploy through the shared workflow's existing Pages steps. The caller declares the shared workflow's contents, Pages, and OIDC permissions. Pull requests do not deploy.
- **Agent layout** — `AGENTS.md` holds repository context and migration guidance. Skills belong in `.agents/skills/<name>/SKILL.md`.
- **Release** — There is no semver or tag release pipeline. The deployed product is the latest commit on `main` published to GitHub Pages by the build workflow. `cleanup-artifacts.yml` and `cleanup-pr-artifacts.yml` handle artifact cleanup.
