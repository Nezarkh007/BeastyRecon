
<p align="center">
  <img src="MidnightWolf.png" width="150" alt="BeastyRecon Logo">
</p>

<h1 align="center">BeastyRecon</h1>

<p align="center">
  <strong>Hunt Smarter. See Deeper.</strong>
</p>

<p align="center">
  Offline Asset Intelligence & Historical Analysis
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.6.0--dev-2563EB?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Development_Preview-D4AF37?style=for-the-badge">
  <img src="https://img.shields.io/badge/License-Proprietary-991B1B?style=for-the-badge">
  <img src="https://img.shields.io/badge/Architecture-Offline-15803D?style=for-the-badge">
</p>

---

## What is BeastyRecon?

**Collect with your favorite recon tools. Organize and understand the results with BeastyRecon.**

BeastyRecon is an offline URL inventory and historical analysis application for authorized bug bounty hunters and cybersecurity researchers. It turns raw URL files into a clean, searchable research database and shows what changed between reconnaissance sessions.

> **v0.6.0-dev** · The [Windows x64 preview](https://github.com/Nezarkh007/BeastyRecon/releases/tag/v0.6.0-dev) is available for private testing. Public redistribution is pending review. [Installation guide](INSTALLATION.md)

![BeastyRecon dashboard](Overview.png)

## Why use it?

Imagine collecting thousands of URLs every week with waybackurls, GAU, Katana or Burp Suite. You end up with duplicate URLs, scattered files and no simple way to know what is new.

| Without BeastyRecon | With BeastyRecon |
|---|---|
| Scattered URL files | One searchable inventory per project |
| Repeated URLs | Normalized, deduplicated records |
| Manual file comparisons | Historical snapshot comparisons |
| Unclear origin of findings | Source file and row information |
| Manual reporting | Structured reports and exports |

## How it works

```mermaid
flowchart TD
    A[External recon tools] --> B[Local URL files]
    B --> C[BeastyRecon import]
    C --> D[Validate, normalize and check scope]
    D --> E[Local URL inventory]
    D --> F[Historical snapshots]
    F --> G[Compare sessions]
    E --> H[Reports and exports]
    G --> H
```

### 1. Create a project

Create a project for an authorized hostname, such as `example.org`. Each project has its own exact-host scope; subdomains require separate projects.

![Projects](Projects.png)

### 2. Collect and import your URLs

Use your existing tools to collect data and save it as TXT, CSV, JSON or JSONL. Import the file into BeastyRecon. It validates records, normalizes URLs, rejects out-of-scope entries and removes duplicates from the cumulative inventory.

For example, these three entries become one normalized URL:

```text
https://EXAMPLE.org:443/docs#top
https://example.org/docs
https://example.org/docs#intro
```

Result: `https://example.org/docs`.

![Imports](Imports.png)

### 3. Explore your inventory

Search and filter URLs, inspect their first source and observation history, and export matching records. You can also paste individual URLs without creating a historical snapshot.

![Inventory](Inventory.png)

### 4. Compare reconnaissance sessions

Every successful dataset import creates a snapshot. Compare an earlier snapshot with a later one to see what changed.

**Illustrative example**

| First session | Second session |
|---|---|
| /login | /login |
| /products | /products |
| /old-docs | /new-docs |
| — | /api/v2/status |

Results:

- **Added:** /new-docs and /api/v2/status
- **Missing:** /old-docs
- **Unchanged:** /login and /products (assuming equal occurrence counts)
- **Changed:** URLs whose occurrence counts differ between datasets

Missing does not mean deleted from the live website; it means absent from the later dataset. Newly observed does not necessarily mean newly created.

![History](History.png)

### 5. Analyze and export

Review source coverage, dataset quality, URL paths and parameter names. The CLI also supports historical parameter-name comparisons by path. Export reports in HTML, CSV, JSON or JSONL, or export filtered inventory as JSONL.

![Reports](Reports.png)

## Main features

- Isolated projects with exact-host scope enforcement.
- URL validation, normalization and deduplication.
- Searchable cumulative inventory and source provenance.
- Historical snapshots and comparisons.
- Import progress, cancellation and interrupted-import recovery.
- Offline reports and filtered inventory exports.
- Desktop GUI and independent CLI.
- Local SQLite storage, no mandatory account or cloud service.

## What BeastyRecon does not do

BeastyRecon does not crawl websites, collect URLs from the internet, check live availability, scan for vulnerabilities or exploit targets. It complements your existing reconnaissance tools rather than replacing them.

## Getting started

![Welcome](Welcome.png)

Download `BeastyRecon-0.6.0-dev-Windows-x64-r2.zip` from the [Windows x64 preview](https://github.com/Nezarkh007/BeastyRecon/releases/tag/v0.6.0-dev), verify its checksum and extract the entire archive. Open `BeastyRecon\BeastyRecon.exe` and try the synthetic demo. Keep the `_internal` folder beside the executable. See the [installation guide](INSTALLATION.md) to keep project data separate from the app and the [manual](USER_MANUAL.md) for a walkthrough.

## Technical Architecture

```mermaid
flowchart LR
    U[Researcher] --> GUI[Python / Qt Desktop]
    U --> CLI[Go CLI]
    GUI --> CLI
    GUI -->|Read-only SQL| DB[(SQLite)]
    CLI --> DB
    CLI --> R[Reports and Exports]
```

| Component | Technology |
|---|---|
| Core Engine | Go |
| Desktop Application | Python |
| GUI Framework | PySide6 / Qt |
| Database | SQLite |
| Desktop Packaging | PyInstaller |
| Report Formats | HTML, CSV, JSON, JSONL |
| Communication | Local process execution |

## Performance

The following measurements were recorded during internal development testing of version 0.6.0-dev.

| Benchmark | Result |
|---|---:|
| Import of 100,000 distinct URLs | 3.67 seconds |
| Import throughput | Approximately 27,250 URLs/s |
| Peak import working set | 20.79 MiB |
| Previous report peak memory | 57.30 MiB |
| Optimized report peak memory | 33.96 MiB |
| Report memory reduction | 40.7% |
| Go statement coverage | 80.3% |

**Test environment**

- Intel Core i7-10850H
- 16 GB RAM
- Windows 11

These are internal measurements, not independent benchmarks or guaranteed performance figures. The optimized report export used less memory but took longer in the measured comparison.

## Platform Compatibility

| Platform | Verification Status |
|---|---|
| Windows 11 x64 | Internal execution tests passed |
| Debian 13 x86-64 under WSL2 | Internal execution tests passed |
| Windows 10 | Not verified |
| Ubuntu | Not verified |
| Kali Linux | Not verified |
| Parrot OS | Not verified |
| ARM64 | Not verified |

Final clean-installation and distribution verification remain pending.

## CLI quick example

Open PowerShell 7 in the extracted folder that contains `LICENSE` and the `BeastyRecon` directory. This example creates a fresh private workspace for two synthetic datasets.

```powershell
$cli = (Resolve-Path '.\BeastyRecon\_internal\bin\beastyrecon-dev.exe').Path
$app = (Resolve-Path '.\BeastyRecon\BeastyRecon.exe').Path
$lab = New-Item -ItemType Directory -Path (Join-Path $HOME ("BeastyLab-" + [guid]::NewGuid()))
Set-Location $lab.FullName
& $cli doctor
'https://example.org/old','https://example.org/shared' | Set-Content baseline.txt
'https://example.org/new','https://example.org/shared' | Set-Content update.txt
& $cli project create lab example.org
& $cli import lab baseline.txt
& $cli import lab update.txt
& $cli snapshot diff lab 1 2
& $cli report export lab html > summary.html
```

The comparison should show `/old` as absent and `/new` as added. Open `summary.html` to read the report. Run `& $app` from this same session to explore project `lab` in the desktop app.

## Privacy and responsible use

All URL processing is local; imported URLs are not contacted. Databases, source paths, query strings and exports are stored in plaintext. Remove secrets before importing or sharing and protect your workspace. Only process data you are authorized to use, subject to the license.

## Documentation

- [User manual](USER_MANUAL.md)
- [Installation](INSTALLATION.md)
- [Changelog](CHANGELOG.md)
- [0.6.0-dev preview notes](RELEASE_NOTES.md)
- [Sample datasets](testdata/)
- [Third-party notices](THIRD_PARTY_NOTICES.md)
- [License](LICENSE)

## License

Copyright © 2026 Nezar Khorri.

BeastyRecon is proprietary software governed by the terms of the original [LICENSE](LICENSE).

The application implementation is maintained privately.

Professional, organizational and commercial use requires separate written permission as specified in the license.

Third-party components remain subject to their respective licensing terms.

## Developer

**Nezar Khorri**

Independent Developer | Cybersecurity Researcher

- GitHub: [@Nezarkh007](https://github.com/Nezarkh007)
- Licensing inquiries: Contact the developer.

---

<p align="center">
  <img src="MidnightWolf.png" width="65" alt="BeastyRecon">
</p>

<p align="center">
  <strong>BEASTYRECON</strong><br>
  Hunt Smarter. See Deeper.
</p>

<p align="center">
  Designed and developed by Nezar Khorri.
</p>
