# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`@izgateway/uuid-cjs` is a CommonJS drop-in replacement for `uuid` v14, which is ESM-only. IZ Gateway Next.js apps use it as an npm override (`"uuid": "npm:@izgateway/uuid-cjs@^14.0.0"`) so that `require('uuid')` callers such as next-auth v4 keep working while the tree resolves to a version that clears GHSA-w5hq-g745-h8pq. `README.md` has the full background and consumer instructions.

This is a public repository. Do not put secrets, tokens, internal hostnames or people's names in code, tests, commits, PRs or `openspec/`.

## Commands

```sh
npm test                                                    # node --test src/test/*.test.js
node --test --test-name-pattern="<pattern>" src/test/*.test.js   # run a single test
```

There is no build, lint or install step. The package has no dependencies and no dev dependencies; keep it that way.

## Architecture

- `src/index.js` is the whole implementation: `v1`, `v3`, `v4`, `v5`, `v6`, `v7`, `validate`, `parse`, `stringify`, `version`, `NIL`, `MAX`. It uses only the Node built-in `crypto` module, so the result is FIPS-compliant when Node runs in FIPS mode. Do not add a dependency on `uuid` or any other package, and do not introduce ESM syntax.
- `src/index.d.ts` holds the TypeScript declarations. Keep it in step with `src/index.js`, including the overloads (for example, `v4()` with no arguments returns `string`).
- The exported API must match `uuid@14` exactly, including the optional `options`, `buf` and `offset` parameters. `openspec/specs/shim-api/spec.md` is the contract.
- `.npmignore` keeps `.github/`, `openspec/` and `src/test/` out of the published package.

## Release process

The branching model is `feature → main`. `.github/workflows/ci.yml` does both jobs:

- **Every PR push** runs the tests and publishes an `X.Y.Z-dev.<run>` build to GitHub Packages under the `dev` dist-tag.
- **Every merge to `main` publishes a release** under `latest`, commits the version bump, tags it and creates a GitHub Release. The PR label picks the bump: none or `bump:patch` is a patch, `bump:minor` a minor, `bump:major` a major.

So a docs-only PR still produces a patch release when it merges. Do not edit `version` in `package.json` by hand; the workflow owns it.

## OpenSpec

`openspec/specs/` holds the current capability specs (`shim-api`, `ci-publish-workflow`, `secret-safety`) and `openspec/changes/` holds in-flight changes. Before you change behavior that a spec covers, read the spec and keep the code consistent with it.

This repo requires the OpenSpec CLI **2.0.0 or later**. The `openspec-*` skills drive the workflow. OpenSpec installs them globally on each machine (for Claude Code, in `~/.claude/skills/`), and this repo does not contain them. Use them only when asked. Before any OpenSpec work, run `openspec --version`. If the command is missing, the version is below 2.0.0, or the `openspec-*` skills are not available, stop and tell the user to upgrade (`npm install -g @fission-ai/openspec@latest`, then `openspec update` in this repo).
