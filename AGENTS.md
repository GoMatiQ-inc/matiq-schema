# Working on DBSchema (`matiq-schema`)

Standalone local desktop database design tool (`com.matiq.schema`, DBSchema) in the MatiQ Solutions family, built on the MatiQ Solutions desktop SDK (`@matiq-solutions/sdk`, not the Go MatiQ platform feature SDK). Read `README.md`, `docs/prototype-validation.md`, and `docs/desktop-validation.md` before changing behavior.

- Keep one implementation in this repository that produces both the standalone Electron app and the installable Solutions `.mqt` package (`src/tool.cjs`, `src/preload.cjs`, `src/index.html`, `src/app.mjs`, `src/schema.mjs`, `src/style.css`). Never copy tool implementation into `matiq-solutions`.
- Keep all editing, parsing (`@dbml/core`), SQL/file import, and DBML/SQL/PNG/PDF/SVG export strictly local with no required database server, model, or cloud account.
- Save projects atomically inside the SDK-provided data directory, preserve declared SQL types on export, and block close/update when there are unsaved edits.
- Keep the renderer sandboxed (`src/preload.cjs`), build the browser bundle with `npm run build:ui`, and keep generated `.prototype/`, `dist/`, `src/app.js`, and local registration files out of Git.
- Verify changes with `npm test` (unit/parser/storage/export) and `npm run test:native` (real Electron standalone workflow; set `DBSCHEMA_SUITE` to a matching `matiq-solutions` checkout to verify hosted installation and unified Settings). On Linux, run native tests under `xvfb-run` with a finite timeout.
- Do not claim release signing, notarization, or cross-OS qualification from development-key or single-OS runs. Update `docs/desktop-validation.md` with actual evidence and limitations.

## Prototype first

Before implementing UI changes, update the repository-owned prototype (`prototype/manifest.json`, `prototype/bridge.js`) with `npm run prototype`. Reuse the exact shared SDK standalone and Solutions hosted shells and the real `src/` renderer — never duplicate tool UI in `matiq-solutions`. Verify standalone and hosted modes and wait for explicit owner approval before applying design changes (`prestart` and `prepackage` enforce `matiq-tool prototype check` against `prototype/approval.json`).
