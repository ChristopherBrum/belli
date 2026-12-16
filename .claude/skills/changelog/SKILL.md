---
name: changelog
description: Update belli's CHANGELOG.md with the notable changes made since it was last updated, in Keep a Changelog format. Use when asked to update, write or catch up the changelog, after finishing a notable change (a new feature, dependency, setting, migration or deploy change), and before a commit that should include a changelog entry.
---

# Update CHANGELOG.md

Record what changed since the changelog was last updated, under `## [Unreleased]`, in the
[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) format.

## 1. Find what changed

The changelog is updated in the same commit as the work it describes, so the last commit that
touched it marks where the record stops.

```bash
base=$(git log -1 --format=%H -- CHANGELOG.md)
git log --reverse --stat --format='%h %s%n%b' ${base:+$base..}HEAD
git status --short
```

If `base` is empty, the changelog has never been committed: cover the whole history. Also
cover uncommitted changes (`git diff HEAD`): they are usually the change about to be committed.
Read the actual diffs for anything a commit message leaves unclear. Never guess from a file name.

## 2. Keep only notable changes

Notable: anything a user, a deploy or another developer would notice. New or changed features,
models and migrations, URLs, dependencies added, removed or upgraded (`pyproject.toml`), the Python
version, settings and environment variables, deploy and infrastructure files, security fixes.

Not notable: formatting, typos, comments, refactors with no change in behaviour, test-only
changes, edits to `CHANGELOG.md`, `CLAUDE.md` or `.claude/` themselves.

## 3. Write the entries

- If `CHANGELOG.md` is empty or missing, start it with:

  ```markdown
  # Changelog

  All notable changes to belli are documented here.
  Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

  ## [Unreleased]
  ```

- Put each entry under `## [Unreleased]`, in a `### Added`, `### Changed`, `### Deprecated`,
  `### Removed`, `### Fixed` or `### Security` group, in that order. Create a group only when it
  has an entry.
- One line per change, in plain language, saying what changed and why it matters. Name files,
  settings and packages in backticks. Example: `- Settings read SECRET_KEY and DEBUG from the
  environment, so production secrets stay out of git.`
- Merge with what is already under `[Unreleased]`: never duplicate an entry; reword an existing
  one if a later change altered it.
- Never edit released sections (`## [x.y.z] - date`).

## 4. Finish

Show the user the entries you added or changed, and say which changes you left out as not
notable. Do not commit: the user commits the changelog together with the change it describes.
