# Changelog

All notable changes to belli are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Django 6.1.4 project `belli`, managed with uv: dependencies in `pyproject.toml`, exact versions locked in `uv.lock`.
- Python 3.14 pinned in `.python-version` and required by `pyproject.toml` (`requires-python = ">=3.14"`), so every environment, production included, runs the same Python.
- `.gitignore` keeping the virtualenv, bytecode caches, the local SQLite database, `.env` secrets and collected static files out of git.
- Pre-commit hook in `.githooks/pre-commit` that stops a commit staging notable files (dependencies, Python version, settings, models, migrations) without `CHANGELOG.md`. Enable it once per clone with `git config core.hooksPath .githooks`.
- `django-environ` dependency, which loads settings from environment variables and a local `.env` file.
- `.env.example` listing the environment variables belli needs (`DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS`), without values.

### Changed
- `belli/settings.py` reads `SECRET_KEY`, `DEBUG` and `ALLOWED_HOSTS` from the environment, so each environment supplies its own values and none are committed. `DEBUG` defaults to `False`, and a missing `DJANGO_SECRET_KEY` stops Django from starting.

### Security
- Removed the committed `django-insecure` development `SECRET_KEY`. It remains in git history, so it must never be used in any environment.
