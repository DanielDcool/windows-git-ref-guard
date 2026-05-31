# Demo Repository

The demo repository is separate from this tool repository:

<https://github.com/DanielDcool/windows-git-ref-guard-test>

It intentionally contains a branch name that Windows cannot store as a local ref:

```text
feature/windows-invalid-ref-test-<div>
```

Use it only to reproduce the failure and verify the guard.

This tool repository must stay clean so Windows users can clone it normally.

## Windows Reproduction

After the invalid branch exists, a normal clone or fetch on Windows may fail.

To recover without a successful clone, download the exe from this repository's Releases page and run:

```bat
mkdir windows-git-ref-guard-test
cd windows-git-ref-guard-test
git init
git remote add origin git@github.com:DanielDcool/windows-git-ref-guard-test.git
windows-git-ref-guard.exe --apply --fetch
git checkout main
```
