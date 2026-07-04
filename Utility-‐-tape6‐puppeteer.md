<!-- markdownlint-disable-next-line first-line-heading -->

`tape6-puppeteer` runs test files in a headless browser via Puppeteer. Each test file gets its own browser context (a separate page and iframe, with isolated cookies and storage) in a headless engine — Chromium by default, or Firefox via `--browser`.

# Usage

With tests properly configured (see [Set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests)),
it can be invoked without arguments:

```bash
tape6-puppeteer
```

`tape6-puppeteer` follows the same conventions as [tape6](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6)
and accepts the same arguments.

# Configuring `tape6-puppeteer`

`tape6-puppeteer` supports the same configuration as [tape6](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6).

Additionally, it supports the following options:

- `--start-server` &mdash; automatically starts `tape6-server` before running tests.
  - Without this flag, `tape6-server` must already be running.
  - The server URL defaults to `http://localhost:3000` and can be overridden with
    `--server-url URL` (`-u`), `TAPE6_SERVER_URL`, or `HOST` and `PORT` environment variables.
- `--browser <chromium|firefox>` (`-b`) &mdash; the browser engine to run tests in
  (default `chromium`; env `TAPE6_BROWSER`). See [Choosing a browser engine](#choosing-a-browser-engine).
- `--browsers <list|all>` &mdash; fan out over both engines in one invocation
  (env `TAPE6_BROWSERS`; overrides `--browser`). See [Choosing a browser engine](#choosing-a-browser-engine).
- `--h2` &mdash; HTTP/2 mode (env `TAPE6_PROTOCOL=h2`). See [HTTP/2](#http2).

# Choosing a browser engine

Tests run on Chromium by default. Pick another engine with `--browser` (`-b`) or the `TAPE6_BROWSER`
environment variable — `chromium` or `firefox`. The CLI flag overrides the environment variable,
which overrides the default.

```bash
tape6-puppeteer --start-server --browser firefox --flags FO
TAPE6_BROWSER=firefox tape6-puppeteer --start-server --flags FO
```

Only Chromium is fetched on install. Add Firefox on demand (a run that requests a missing engine
fails with an installation hint rather than reporting a false pass):

```bash
npx puppeteer browsers install firefox   # or: npm run browser:all
```

The per-context model, iframe injection, and the control channel are identical across both engines —
only the launched browser differs. The user-facing `chromium` maps to Puppeteer's `chrome` product;
Firefox is driven over WebDriver BiDi. `--no-sandbox` is applied to Chromium only.

> For WebKit, use the sibling runner [tape-six-playwright](https://github.com/uhop/tape-six-playwright);
> Puppeteer drives only Chromium and Firefox.

## Running several engines at once

`--browsers` (comma-separated engine names, or `all`; env `TAPE6_BROWSERS`; overrides `--browser`)
fans the suite out over both engines in one invocation. Each engine runs the full suite
sequentially and prints its own summary; a final line gives the per-engine verdict, and the run
exits non-zero if any engine fails. An engine that fails to launch records FAIL and the remaining
engines still run.

```bash
tape6-puppeteer --start-server --browsers all --flags FO
tape6-puppeteer --start-server --browsers chromium,firefox --flags FO
```

```
Browser: chromium
  ♥️   tests: 10, asserts: 24, passed: 24, ...
Browser: firefox
  ♥️   tests: 10, asserts: 24, passed: 24, ...

Browsers: chromium PASS, firefox PASS
```

This is the cheap way to catch cross-engine web-platform gaps — an engine missing a spec method
(a Web Streams member, say) passes everywhere else and fails only there, which single-engine
testing never surfaces.

# Server

`tape6-puppeteer` requires `tape6-server` (from `tape-six`) to serve test files to the browser.
If the server is not reachable, the runner prints instructions on how to start it.

# HTTP/2

`tape6-server` (tape-six 1.12+) can serve HTTPS with HTTP/2 (HTTP/1.1 is still accepted via ALPN).
Opt in with `--h2`, `TAPE6_PROTOCOL=h2`, or the sticky `tape6.server.protocol` configuration —
the runner mirrors the server's flag > env > config resolution:

```bash
tape6-puppeteer --h2 --start-server --flags FO
tape6-puppeteer -u https://localhost:3000 --flags FO   # external h2 server
```

`--h2` implies an `https:` server URL and is passed through to a self-launched server. Certificates
are handled automatically: the browser launches with `acceptInsecureCerts` (covers Chromium over CDP
and Firefox over WebDriver BiDi alike), and the runner's own control requests trust `TAPE6_CERT`
when set (e.g. an mkcert certificate), else the server's cached auto-generated certificate
(`node_modules/.cache/tape6/`), else fall back to relaxed verification scoped to those requests
only — never process-wide.

HTTP/1.1 remains the default: h2 means TLS, and a self-signed certificate blocks service-worker
registration even after an interstitial click-through. Opt in per suite for features that require
h2 — e.g. `fetch()` request-body streaming (`duplex: 'half'`), which Chromium supports over h2/h3
only. The h2 server mode is Node-only; under Bun or Deno the runner starts the server child with
`node` from `PATH`.

# Implementation details

`tape6-puppeteer` is the main entry point. It detects the runtime and delegates to `tape6-puppeteer-node` internally.
If needed, `tape6-puppeteer-node` can be invoked directly to run on Node without the dispatcher.

For Bun or Deno, use `--self` to get the script path:

```jsonc
{
  "scripts": {
    "test": "tape6-puppeteer --start-server --flags FO",
    "test:bun": "bun run `tape6-puppeteer --self` --start-server --flags FO",
    "test:deno": "deno run -A `tape6-puppeteer --self` --start-server --flags FO"
  }
}
```

Then test in different environments:

```bash
npm test
npm run test:bun
npm run test:deno
```

## Test environment

Tests run in a real browser (Chromium or Firefox) managed by [Puppeteer](https://www.npmjs.com/package/puppeteer).
Each test file gets its own browser context (page + iframe, with isolated cookies and storage) and full DOM
and Web API access. For `.js`/`.mjs` files, an importmap is injected from the server. For `.html` files, the
file is loaded directly as the iframe source.

## Stopping in-flight tests (control channel)

`tape6-puppeteer` implements the provider side of tape-six's worker control channel. When the runner stops a
worker — fail-once (`O` flag), bail-out, or a per-worker deadline — it first posts a `tape6-terminate` message
into the test's iframe so the running test unwinds at its next assertion and runs its cleanup hooks. If the test
doesn't exit within a grace period, the driver force-closes its browser context — a real kill that in-page code
can't perform on a hung iframe.

Two environment variables tune this:

- `TAPE6_GRACE_TIMEOUT` — ms a worker gets to drain after a terminate before its context is force-closed (default: `5000`).
- `TAPE6_WORKER_TIMEOUT` — per-worker wall-clock deadline in ms; on expiry the worker is drained then force-killed (default: `0`, disabled).

The cooperative drain requires a `tape-six` that ships the hub control plane; the force-kill backstop works with any version.
