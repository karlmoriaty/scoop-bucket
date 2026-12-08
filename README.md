# scoop-bucket

Scoop manifests for [cmd_op](https://github.com/karlmoriaty/office-command-operate) —
the Office suite built for AI agents: create, read, and edit Word, Excel, and
PowerPoint from one self-contained binary.

```powershell
scoop bucket add cmd_op https://github.com/karlmoriaty/scoop-bucket
scoop install cmd_op
```

Update with:

```powershell
scoop update cmd_op
```

The manifest is kept current by `checkver`/`autoupdate`, so new releases are
picked up automatically.
