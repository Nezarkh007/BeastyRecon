# BeastyRecon — Changelog

## 0.6.0-dev — 18 December 2026

Development Preview (documentation only).

- Reject unsupported comparison filters and explain missing snapshot IDs.
- Save pasted URLs directly to Inventory without replacing the historical baseline.
- Track interrupted imports with commit receipts and recover without retrying already committed snapshots.
- Stream reports and bound preview rows. Keep cancellation and job listing separate from inventory writes.

## 0.5.0-dev — 16 December 2026

Private review build.

- Midnight Blue Qt desktop replaces the earlier Tk preview. Seven workspaces include paged inventory, comparisons, jobs and report export.
- Paste URL and CLI check-url validate a local address. Saving produces a single-row snapshot.
- Earlier milestones introduced sealed imports, mapped formats, job attempts and summary reports. Cumulative addresses remain available across upgrades.
- The application checks encoding and size before import. Back up before migrating legacy data.

The [Windows x64 preview](https://github.com/Nezarkh007/BeastyRecon/releases/tag/v0.6.0-dev) is available for private testing. Public redistribution is pending review. See [Release Notes](RELEASE_NOTES.md) and [Installation](INSTALLATION.md) for current status.

### Internal benchmark notes (0.6.0-dev)

- 100,000 distinct URLs imported in 3.67 seconds on Windows 11 (Intel Core i7-10850H, 16 GB RAM).
- Report peak working set decreased from 57.30 MiB to 33.96 MiB (40.7%); elapsed time increased from 0.83 to 1.22 seconds.
- Go statement coverage: 80.3%. These are internal measurements, not independent certification or performance guarantees.