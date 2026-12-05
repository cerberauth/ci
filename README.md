# CerberAuth CI/CD

Shared GitHub Actions workflows and composite actions for CerberAuth projects.

## Actions

### `actions/codeql`

Runs CodeQL static analysis for a given language.

### `actions/go-build-test`

Lints, builds, tests, and uploads coverage for a Go project.

### `actions/node-build-test`

Sets up Node.js, installs dependencies, then runs `format:check`, `lint` and
`ci-test`. Optional `coverage-command` and `codecov` / `codecov-token` inputs
add a coverage step and Codecov upload.

### `actions/releaser`

Publishes a Go project via GoReleaser with Docker Hub, GHCR, Snapcraft, and Chocolatey.

## Reusable Workflows

### `golang-codeql.yml`

Runs CodeQL analysis for Go projects (analyzes both `go` and `actions` languages).

### Rust

- `rust-ci.yml` — `rustfmt`, `clippy` (all features and no default features),
  `cargo test`, and `cargo-deny` + `cargo-audit`. Inputs: `all-features`,
  `clippy-no-default-features`, `run-tests` (disable when the project needs
  services and runs its own test job), `supply-chain`. The calling job must
  grant `checks: write` and `issues: write` for the audit.
- `rust-codeql.yml` — CodeQL for `rust` and `actions`.
- `rust-publish-crates.yml` — `cargo publish` for the `packages` input (one
  per line, dependencies first). Secret: `cargo-registry-token`.

### Docker

- `docker-publish.yml` — multi-platform image build: each platform is built
  and pushed by digest, then merged into one manifest per image and tag.
  Inputs: `images` (required, one per line), `platforms`, `context`, `file`,
  `tags`. Secrets: `dockerhub-username`, `dockerhub-token` (Docker Hub login is
  skipped when empty). The caller needs `packages: write`; GHCR login uses
  `GITHUB_TOKEN`.

### JavaScript / TypeScript actions

`vulnapi-action`, `jwtop-action` and `stubidp-action` share these:

- `action-ci.yml` — format check, lint, tests, coverage (`test-typescript` job).
  The caller keeps only its action-specific integration job.
- `action-check-dist.yml` — rebuilds `dist/` and fails if it is stale.
- `action-linter.yml` — super-linter run.
- `typescript-codeql.yml` — CodeQL for `typescript` and `actions`. `config-file`
  defaults to `.github/codeql/typescript-config.yml` in this repo, so consumers
  no longer need their own copy.
- `licensed.yml` — Licensed cache check / update.
- `action-release.yml` — on `release: published`, syncs the major-version tag
  (`v1`) and `releases/v1` branch.

To install `@cerberauth` packages from GitHub Packages, add this `.npmrc` and
grant `packages: read`:

```ini
@cerberauth:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
```

## License

[MIT](./LICENSE)
