# BeastyRecon — Installation and platform status

**v0.6.0 Development Preview (engineering version 0.6.0-dev)**

This documentation-only preview does not include an approved public executable or installer. No V1.0 release is approved. GitHub-generated source archives of the showcase contain documentation and examples, not the application implementation. Do not use older development archives. Check the release notes and SHA-256 manifest before installing any future package.

| Platform | Engineering evidence | Public package |
|---|---|---|
| Windows 11 x64 | Desktop and CLI exercised locally | Withheld |
| Debian 13 x86-64 | CLI and Qt desktop exercised under WSL2 with WSLg | Withheld |
| Ubuntu, Kali, Parrot, Windows 10, ARM64 | Separate compatibility checks required | None |

For a future authorized release use the entire folder for your OS and architecture. Verify the package checksum against the separately published manifest using Get-FileHash on Windows or sha256sum on Linux. A checksum detects changes and does not by itself authenticate a publisher. Keep project databases in a private writable workspace outside the application directory. Back up the entire workspace before upgrades.

The [manual](USER_MANUAL.md) describes the preview. The Windows PowerShell examples assume the executable path has been supplied. Linux users can use the same CLI arguments with a local executable and UTF-8 files.

## Before executable distribution

Third-party redistribution compliance, final clean-installation checks, accessibility verification and final package validation remain pending. WSL2 testing does not establish native Linux or cross-distribution compatibility.

## Explore the preview

Read the [user manual](USER_MANUAL.md), [release notes](RELEASE_NOTES.md) and [license](LICENSE). Synthetic datasets in `testdata/` can be inspected without installing the application.