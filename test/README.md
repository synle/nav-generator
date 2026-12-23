# Test Suite

Vitest with Happy DOM. Tests cover pure helpers in `utils.js`, the service worker, TV/touch mode, and schema behaviors such as migration, tabs, nav blocks, and caching.

## Test Files

- `utils.test.js` — link/schema line parsing, search regex, sorting, data URL generation
- `search.test.js` — fuzzy (`/`), substring, and Google (`?`) search plus autocomplete
- `sw-nav.test.js` — cache configuration, URL filtering, expiration
- `migrate-schema.test.js` / `tab-shortform.test.js` — short-form tab migration (idempotent, scope-aware)
- `tab-persistence.test.js` — sessionStorage tab selection across refreshes
- `nav-block.test.js` — nested nav block rendering/parsing
- `nav-schema-cache.test.js` — localStorage schema cache behavior
- `code-block-collapse-shortcut.test.js` — Alt+\ / Cmd+\ bulk collapse event
- `index-init.test.js` — app bootstrap smoke test
- `tv-mode.test.jsx` — URL and storage preferences, Escape shortcut, and initial focus
- `tv-renderer.test.js` / `tv-schema.test.js` — TV link rendering, dedicated layouts, and directive parsing

## Running

```bash
npm test               # all tests
npm run test:watch     # watch mode
npm run test:coverage  # coverage thresholds are configured in vitest.config.js
npm run test:update-snapshots # update snapshots once; append -- test/utils.test.js to scope
npm run test:ui        # Vitest UI
```

## Assertions and Snapshots

Follow the snapshot selection and review rules in [AGENTS.md](../AGENTS.md#test-assertions). Inline snapshots keep stable expected output beside the assertion; focused matchers remain appropriate for scalar, identity, and DOM behavior.

## Setup

`setup.js` configures cleanup after each test plus mocks for `window.matchMedia`, `localStorage`, `navigator.clipboard`, IndexedDB, and a crypto polyfill for Happy DOM.

CI runs tests via `build.sh` before every build; failures block the build.
