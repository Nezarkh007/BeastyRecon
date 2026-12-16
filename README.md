<div align="center">

# BeastyRecon

**Hunt Smarter. See Deeper.**

A local-first cybersecurity reconnaissance and historical web intelligence platform.

[![Status](https://img.shields.io/badge/Status-Planned_V1.0-C5A059)](#development-roadmap)
[![Architecture](https://img.shields.io/badge/Architecture-CLI_First-181B20)](#architecture)
[![License](https://img.shields.io/badge/License-Proprietary-C5A059)](./LICENSE)
[![Source](https://img.shields.io/badge/Source-Available-blue)](./LICENSE)
[![Commercial Use](https://img.shields.io/badge/Commercial_Use-Restricted-red)](./LICENSE)
[![Redistribution](https://img.shields.io/badge/Redistribution-Restricted-red)](./LICENSE)
[![Author](https://img.shields.io/badge/Author-Nezar_Khorri-black)](https://github.com/Nezarkh007)

</div>

---

## Overview

BeastyRecon is designed to unify passive reconnaissance, historical URL intelligence, resource organization, and defensive security analysis in a single, extensible workspace.

The project focuses on deterministic analysis, local data ownership, reproducible results, and a low-resource, cross-platform architecture. It is designed for cybersecurity professionals, students, OSINT researchers, and security researchers operating within authorized scopes.

> **Development status:** V1.0 is planned and in preparation. The capabilities, architecture, platform targets, and commands below describe the intended product, not a verified working release.

## Planned features

| Capability | Description |
| --- | --- |
| Historical archives | Collect historical URL observations from Internet Archive and Common Crawl. |
| URL intelligence | Parse, normalize, deduplicate, filter, and organize URL datasets. |
| Parameter analysis | Extract parameter names, track historical observations, and redact sensitive values. |
| Resource inventory | Organize recorded resources and perform bounded, read-only inventory within explicitly authorized scopes. |
| Historical comparisons | Compare observation periods, timestamps, and resource changes. |
| Asset mapping | Visualize evidence-supported relationships between assets and resources. |
| Defensive observations | Document authorized security-header, TLS, and cookie configuration observations. |
| Project management | Maintain separate research projects and local datasets. |
| Persistent jobs | Track progress, preserve checkpoints, and resume interrupted work. |
| Reporting | Export evidence-backed results in TXT, JSON, CSV, HTML, and PDF formats. |

## Application editions

**BeastyRecon CLI** is intended to provide a lightweight, standalone terminal experience with machine-readable output, shell completion, offline processing, and no mandatory graphical environment or AI components.

**BeastyRecon Desktop** is intended to provide a native black-and-gold graphical workspace with searchable results, historical timelines, project management, interactive asset maps, and local reporting.

Both editions share the same core services and security policies.

## Platform targets

| Platform | Priority |
| --- | --- |
| Kali Linux | Primary |
| Parrot OS | Primary |
| Ubuntu / Debian | Primary |
| Windows 10 / 11 | Primary |
| Arch Linux / Fedora | Secondary |
| macOS / ARM64 Linux | Future |

Platform support is a development target and will be confirmed through actual builds and tests. Native Linux binaries, Debian packages, AppImage desktop builds, and Windows executables and installers are planned.

## Architecture

```mermaid
flowchart TD
    A[BeastyRecon CLI] --> C[Shared Go application services]
    B[BeastyRecon Desktop] --> C
    C --> D[Project and scope policy]
    D --> E[Job orchestrator]
    E --> F[Independent processing engines]
    F --> G[SQLite and local evidence store]
```

### Planned technology stack

- **Core:** Go and Cobra
- **Desktop:** Tauri, React, TypeScript, and Tailwind CSS
- **Storage:** SQLite
- **Visualizations:** Recharts and Cytoscape.js
- **Optional browser worker:** Playwright
- **Testing:** Go test, Vitest, and Playwright
- **CI:** GitHub Actions

The V1 design excludes artificial intelligence, mandatory cloud hosting, paid APIs, and mandatory online accounts. Public providers remain subject to their terms and usage limits.

## Operating modes

- **Passive (default):** Collect from approved historical archive providers without contacting assessed hosts.
- **Offline:** Process local files and saved datasets without network access.
- **Authorized:** Perform bounded, read-only inventory and defensive observations within explicit authorization and scope.
- **Laboratory:** Use isolated local fixtures for controlled testing.

Historical archive observations do not prove that a resource exists today, and missing archive records do not prove it was deleted.

## Getting started

V1.0 is not yet available as a verified release. Installation instructions, build prerequisites, release downloads, and tested execution examples will be added when the corresponding builds are ready.

### Proposed CLI examples

The following illustrate the intended interface; they are not currently guaranteed to run:

```bash
beastyrecon --help
beastyrecon version
beastyrecon doctor
beastyrecon project create --help
beastyrecon import --help
beastyrecon analyze urls --help
beastyrecon history compare --help
beastyrecon report export --help
```

## Development roadmap

| Version | Planned milestone |
| --- | --- |
| v0.1 | Core architecture, project scope, offline URL processing |
| v0.2 | Historical archive providers, caching, provenance |
| v0.3 | SQLite, persistent jobs, cross-platform CLI |
| v0.4 | Authorized resource inventory and isolated browser worker |
| v0.5 | Historical intelligence, parameters, evidence-backed asset maps |
| v0.6 | Native desktop application |
| v0.7 | Defensive observations and reporting |
| v0.8 | Usability, accessibility, optional authorized monitoring |
| v0.9 | Security hardening, benchmarks, packaging and compatibility tests |
| v1.0 | Reviewed, tested and documented stable release |

No milestone is marked complete until its acceptance criteria have been verified.

## Responsible use

BeastyRecon is designed for lawful research, education, and authorized security work. Permission to use the software does not grant permission to access any third-party system.

Respect asset scope, provider terms, and applicable privacy requirements. Defensive observations are not automatically confirmed vulnerabilities.

## License

BeastyRecon is intended to be distributed under the [BeastyRecon Proprietary Source-Available License, Version 1.0](./LICENSE).

| Activity | Permission |
| --- | --- |
| Personal non-commercial use | Permitted |
| Individual non-commercial academic use | Permitted |
| Private modifications for permitted use | Permitted |
| Commercial or organizational use | Requires written permission |
| Paid bug bounty activities and consulting | Requires written permission |
| Resale | Prohibited without written permission |
| Independent redistribution, including free redistribution | Prohibited without written permission |

GitHub's applicable in-platform viewing and forking permissions and separately licensed third-party components remain unaffected.

BeastyRecon is **source-available, not open-source software**. See the full license for complete terms.

## Author and licensing

**Nezar Khorri**

- GitHub: [Nezarkh007](https://github.com/Nezarkh007)
- Email: [nezar.khourri@gmail.com](mailto:nezar.khourri@gmail.com)

For commercial licensing, organizational deployment, resale, or redistribution permissions, contact the author.

## Research references

The project draws inspiration from the documented workflows of [waybackurls](https://github.com/tomnomnom/waybackurls), [Galer](https://github.com/dwisiswant0/galer), [NucleiFuzzer](https://github.com/0xKayala/NucleiFuzzer), and [Param.waybackurls](https://github.com/Nezarkh007/Param.waybackurls). BeastyRecon is intended as an independent implementation, not a fork or clone of these projects.

---

<div align="center">

**BEASTYRECON**

*Hunt Smarter. See Deeper.*

Copyright © 2026 Nezar Khorri. All rights reserved.

</div>
