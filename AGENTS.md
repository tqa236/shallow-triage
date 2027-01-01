# shallow-triage

Shared rules for this machine apply in full: `../development-standard/STANDARD.md` and
`../development-standard/SECURITY.md`.

Common Python tooling for building issue triage pages for a repository's backlog (`pyproject.toml`,
entry point `shallow-triage`).

Stage: beta.

## Commands

- Run tests: `uv run pytest`
- Lint and format check: `uv run ruff check . && uv run ruff format --check .`
- Repo review check: `uv run python -m sp_repo_review .`
