# Development workflow

## Branches

- `main`: released and ready to deploy. Production runs whichever commit of `main` was deployed last, which may be behind `main`.
- `develop`: changes collected for the next release.
- `feature/<short-name>`: one change, branched off `develop`.
- `hotfix/<short-name>`: an urgent production fix, branched off `main`.

Normal change: `feature/<name>` → `develop` → `main`.

Urgent fix: `hotfix/<name>` → `main`, then merge `main` → `develop` so the two don't drift apart.

## Terms

- **Release**: merging `develop` into `main`.
- **Deploy**: putting `main` on the production server (see `deployment/README.md`). Releasing does not deploy; several releases can go out in one deploy.

## Merging

All merges happen on GitHub, through pull requests, as merge commits (no squash or rebase). A GitHub ruleset on `main` and `develop` requires pull requests, allows only merge commits, and blocks force pushes and deletion.

Merges done on GitHub don't run the local hooks. That gap is accepted for this solo repo.

## Git hooks

The hooks live in `.githooks/`. Turn them on once per clone:

```bash
git config core.hooksPath .githooks
```

- `pre-commit`: `ruff check` and `ruff format --check`.
- `pre-push` (every branch): `manage.py check`, `manage.py makemigrations --check --dry-run` and `manage.py test`. It fills in dummy `SECRET_KEY` and `ALLOWED_HOSTS` values when they aren't set.

Fix formatting with `uv run ruff format .`. Skip a hook once with `--no-verify`, sparingly.
