# Development setup

You need Git and Python 3.11. Run these from the repository root in PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install pre-commit==4.7.0
.venv\Scripts\pre-commit install
```

The hooks now run on every commit. To run them on every file:

```powershell
.venv\Scripts\pre-commit run --all-files
```

## What the hooks check

| Hook | What it stops |
| --- | --- |
| Whitespace, line ending, YAML and JSON checks | Noisy diffs and broken config files |
| `check-added-large-files` | Files over 1 MB, such as log dumps |
| `no-commit-to-branch` | Direct commits to `main` |
| `gitleaks` | Staged changes that look like secrets |
| `actionlint` | Mistakes in GitHub Actions workflows |
| `markdownlint-cli2` | Inconsistent Markdown |
| `conventional-pre-commit` | Commit messages without a type such as `feat:` |

Secret scanning matches known patterns, so it can miss a secret. If one is ever pushed, revoke it first, then clean up the history.
