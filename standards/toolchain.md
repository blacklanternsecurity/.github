# Toolchain

Repositories do not pick their own formatter, package manager, or test runner.

Bump a pin deliberately, in a commit that also fixes what the new version breaks.

## Python

| Concern | Tool |
|---|---|
| Package manager | [uv](https://docs.astral.sh/uv/) |
| Lint and format | [ruff](https://docs.astral.sh/ruff/) |
| Tests | [pytest](https://docs.pytest.org/) with pytest-asyncio |
| Versions | 3.11 through 3.15 |

- `requires-python = ">=3.11.5"`. Python 3.10 reached end of life on 2026-10-01, and patched releases of some dependencies no longer support it (dnspython 2.9 needs 3.11; soupsieve 3.0.2 and later need 3.11.5). A lower floor makes the lock keep the vulnerable release for those interpreters. A repository still allowing 3.10 raises its floor in its next pull request into `dev` that touches dependencies.
- The versions row is every released CPython minor at or above the floor. Update it when a new minor is released. From release-workflows 1.6.0, the shared `python-tests` workflow derives its matrix the same way (each released minor whose newest patch satisfies `requires-python`). Earlier releases test the bare minor, which reads 3.11 as 3.11.0, so a caller on the `>=3.11.5` floor gets no 3.11 job until it moves to 1.6.0.
- Pin `ruff` with `==`, never `>=`. A floor lets a new release change formatting with no commit to review.
- ruff only. No black, no isort, no flake8.
- Install pre-commit hooks: `uv sync --group dev && uv run pre-commit install`.
- The ruff version in `pyproject.toml` and the revision in `.pre-commit-config.yaml` must match, or the hook and CI disagree.

```bash
ruff check
ruff format --check
```

## Rust

| Concern | Tool |
|---|---|
| Toolchain | pinned in `rust-toolchain.toml` |
| Linter | clippy, warnings denied |
| Formatter | rustfmt |
| Edition | 2024 |

Pin the channel to an exact version, with `clippy` and `rustfmt` as components. A pin keeps a new clippy lint from breaking every open dependency update at once.

```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
```

## Anything else

Document it in the repository's `AGENTS.md`. Exact version, one line on why.
