# belli

A Django 6.1 application on Python 3.14, managed with uv. It will be deployed to production
soon: the host and the production database are not chosen yet.

## How we work

- The user is learning Django. Teach, don't do: explain each step and what every command does,
  and let the user run the commands and write the code. Only run commands that change files, or
  edit application code, when the user asks you to.
- Go one stage at a time and wait for the user to report back before moving on.
- Build with production in mind from the start: secrets and environment-specific settings come
  from environment variables, never from committed files.

## Commands

- Run everything through uv: `uv run python manage.py <command>`. Never `pip`, never activate the
  virtualenv.
- Add a package with `uv add <package>`. Commit `pyproject.toml` and `uv.lock` together.

## Changelog

`CHANGELOG.md` follows Keep a Changelog. After a notable change, update it with the `/changelog`
skill, and commit it in the same commit as the change it describes.
