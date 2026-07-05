# tape-six-puppeteer

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/tape-six-puppeteer.svg
[npm-url]: https://npmjs.org/package/tape-six-puppeteer
[node-ci-img]: https://github.com/uhop/tape-six-puppeteer/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/tape-six-puppeteer/actions/workflows/tests.yml

`tape-six-puppeteer` is a helper for [tape-six](https://www.npmjs.com/package/tape-six)
to run tests in a headless browser via Puppeteer. It works with Node, Deno, and Bun.

Each test file runs in its own browser context — a separate page and iframe with
isolated cookies and storage — in a headless engine, providing full browser
environment isolation. Chromium runs by default; Firefox is available via `--browser`.
The runner requires `tape6-server` to serve test files.

See the [tape-six wiki](https://github.com/uhop/tape-six/wiki) for details on writing tests and configuration.

# How to use

1. Install `tape-six-puppeteer` in your project: `npm i -D tape-six-puppeteer`.
2. Write tests using [tape-six](https://www.npmjs.com/package/tape-six).
3. Configure your tests: [set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests).
4. Run tests: `npm test`.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/tape-six-puppeteer)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Ftape-six-puppeteer&type=wikis).

# Documentation

- [tape6-puppeteer](Utility-‐-tape6‐puppeteer) &mdash; the CLI reference: options, environment variables, browser selection, server handshake. Read this to run or script the utility.
- [Release notes](Release-notes) &mdash; what changed in each version.

Writing tests, configuration, flags, and reporters are `tape-six` topics &mdash; see its wiki: [set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests), [Puppeteer environment](https://github.com/uhop/tape-six/wiki/Environment-%E2%80%90-Puppeteer).

# AI agents

If you are an AI coding agent, see [AGENTS.md](https://github.com/uhop/tape-six-puppeteer/blob/main/AGENTS.md) for project conventions, commands, and architecture.

LLM-friendly documentation:

- [llms.txt](https://github.com/uhop/tape-six-puppeteer/blob/main/llms.txt) &mdash; concise reference.
- [llms-full.txt](https://github.com/uhop/tape-six-puppeteer/blob/main/llms-full.txt) &mdash; full reference with architecture details.

# Formalities

The project is distributed under the 3-clause BSD license.
