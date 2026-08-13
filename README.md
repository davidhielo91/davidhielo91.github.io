# CID Fetcher launcher

GitHub Pages launcher for CID Fetcher Office Installer Online.

```powershell
irm https://davidhielo91.github.io/cid|iex
```

The launcher requests administrator privileges, downloads the installer engine from immutable tag `v1.0.1`, verifies its pinned SHA-256, and runs it in memory.

## Publication

Publish `cid-fetcher-office-installer` and create immutable tag `v1.0.1` first. The launcher intentionally fails until that tagged engine exists.

1. Create public repository `davidhielo91.github.io` under account `davidhielo91`.
2. Upload this directory at repository root.
3. In **Settings > Pages**, select **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait for Pages deployment to finish.
5. Open `https://davidhielo91.github.io/cid` and confirm PowerShell source is displayed.
6. Test the command above in Windows PowerShell 5.1.

Do not change engine content after creating tag `v1.0.1`. A changed engine must use a new release tag and updated pinned hash.
