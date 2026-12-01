# Contributing to Korgi

Thank you for your interest in contributing to Korgi!

## Repositories

- [`korgisi/korgi`](https://github.com/korgisi/korgi) — self-hosted Python 3.12 server (`uv`, FastAPI, Pydantic AI, Postgres/Alembic)
- [`korgisi/push-relay`](https://github.com/korgisi/push-relay) — stateless APNs push relay (`uv`, FastAPI)
- [`korgisi/website`](https://github.com/korgisi/website) — static Astro site (`npm`, Biome)

Each repository has a `README.md` and `AGENTS.md` describing its local setup, architecture conventions, and test commands — please read them before making larger changes.

## Before Opening a PR

1. **Discuss larger changes first** by opening an issue so we can align on design and scope.
2. **Keep PRs focused**: one logical change per PR.
3. **Follow the repo's toolchain & conventions**:
   - Python repos (`korgi`, `push-relay`): use `uv` (not bare `pip`/`python`), format with Ruff, and write tests using stdlib `unittest`.
   - `korgi` schema changes: edit `src/db/models.py`, generate a new Alembic migration (`uv run alembic revision --autogenerate -m "..."`), and verify `uv run alembic upgrade head && uv run alembic check`. Never edit a shipped migration.
   - `korgi` agent loop/tool changes: include deterministic scenarios in `evals/scenarios/`.
   - `website`: format/lint with Biome (`biome.json`) and verify `npm run typecheck && npm test`.
4. **Run checks locally** before pushing:
   - Tests pass (`unittest` / `npm test`)
   - Semgrep architecture checks pass where configured
   - No secrets, `.env` files, or local database dumps are committed

## Pull Request Process

- Fill out the pull request template with a clear summary and how you tested the change.
- All CI checks must pass before merging.
- By contributing, you agree that your contributions will be licensed under the repository's [MIT License](LICENSE).
