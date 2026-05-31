# SourceTree Setup

SourceTree does not need a special plugin for this problem.

Run the guard once from the affected repository:

```bat
windows-git-ref-guard.exe --apply --fetch
```

The tool updates the repository's local `.git/config`. SourceTree uses that same configuration for future fetch and pull operations.

## Custom Action

You can add a SourceTree Custom Action:

- Menu Caption: `Windows Git Ref Guard`
- Script to run: full path to `windows-git-ref-guard.exe`
- Parameters: `--apply --fetch`

Run the action from the affected repository tab.

