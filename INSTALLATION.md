# Install the Windows x64 preview

The [Windows x64 preview](https://github.com/Nezarkh007/BeastyRecon/releases/tag/v0.6.0-dev) is available for private testing. Public redistribution is pending review. There is no Linux download for this version.

1. Sign in with repository access and open the [Windows x64 preview](https://github.com/Nezarkh007/BeastyRecon/releases/tag/v0.6.0-dev).
2. Download `BeastyRecon-0.6.0-dev-Windows-x64-r2.zip` and its `.sha256` file into the same folder. The automatic GitHub source archives contain the showcase files only.
3. Open PowerShell in the download folder and run the check below. Stop if it fails.

```powershell
$zip = 'BeastyRecon-0.6.0-dev-Windows-x64-r2.zip'
$expected = ((Get-Content "$zip.sha256" -Raw) -split '\s+')[0]
if ((Get-FileHash $zip -Algorithm SHA256).Hash -ne $expected) { throw 'Checksum mismatch' }
```

The published ZIP has SHA-256 `f8fd68b6eb50946924bb9abcb2df88c3c3c779ee388aa80d2d07d4c23bd93fbf`.

## Launch

Choose **Extract All** in File Explorer. Keep the entire folder together. For a quick trial, open `BeastyRecon\BeastyRecon.exe` from a writable location. The app uses its working directory for data, so changing folders can make an existing project appear missing.

For a separate workspace, open PowerShell 7 in the extracted folder containing `LICENSE` and run this once.

```powershell
$cli = (Resolve-Path '.\BeastyRecon\_internal\bin\beastyrecon-dev.exe').Path
$app = (Resolve-Path '.\BeastyRecon\BeastyRecon.exe').Path
$lab = New-Item -ItemType Directory -Path (Join-Path $HOME ("BeastyLab-" + [guid]::NewGuid()))
Set-Location $lab.FullName
& $cli doctor
$lab.FullName
& $app
```

Save the printed workspace path. To reopen the same projects, start the executable from that directory or set a Windows shortcut’s **Start in** field to that path. Back up the entire workspace, including `.beastyrecon` and `midnight.ini`, before upgrading. Use synthetic data for this preview.

Windows 11 x64 has been exercised locally. Clean-machine testing, accessibility checks and third-party redistribution review remain open. Debian 13 testing under WSL2 does not establish standalone Linux compatibility.

[User manual](USER_MANUAL.md) · [Preview notes](RELEASE_NOTES.md) · [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
