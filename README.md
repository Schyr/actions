# Schyr — shared Actions

**Schyr** is pronounced *sheer* (/ʃɪər/), rhymes with *clear*. Like sheer fabric, you can see straight through it.

This repo holds reusable workflows and composite actions so every Schyr repository gets the same checks. Community templates (issue/PR, Code of Conduct, Security, Governance) stay in [Schyr/.github](https://github.com/Schyr/.github). This repo is the *logic* layer; `.github` is the *templates* layer.

## Reusable workflows (caller pattern)

Callers keep a thin `.github/workflows/<name>.yml` that `uses` one of these. Job names (`ci`, `dco`, `license`) become the required status-check contexts.

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  ci:
    uses: Schyr/actions/.github/workflows/reusable-ci-rust.yml@main
```

> Pin to a commit SHA once this repo is stable. `@main` is fine while the API settles.

Available reusables:

| File | Job | What it runs |
|---|---|---|
| `reusable-ci-rust.yml` | `ci` | fmt, clippy `-D warnings`, test |
| `reusable-dco.yml` | `dco` | Signed-off-by on every PR commit |
| `reusable-license.yml` | `license` | License-file check (see below) |
| `reusable-sync-labels.yml` | `labels` | Creates missing standard labels |

## Composite actions

You can also call the composites directly and keep the full workflow in the caller (this preserves the `ci` / `dco` check names exactly as they are today in `schyr`):

- `setup-rust` — Rust toolchain. `uses: Schyr/actions/setup-rust@main`
- `dco-check` — DCO script. Caller must `actions/checkout@v7` with `fetch-depth: 0` first.
- `license-check` — License check. Inputs: `licenses` (default `LICENSE-MIT,LICENSE-APACHE`), `check-cargo` (default `true`).
- `sync-labels` — Label sync. Reads [`labels.yml`](labels.yml).

## Labels

[`labels.yml`](labels.yml) is the source of truth (bug, enhancement, documentation, rfc, good first issue, help wanted, question, duplicate, invalid, wontfix, dependencies, github_actions, accessibility, `area:compiler`, `area:targets`, `area:tooling`, `area:docs`).

`sync-labels` creates any that are missing in the caller repo and never deletes custom labels. Run it on a schedule, on `push` to `main`, or manually via `workflow_dispatch` in the caller.

## License check (split-aware)

The check only verifies files exist and `Cargo.toml` declares a license. The split itself lives in each repo:

- `schyr` (MPL-2.0 toolchain, MIT OR Apache-2.0 `std/`): call with `licenses: LICENSE-MPL-2.0,LICENSE-MIT,LICENSE-APACHE`.
- `actions`, `rfcs`, `Schyr.github.io` (MIT OR Apache-2.0 only): call with the defaults.

For the split repos, license files must also be per-crate — see `schyr/LICENSE` and `docs/LICENSE-FAQ.md`.

## Adding a new check

1. Add a composite action in a new folder at the repo root (`<name>/action.yml`), or a reusable workflow in `.github/workflows/reusable-<name>.yml`.
2. Add a caller example to this README.
3. Add the caller workflow to each repo that needs it, in a feature branch via `wtp` (never directly on `main`).

## License

MIT OR Apache-2.0 — site copy and workflow code only, no toolchain code.
