# kensaku

[日本語版はこちら](./README_JA.md)

`kensaku` is a CLI that scans GitHub Actions `uses:` entries and shows or applies updates that pin action references to commit SHAs.

Requires Node.js 22 or later.

## Installation

```shell
npm install -g kensaku
pnpm add -g kensaku
bun add -g kensaku
```

## Usage

```shell
kensaku check
kensaku fix
kensaku --version
kensaku -v
```

By default, it scans `.github/workflows/**/*.yml` and `.github/workflows/**/*.yaml` under the current directory.

```shell
kensaku check --path ".github/workflows/release.yml"
kensaku fix --path ".github/workflows/*.yml"
kensaku check --root /path/to/project
```

### help command

```shell
kensaku -h
Usage: node --experimental-strip-types ./src/cli.ts <check|fix> [options]

Options:
  -v, --version       Show CLI version
  --path <glob>       Workflow glob to scan
  --root <dir>        Root directory to scan
  --repo <owner/name> Reserved for future use
  --major-only        Only update major tags like v4 (default)
  --no-major-only     Allow non-major refs such as v4.2.1
```

For local development:

```shell
npm run build
node ./dist/cli.js check
```

## Behavior

- Detects `owner/repo@ref` entries such as `actions/checkout@v4`
- Ignores `docker://...`, `./...`, and actions with a subpath such as `owner/repo/path@ref`
- If an action is already pinned like `@sha # v4`, it uses the comment as the source ref for refreshes
- SHA pins without a comment such as `@sha` are skipped because there is no ref to resolve
- `--major-only` is enabled by default, so only major tags like `v4` are updated automatically

### Exit codes

- `check` prints proposed changes without editing files. It exits with code 1 when updates are available and 0 when none are needed.
- `fix` writes updates to workflow files and exits with code 0 when successful.
- Either command exits with code 2 if an error occurs.

### check command

```shell
kensaku check

.github/workflows/ci.yml:17
  action: actions/checkout
  target: v5
  current: v5
  latest: 93cb6efe18208431cddfb8368fd83d5badbf9bfd
  replace: uses: actions/checkout@v5
  with:    uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5

.github/workflows/ci.yml:51
  action: oven-sh/setup-bun
  target: v2
  current: v2
  latest: 0c5077e51419868618aeaa5fe8019c62421857d6
  replace: uses: oven-sh/setup-bun@v2
  with:    uses: oven-sh/setup-bun@0c5077e51419868618aeaa5fe8019c62421857d6 # v2
```

### fix command

`before`

```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@v5
    with:
      fetch-depth: 0

  - name: Setup Bun
    uses: oven-sh/setup-bun@v2
    with:
      bun-version: latest
```

```shell
kensaku fix
```

`after`

```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@93cb6efe18208431cddfb8368fd83d5badbf9bfd # v5
    with:
      fetch-depth: 0

  - name: Setup Bun
    uses: oven-sh/setup-bun@0c5077e51419868618aeaa5fe8019c62421857d6 # v2
    with:
      bun-version: latest
```

## Authentication

GitHub API resolution uses `GITHUB_TOKEN` or `GH_TOKEN` when available. It can run without a token, but you are more likely to hit rate limits.
