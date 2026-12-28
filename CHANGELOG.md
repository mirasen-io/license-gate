# @mirasen/license-gate

## 1.0.7

### Patch Changes

- 3072629: dependabot: dependency updates for PR #51
- 96ec220: dependabot: dependency updates for PR #53
- d5f0d6d: dependabot: dependency updates for PR #54
- 046729f: dependabot: dependency updates for PR #55

## 1.0.6

### Patch Changes

- 8a8b881: dependabot: dependency updates for PR #44
- ab35204: dependabot: dependency updates for PR #47
- 6b1f80b: dependabot: dependency updates for PR #48
- ee6ae71: dependabot: dependency updates for PR #49
- 6005296: dependabot: dependency updates for PR #50

## 1.0.5

### Patch Changes

- 5d787c9: dependabot: dependency updates for PR #39
- 6fa0952: dependabot: dependency updates for PR #41
- e1828fe: dependabot: dependency updates for PR #42
- 52b809c: dependabot: dependency updates for PR #43

## 1.0.4

### Patch Changes

- f4be9d6: chore: update deps
- 306007b: dependabot: dependency updates for PR #31
- 732a7f0: dependabot: dependency updates for PR #37
- 902703d: dependabot: dependency updates for PR #38

## 1.0.3

### Patch Changes

- 41782cd: dependabot: directory '/', update @npmcli/arborist
- 41782cd: dependabot: directory '/', update @types/node
- 02946b9: dependabot: directory '/', update globals
- 02946b9: dependabot: directory '/', update publint
- 02946b9: dependabot: directory '/', update typescript-eslint
- 41782cd: dependabot: directory '/', update @types/node
- c29bad9: dependabot: directory '/', update eslint
- 02946b9: dependabot: directory '/', update globals
- 02946b9: dependabot: directory '/', update typescript-eslint
- 307cfe6: dependabot: directory '/', update @vitest/coverage-v8
- 02946b9: dependabot: directory '/', update publint
- 307cfe6: dependabot: directory '/', update vitest
- 41782cd: dependabot: directory '/', update @types/node
- c29bad9: dependabot: directory '/', update eslint
- 02946b9: dependabot: directory '/', update typescript-eslint
- 886e039: dependabot: dependency updates for PR #20
- 5e053aa: dependabot: dependency updates for PR #30

## 1.0.2

### Patch Changes

- 7fb8419: dependabot: directory '/', update @npmcli/arborist
- 7fb8419: dependabot: directory '/', update @types/node
- 7fb8419: dependabot: directory '/', update prettier
- 7fb8419: dependabot: directory '/', update typescript-eslint
- 5d8c990: dependabot: directory '/', update @types/node
- 5d8c990: dependabot: directory '/', update @vitest/coverage-v8
- 5d8c990: dependabot: directory '/', update eslint
- 5d8c990: dependabot: directory '/', update prettier
- 5d8c990: dependabot: directory '/', update typescript-eslint
- 5d8c990: dependabot: directory '/', update vitest
- e66eca8: dependabot: directory '/', update @npmcli/arborist
- ffb3f93: dependabot: directory '/', update typescript-eslint
- ccbee8b: dependabot: directory '/', update @changesets/cli
- ccbee8b: dependabot: directory '/', update eslint
- ccbee8b: dependabot: directory '/', update globals
- ccbee8b: dependabot: directory '/', update prettier
- ccbee8b: dependabot: directory '/', update publint
- ccbee8b: dependabot: directory '/', update typescript-eslint

## 1.0.1

### Patch Changes

- 807c417: dependabot: directory '/', update @types/node
- 886830d: dependabot: directory '/', update @types/node
- 886830d: dependabot: directory '/', update eslint
- 886830d: dependabot: directory '/', update globals
- 886830d: dependabot: directory '/', update prettier
- 886830d: dependabot: directory '/', update typescript-eslint
- 4539f7f: dependabot: directory '/', update @types/node
- 600a003: dependabot: directory '/', update @npmcli/arborist
- 600a003: dependabot: directory '/', update @types/node
- 600a003: dependabot: directory '/', update eslint
- 600a003: dependabot: directory '/', update prettier
- 600a003: dependabot: directory '/', update typescript-eslint
- 787718a: dependabot: directory '/', update @vitest/coverage-v8
- 787718a: dependabot: directory '/', update typescript-eslint
- 787718a: dependabot: directory '/', update vitest

## 1.0.0

### Major Changes

- 6169add: Initial implementation of `@mirasen/license-gate` — a strict, local, default-deny license
  policy gate for npm projects (single-package, workspaces, monorepos).
  - Two CLI commands: `license-gate check` (gate the installed graph against
    `licenses/allowed-hard.txt` and `licenses/allowed-packages.txt`) and `license-gate
collect` (enumerate installed package/license metadata, no policy I/O).
  - Project root is always `process.cwd()` — no walk-up rescue, no `--cwd`.
  - Graph discovery via `@npmcli/arborist.loadActual()` + `tree.inventory`. Captures
    non-hoisted workspace installs and transitive duplicates.
  - `--workspace <name|path>` narrows the evaluation set via reachability over
    `node.edgesOut` (never by realpath prefix, never by re-pointing Arborist).
  - License detection is non-inferential: only a non-empty string `package.json#license`
    is read. Object/array shapes and missing fields map to `could not determine`.
  - Literal-first matching: the full license string is searched in `allowed-hard.txt`
    before any SPDX parsing.
  - SPDX boolean shape (OR/AND/parens) is supported via `spdx-expression-parse`. Each
    leaf — including WITH-exception leaves rendered as `"<license-id> WITH <exception-id>"`
    composites — is a literal allowlist lookup. No normalisation, no `spdx-correct`, no
    `spdx-satisfies`.
  - Two top-level violation reasons (`license-not-in-allowlist`,
    `package-not-in-allowlist`) with two diagnostic detail codes
    (`literal-not-allowed-and-spdx-unparseable`, `spdx-expression-not-satisfied`).
  - `check --out` is rejected with exit 2; output flags are `check --json <path>` and
    `collect --out <path>` / `collect --json <path>`.
  - Programmatic API exported from `@mirasen/license-gate` (`runCheck`, `runCollect`).
  - Engines tightened to Node ≥22.9.0.
  - Public package records (`InstalledPackageRecord`, `CollectedRecord`, every JSON
    decision/record emitted by `check --json` / `collect --json`) intentionally do NOT
    carry a `workspace` field. Physical placement of an installed copy (hoisted vs.
    workspace-local) is communicated entirely through the relative `path` field —
    `node_modules/foo` for hoisted deps, `apps/web/node_modules/foo` for non-hoisted
    workspace-local copies. The `--workspace <name|path>` CLI flag still narrows the
    evaluation set to a workspace's reachable graph; that behavior is unchanged.
