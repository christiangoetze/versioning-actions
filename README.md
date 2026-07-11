# versioning-actions

Two small composite actions for GitHub-Actions-compatible CI: derive a project's
next semantic version from **git tags + conventional commits**, and push the
release tag once the build has passed. Git tags are the version's single source
of truth — no version file is read, bumped, or committed back.

- **`calc-next-version`** — outputs `tag` (e.g. `v1.4.2`) and `version`
  (`1.4.2`), computed from the last `v*` tag and the commit messages since it.
- **`push-release-tag`** — tags `HEAD` (if not already tagged) and pushes the
  tag. Idempotent.

## Bump rules

Conventional commits since the last `v*` tag: `!` / `BREAKING CHANGE` → major,
`feat:` → minor, anything else → patch. A commit that already carries a `v*`
tag reuses it, so re-runs never double-bump.

## Usage

```yaml
on:
  push:
    branches: ['**']   # REQUIRED: the tag push below must not retrigger the build

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # REQUIRED: full history + tags for the version calc

      - name: Compute next version
        id: version
        uses: christiangoetze/versioning-actions/calc-next-version@v1

      # ... lint / test / build — inject ${{ steps.version.outputs.version }}
      #     wherever the build needs it ...

      # Only after everything passed — failed builds never consume a number:
      - name: Push release tag
        if: github.ref == 'refs/heads/main'
        uses: christiangoetze/versioning-actions/push-release-tag@v1
        with:
          tag: ${{ steps.version.outputs.tag }}
```

On runners that resolve short action references against a different default
host, reference the actions by full URL instead:
`https://github.com/christiangoetze/versioning-actions/<action>@v1`.

## Releasing this repo

Consumers pin `@v1` (moving major tag). Changes get an immutable `v1.x.y` tag
plus a re-pointed `v1`. Breaking interface changes get a new major (`v2`),
never a moved `v1`.
