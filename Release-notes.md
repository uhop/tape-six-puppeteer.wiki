# Release notes

## 1.2.2 — 2026-07-11

The browser-driver kit adoption: the runner now rides tape-six's shared driver machinery instead of a local copy.

- **Browser-driver kit.** tape-six 1.15.0 hoisted the driver-backed browser machinery into core (`tape-six/driver/`), and this release adopts it — completing for the whole runner what the 1.2.1 `controlFetch` adoption did for the control plane. `src/TestWorker.js` shrinks to the four-member Puppeteer adapter (`supportedBrowsers`, `pageErrorEvent`, `launchBrowser` with the `chromium` → `chrome` product mapping, the Chromium-only `--no-sandbox` switch, launch-level `acceptInsecureCerts`, and the install-remediation hint, `newContext` via `createBrowserContext()`), and `bin/tape6-puppeteer-node.js` becomes a single `runDriverCli(...)` call — about 600 lines of previously-mirrored code now live in core, so future driver fixes arrive via `tape-six` updates. No behavior change: options, environment variables, output, and exit codes are identical.
- **Typings simplification.** The sidecar is rebuilt on the kit's shipped types: it now just narrows the base's deliberately-`any` driver handles to Puppeteer's `Browser` / `BrowserContext`. The `TestWorkerOptions` interface and the `EventServerReporter | OutputReporter` constructor union are gone — tape-six ≥ 1.14.1 typings made both unnecessary. `ts-check` (strict, `skipLibCheck: false`) and `js-check` stay clean.
- **Requires `tape-six` 1.15.0+.** The dependency floor moves `^1.14.0` → `^1.15.0` for the driver kit.
- **Dependency refresh.** TypeScript (dev) crosses the major to `^7.0.2`; `@types/node` `^26.1.1`, `prettier` `^3.9.5`; lockfile regenerated from scratch.
- **Verification.** Full matrix green (10 tests / 24 asserts each): the two-engine fan-out (Chromium, Firefox over WebDriver BiDi), Chromium × Node/Bun/Deno, and an h2 run exercising the adapter's launch-level insecure-certs path. CLI smoke: `--help` / `--version` / `--self` / `--info` / invalid-engine rejection identical to 1.2.1. `prettier`, `ts-check`, and `js-check` clean.

## 1.2.1 — 2026-07-05

Readiness-probe fix: server checks are now bounded and name their failures.

- **Bounded readiness probes.** Every control request carries a hard 3s deadline, and the server probe distinguishes ok / protocol mismatch / down instead of hanging: a TLS-vs-plaintext mismatch (an h1 server behind an `https:` URL — typical when chaining h1 and h2 runs) is reported explicitly on every exit path. Under `--start-server` the runner waits up to ~4s for the port to free before self-launching and runs a deadline-based readiness loop (15s cap). A chained h1 → h2 run that previously could hang for minutes now completes or fails in seconds.
- **Shared control-plane client.** The runner's cert-tolerant control requests now come from tape-six itself (`tape-six/utils/controlFetch.js`, hosted upstream since 1.14.0) instead of a local copy — one canonical implementation shared by the sister runners. No behavior change; the trust ladder (`TAPE6_CERT` > cached server certificate > relaxed, always request-scoped) is unchanged.
- **Requires `tape-six` 1.14.0+.** The dependency floor moves `^1.13.0` → `^1.14.0` for the hosted control-plane client.
- **Typing upkeep.** tape-six 1.14.0's new `.d.ts` sidecars (`config`, `State`, `test`, `timer`) are absorbed: precise casts on the options-bag reads in the CLI, and `TestWorker`'s constructor now also accepts tape-six's `OutputReporter` (its `State` doesn't structurally satisfy `EventServerReporter` — an upstream typings gap, filed). `ts-check` and `js-check` stay clean.
- **Verification.** Full matrix green (10 tests / 24 asserts each): Chromium × Node/Bun/Deno on both h1 and h2, Firefox (WebDriver BiDi), chained h1 → h2 runs back-to-back. `prettier`, `ts-check`, and `js-check` clean.

## 1.2.0 — 2026-07-03

HTTP/2 support, multi-engine fan-out, and shipped TypeScript types.

- **HTTP/2 mode.** `--h2` opts into `tape6-server`'s h2 mode (tape-six 1.12+; HTTP/1.1 is still accepted via ALPN). The runner resolves the protocol exactly like the server (`--h2` > `TAPE6_PROTOCOL` > `tape6.server.protocol` config > `h1`), upgrades the server URL to `https:`, and passes `--h2` through to a self-launched server; an explicit `https:` `--server-url` enables TLS handling without the flag. Certificates are handled automatically: the browser launches with `acceptInsecureCerts` — one option covering both Chromium (CDP) and Firefox (WebDriver BiDi) — and the runner's own control requests (`src/controlFetch.js`, new) go through `node:https` with trust scoped to those requests only: `TAPE6_CERT` pinned as CA when set, else the server's cached auto-generated certificate (`node_modules/.cache/tape6/`), else relaxed verification. Never process-wide. The h2 server mode is Node-only, so under Bun/Deno a self-launched h2 server child runs on `node` from `PATH`.
- **Multi-engine fan-out.** `--browsers <list|all>` (env `TAPE6_BROWSERS`; overrides `--browser`; duplicates deduped) runs the full suite once per engine sequentially — a fresh reporter per engine, so counts and summaries are per-engine — then prints a final `Browsers: chromium PASS, firefox PASS` verdict line and exits non-zero if any engine failed. An engine that fails to launch records FAIL and the remaining engines still run. New `test:all` script; the wiki's [utility page](Utility-‐-tape6‐puppeteer) documents both features.
- **TypeScript types.** `src/TestWorker.d.ts` is a hand-written sidecar advertised via `// @ts-self-types`, typing `TestWorker`, `TestWorkerOptions`, and `supportedBrowsers` on top of the `EventServer` types tape-six 1.13.0 ships. The `extends`-clause `any`-cast that papered over the untyped base is gone; a new strict `ts-check` script (`tsconfig.json`, `skipLibCheck: false`) verifies the sidecar against upstream types.
- **Requires `tape-six` 1.13.0+.** The dependency floor moves `^1.12.0` → `^1.13.0` for the shipped `EventServer` types; h2 needs the 1.12+ server, comfortably inside the floor.
- **Verification.** Full matrix green (10 tests / 24 asserts each): Chromium × Node/Bun/Deno on both h1 and h2, Firefox (WebDriver BiDi) on both, and the fan-out on both. All three control-request trust rungs exercised (pinned `TAPE6_CERT` against an external server, cached certificate, relaxed). Launch-failure fan-out verified (per-engine FAIL, run continues, exit 1), plus the manual control-channel harness (cooperative drain ~30 ms vs force-kill at grace). `prettier`, `ts-check`, and `js-check` clean.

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
