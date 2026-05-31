# Windows Git Ref Guard

[![CI](https://github.com/DanielDcool/windows-git-ref-guard/actions/workflows/test.yml/badge.svg)](https://github.com/DanielDcool/windows-git-ref-guard/actions/workflows/test.yml)
[![Release](https://img.shields.io/github/v/release/DanielDcool/windows-git-ref-guard?display_name=tag)](https://github.com/DanielDcool/windows-git-ref-guard/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Fix `git fetch` / SourceTree pull failures on Windows when a remote branch name contains characters that Windows cannot store as a local ref file.

## The Problem

Git branch names can legally contain characters such as `<` and `>`.

Windows file names cannot contain:

```text
< > : " \ | ? *
```

When Git for Windows fetches a remote branch, it stores the remote-tracking ref under `.git/refs/remotes/...`. If a remote branch contains one of those characters, Windows cannot create the ref file and fetch fails.

Example error:

```text
error: cannot lock ref 'refs/remotes/origin/feature/windows-invalid-ref-test-<div>':
Unable to create '.git/refs/remotes/origin/feature/windows-invalid-ref-test-<div>.lock':
Invalid argument
```

## What This Tool Does

`windows-git-ref-guard` scans the remote branch list and adds local-only negative fetch refspecs for Windows-incompatible branch names.

It changes only the current repository's local `.git/config`.

It does not:

- rename remote branches
- delete remote branches
- modify source files
- change repository history

## Quick Start

Download `windows-git-ref-guard.exe` from [Releases](https://github.com/DanielDcool/windows-git-ref-guard/releases), put it anywhere, then run it from the affected repository:

```bat
cd path\to\your\repo
windows-git-ref-guard.exe --apply --fetch
```

If you are running from source:

```bat
python -m pip install .
cd path\to\your\repo
windows-git-ref-guard --apply --fetch
```

## Dry Run

Preview what would be added to `.git/config`:

```bat
windows-git-ref-guard.exe
```

Example output:

```text
Windows-incompatible remote branches:
  - feature/windows-invalid-ref-test-<div>

Fetch refspec updates (dry-run):
  git config --add remote.origin.fetch ^refs/heads/feature/windows-invalid-ref-test-<div>

Run again with --apply to write these local-only guard rules.
```

## SourceTree

Run the tool once in the repository directory:

```bat
windows-git-ref-guard.exe --apply --fetch
```

SourceTree uses the same local `.git/config`, so later SourceTree pull/fetch operations will skip the incompatible remote branch.

See [docs/sourcetree.md](docs/sourcetree.md) for Custom Action setup.

## Demo Repository

A separate repository is used to reproduce the Windows failure:

[DanielDcool/windows-git-ref-guard-test](https://github.com/DanielDcool/windows-git-ref-guard-test)

This tool repository intentionally does not contain Windows-incompatible branch names, so Windows users can clone it normally.

## How It Works

For a bad remote branch:

```text
refs/heads/feature/windows-invalid-ref-test-<div>
```

the tool adds a negative refspec:

```text
^refs/heads/feature/windows-invalid-ref-test-<div>
```

Git then ignores that branch during fetch, while continuing to fetch normal branches.

## Requirements

- Windows 10/11
- Git for Windows available in `PATH`
- For source usage: Python 3.10+

## Troubleshooting

If you see:

```text
git executable was not found. Install Git for Windows or add git.exe to PATH.
```

install [Git for Windows](https://git-scm.com/download/win), then reopen your terminal.

If your remote is not named `origin`:

```bat
windows-git-ref-guard.exe --remote upstream --apply --fetch
```

## If Clone Itself Fails

If the repository cannot be cloned because the bad branch already exists, download the exe first, then create the local repository manually:

```bat
mkdir affected-repo
cd affected-repo
git init
git remote add origin git@github.com:owner/affected-repo.git
windows-git-ref-guard.exe --apply --fetch
git checkout main
```

If the default branch is not `main`, replace `main` with your repository's default branch.

## Chinese Documentation

中文说明见 [README.zh-CN.md](README.zh-CN.md).
