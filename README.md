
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

## Overview

**BeastyRecon** is an offline asset inventory and historical intelligence platform designed for authorized cybersecurity researchers.

It transforms raw URL datasets into structured, searchable and traceable intelligence, enabling researchers to understand how their collected assets evolve over time.

Unlike conventional reconnaissance tools, BeastyRecon focuses on the organization, correlation and historical analysis of previously collected data rather than active scanning.

All processing takes place locally, without requiring cloud services, external APIs or user accounts.

> **Development Preview:** BeastyRecon is currently under active development. This repository showcases its capabilities, interface and documentation. Public executable downloads have not yet been approved.

## Desktop Interface

<p align="center">
  <img src="docs/owner-images/Overview.png" width="100%" alt="BeastyRecon Dashboard">
</p>

The Midnight Blue interface provides a centralized workspace for managing projects, inspecting assets, comparing historical datasets and generating reports.

## Key Features

### Asset Inventory

- Structured URL inventory management.
- URL normalization and deduplication.
- Searchable and filterable asset records.
- Project-based hostname scope enforcement.
- Manual URL validation and entry.
- Source and record provenance tracking.

### Historical Intelligence

- Dataset snapshot creation.
- Historical snapshot comparisons.
- Identification of newly observed URLs.
- Identification of missing URLs.
- Detection of occurrence-frequency changes.
- Historical query parameter analysis through the CLI.

### Dataset Processing

- TXT, CSV, JSON and JSONL support.
- Transactional dataset imports.
- Invalid and out-of-scope record detection.
- Import progress tracking.
- Cooperative import cancellation.
- Interrupted-import recovery.

### Reporting

- HTML reports.
- CSV exports.
- JSON and JSONL exports.
- Filtered inventory exports.
- Dataset quality metrics.
- Source coverage analysis.

### Offline-First Architecture

- Local SQLite storage.
- No cloud dependency.
- No mandatory registration.
- No external API requirements.
- Independent desktop and CLI interfaces.

## Interface Gallery

### Projects

Manage isolated research projects and define their authorized hostname scope.

![Projects](docs/owner-images/Projects.png)

### Inventory

Search, filter and inspect normalized URL records alongside their original source information.

![Inventory](docs/owner-images/Inventory.png)

### Historical Intelligence

Compare successive dataset snapshots to understand changes in observed assets.

![History](docs/owner-images/History.png)

### Imports & Jobs

Monitor dataset processing, inspect import results and manage interrupted operations.

![Imports](docs/owner-images/Imports.png)

### Reports

Generate structured reports for offline analysis and documentation.

![Reports](docs/owner-images/Reports.png)

## How It Works

```mermaid
flowchart TD
    A[Collected URL Datasets] --> B[Input Validation]
    B --> C[URL Normalization]
    C --> D[Scope Enforcement]
    D --> E[Deduplication]
    E --> F[Local Asset Inventory]
    F --> G[Historical Snapshots]
    G --> H[Comparative Analysis]
    H --> I[Reports and Exports]
```

1. Create a project for an authorized hostname.
2. Import previously collected URL datasets.
3. Review accepted, duplicate, invalid and out-of-scope records.
4. Compare successive snapshots.
5. Inspect asset provenance and historical changes.
6. Export structured intelligence for further analysis.

BeastyRecon does not contact imported URLs or verify their live availability.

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

## Command-Line Interface

BeastyRecon includes an independent CLI for local dataset processing and historical analysis.

Example commands for a verified internal installation:

```bash
beastyrecon project create lab example.org

beastyrecon import lab testdata/lesson1.txt

beastyrecon import lab testdata/lesson2.txt

beastyrecon snapshot list lab

beastyrecon report export lab html > summary.html
```

These examples use synthetic datasets supplied in this repository. They do not require contacting external targets.

## Demonstration Datasets

Four synthetic datasets are provided for educational demonstrations:

- [Dataset 01](testdata/lesson1.txt)
- [Dataset 02](testdata/lesson2.txt)
- [Dataset 03](testdata/lesson3.txt)
- [Dataset 04](testdata/lesson4.txt)

All demonstration URLs use `example.org`.

Comparing the third and fourth datasets produces:

| Category | Records |
|---|---:|
| Added | 12 |
| Missing | 1 |
| Unchanged | 16 |

A missing record indicates absence from a collected dataset, not necessarily removal from a live website.

## Security & Privacy

BeastyRecon follows an offline-first approach.

- Processing is performed locally.
- Imported URLs are not contacted.
- Project scope is enforced during data processing.
- Database writes use transactional mechanisms.
- Interrupted imports can be reconciled.

Local databases, source paths, query strings and exported reports are currently stored in plaintext.

Users should remove credentials, access tokens and private identifiers before importing datasets and protect their local workspaces appropriately.

## Development Roadmap

### Version 0.6.0 — Development Preview

- [x] Core URL inventory engine
- [x] Desktop interface
- [x] Independent CLI
- [x] Historical snapshot comparisons
- [x] Dataset provenance
- [x] Import cancellation and recovery
- [x] Structured report generation
- [x] Internal Windows and Linux execution tests

### Version 1.0 — Planned

- [ ] Complete accessibility verification
- [ ] Clean-installation testing
- [ ] Expanded platform verification
- [ ] Third-party redistribution compliance
- [ ] Final distribution packaging
- [ ] Approved downloadable releases

### Future Research & Development

Potential future capabilities include:

- Advanced scope management.
- Multiple hostnames per project.
- Sensitive URL detection.
- Encrypted workspace options.
- Advanced historical parameter intelligence.
- Dataset similarity analysis.
- Improved backup and restoration.

Future features are proposals and are not guaranteed release commitments.

## Documentation

| Document | Description |
|---|---|
| [User Manual](USER_MANUAL.md) | Desktop and CLI usage |
| [Installation](INSTALLATION.md) | Installation and platform status |
| [Changelog](CHANGELOG.md) | Development history |
| [Release Notes](RELEASE_NOTES.md) | Version information |
| [Third-Party Notices](THIRD_PARTY_NOTICES.md) | Dependency acknowledgments |
| [License](LICENSE) | Proprietary licensing terms |

## Responsible Use

BeastyRecon is intended for authorized cybersecurity research, education and offline dataset analysis, subject to its license.

Users are responsible for obtaining appropriate authorization and handling imported information lawfully.

BeastyRecon does not perform active reconnaissance, vulnerability scanning, exploitation or live target availability checks.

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
