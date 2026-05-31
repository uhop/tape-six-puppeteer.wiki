# Release notes

## 1.1.0 — 2026-05-30

Browser-engine selection and the worker control channel — the provider side of tape-six's early-termination protocol, plus a `--browser chromium|firefox` contract.

- **Browser-engine selection.** `--browser <chromium|firefox>` / `-b` (env `TAPE6_BROWSER`, precedence CLI > env > default `chromium`) chooses the engine. `supportedBrowsers`, exported from `src/TestWorker.js`, is the single source of truth the CLI validates against. `TestWorker.#init()` maps the user-facing `chromium` to Puppeteer's launch product `chrome` (Chrome for Testing) and drives **Firefox over WebDriver BiDi**; `--no-sandbox` is applied to Chromium only. The whole per-context runner — iframe injection, the `__tape6_reporter` data plane, the control channel — runs unchanged across both engines. A browser that fails to launch now **reports a failing assertion** (with an `npx puppeteer browsers install <product>` hint) so a missing engine exits non-zero instead of a false-pass exit 0. WebKit is Playwright-only — use [tape-six-playwright](https://github.com/uhop/tape-six-playwright).
- **Worker control channel.** `TestWorker` now implements the provider side of tape-six's worker control channel. Each test runs in its own `BrowserContext` → `Page` (full origin/storage isolation) with the test in an iframe inside it. The runner stops a worker through `destroyTask(id, reason)`: `done` closes the context; `failOnce` / `timeout` (abort) first **cooperatively drain** the running test — posting `{type: 'tape6-terminate'}` into its iframe so `tape-six` arms `stopTest`, fires the abort signal, and the test unwinds at its next assertion while its cleanup hooks run — then, after `graceTimeout` (`TAPE6_GRACE_TIMEOUT`, default 5000 ms), **force-kill** it by closing the context, the Node-side kill an in-page iframe can't perform on itself. Completion is driven by the page `close` event, never by a reported event, so a force-killed page — which emits nothing — still completes `close(id)` exactly once. A per-worker wall-clock deadline is available via `TAPE6_WORKER_TIMEOUT` (default `0`, disabled).
- **Requires `tape-six` 1.10.0+.** The in-iframe `tape6-terminate` listener the cooperative drain targets ships in tape-six's hub control plane, so the dependency floor moves `^1.7.13` → `^1.10.0`. The force-kill backstop is driver-side and works against any version; the cooperative drain needs 1.10.0+ loaded inside the iframe.
- **Verification.** Full suite green on both engines — `npm test` (Chromium) and `npm run test:firefox` (Firefox / WebDriver BiDi), each 10 tests / 24 asserts. Manual control-channel fixtures under `tests/manual/` (not in the default test glob) exercise both halves: `hang.mjs` (uncooperative) is force-killed at its configured grace, while `cooperative.mjs` unwinds at the next assertion in ~13 ms — well before the kill would fire. `prettier` clean.
- **Dependency refresh.** `tape-six` `^1.7.13` → `^1.10.0`; `puppeteer` `^24.40.0` → `^25.1.0`; `prettier` (dev) `^3.8.1` → `^3.8.3`.

## Earlier releases

The current 1.x series:

- 1.0.4 _Replaced `process.exit()` with `process.exitCode` for graceful shutdown. Updated dependencies._
- 1.0.3 _Added `--help` and `--version` options. Converted write-tests workflow to a skill._
- 1.0.2 _Updated dependencies. Consolidated workflows._
- 1.0.1 _Renamed bin files from `tape-six-*` to `tape6-*` pattern._
- 1.0.0 _The first official release._
