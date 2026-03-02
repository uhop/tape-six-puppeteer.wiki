<!-- markdownlint-disable-next-line first-line-heading -->

`tape6-puppeteer` runs test files in a headless browser via Puppeteer. Each test file gets its own iframe inside headless Chrome.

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

Additionally, it supports the following option:

- `--start-server` &mdash; automatically starts `tape6-server` before running tests.
  - Without this flag, `tape6-server` must already be running.
  - The server URL defaults to `http://localhost:3000` and can be overridden with
    `--server-url URL` (`-u`), `TAPE6_SERVER_URL`, or `HOST` and `PORT` environment variables.

# Server

`tape6-puppeteer` requires `tape6-server` (from `tape-six`) to serve test files to the browser.
If the server is not reachable, the runner prints instructions on how to start it.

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

Tests run in a real browser (headless Chrome) managed by [Puppeteer](https://www.npmjs.com/package/puppeteer).
Each test file gets its own iframe with full DOM and Web API access. For `.js`/`.mjs` files,
an importmap is injected from the server. For `.html` files, the file is loaded directly as the iframe source.
