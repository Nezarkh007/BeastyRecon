# BeastyRecon — Desktop and CLI User Manual

**v0.6.0 Development Preview · engineering version 0.6.0-dev**

This guide describes the internal application. The public showcase does not include an approved executable. See [Installation](INSTALLATION.md) and [License](LICENSE).

## First launch

This preview documents an internal build. No public installer is approved yet. Follow the installation instructions supplied with a verified distribution when available. The CLI examples assume PowerShell 7, an absolute path to the executable stored in $cli, and a fresh private writable working directory. Use the same directory for the GUI and CLI. Run doctor before importing. Back up before migrating an older database.

![First launch](docs/owner-images/Welcome.png)

**Create a project** opens the scope form. Use a unique lowercase slug such as spring-review, up to 63 letters, numbers and internal hyphens. Enter example.org without scheme, port or path. Create project saves it. Only use authorized data. Subdomains including www require separate projects. There is no scope editor, rename or delete button.

**Open existing project** opens a separate window. Select the parent containing .beastyrecon/inventory.db. **Explore local demo** creates a persistent project from four synthetic files. **Skip guide** opens Settings. No account is required.

## Toolbar and navigation

The selector switches projects. The wolf and bottom menu toggle the sidebar. Commands opens searchable navigation and actions. Escape dismisses a dialog or hides details.

| Shortcut | Action |
|---|---|
| Ctrl+K | Search commands |
| Ctrl+N | Create project |
| Ctrl+I | Import dataset |
| Ctrl+F | Open inventory and focus search |
| Ctrl+E | Filtered inventory on that page, summary elsewhere |

**Paste URL** accepts an absolute HTTP(S) address. Try https://EXAMPLE.org:443/docs#top and press Enter or Check URL. Expect https://example.org/docs. Choose a matching project or let the application create one for the host. Existing addresses are flagged. An outside host blocks saving. Check alone leaves inventory unchanged. It makes no website request.

**Save to inventory** adds a cumulative Manual URL record only. Remove secrets first. It does not create a file or change snapshot comparisons. Historical dates appear after observation in a dataset. Previously saved single-row snapshots remain in history.

**Import dataset** opens a picker. Alternatively drop one local file. Review the file, byte count, destination, scope and mapping. Start import checks records. View inventory opens the results. Close dismisses the summary. A completed job can have zero usable rows.

## Seven workspaces

![Overview](docs/owner-images/Overview.png)

1. **Overview.** Click indexed URLs, configured host count or snapshots for Inventory, Projects or History. One host means one configured scope even when the inventory is empty. The trend covers up to twelve snapshots by ID. Click changes or chart for History. Recent imports shows three jobs with UTC start, processed rows and status. Select a row or View all imports for Jobs.
2. **Projects.** Select a slug and Open selected or double-click. Create project opens setup. Open workspace starts another window.
3. **Inventory.** URL and source substring filters combine. Clear filters resets both. Click headers to sort and reverse. Drag dividers to resize. Columns toggles optional fields. Previous and Next navigate 100 records at a time. Select a row for the inspector. Details toggles it. Copy sends the URL to the system clipboard. Export filtered writes every matching page to a new JSON Lines file, including hidden fields. Wait for search to settle first.
4. **History.** Read UTC start, filename, unique count, repeated rows, invalid and outside totals. Select Earlier and Later IDs, then choose a category. Added means later only, Missing earlier only, Changed a different number of occurrences of the same URL, Unchanged equal membership and count. Previous and Next page the evidence. A missing row says nothing about live availability. Check collection dates, source completeness, scope and rejection totals first.
5. **Imports & Jobs.** Latest 100 attempts for the project. Select for file, field, count and error information. Refresh re-reads state. Cancel job requests cooperative rollback. Retry from start creates a new attempt using the current contents at the stored path. A crash may leave stale status. Check snapshots before retrying.
6. **Reports.** Export report saves summaries as offline HTML, JSON, JSONL or CSV. JSONL starts with metadata and continues with metrics. CSV repeats report context. Metrics include first-source coverage, snapshot quality and latest paths, parameter names and query classification. Use Inventory for individual rows. Inspect paths and query strings before sharing.
7. **Settings.** Text 14–20 px, file ceiling 1–1024 MiB, compact rows, workspace path, Open another workspace and CLI help. Preferences, project, sidebar and column visibility use midnight.ini. Filters and pagination reset on navigation.

![Inventory](docs/owner-images/Inventory.png)
![Comparison](docs/owner-images/History.png)

Source and logical row identify the first accepted occurrence. CSV excludes its header. First and last observations are import times from stored snapshots. Legacy dates may be unavailable. Scope is a local inclusion rule, never evidence of permission.

## CLI lab

Use a fresh workspace before trying the GUI demo. Snapshot and job IDs are database-wide. Substitute the actual IDs if you already imported files. Each redirect below assumes a new filename.

~~~powershell
& $cli version
& $cli doctor
& $cli --help
'https://EXAMPLE.org:443/a#top' | & $cli check-url
& $cli project create lab example.org
& $cli project list
@('https://example.org/a','https://example.org/b?x=1','https://example.org/a','https://other.example.org/','bad') | Set-Content -Encoding ascii baseline.txt
@('https://example.org/a','https://example.org/b?x=1','https://example.org/c') | Set-Content -Encoding ascii update.txt
& $cli import lab baseline.txt
& $cli snapshot create lab update.txt
& $cli project show lab
& $cli snapshot list lab
& $cli snapshot show lab 1
& $cli snapshot diff lab 1 2
& $cli snapshot diff lab 1 2 added
& $cli snapshot export lab 1 > snapshot-1.jsonl
& $cli snapshot export lab 1 2 > changes.jsonl
& $cli jobs list
& $cli report preview lab
& $cli report export lab > inventory.jsonl
& $cli report export lab html > summary.html
& $cli report export lab json > summary.json
& $cli report export lab jsonl > metrics.jsonl
& $cli report export lab csv > summary.csv
& $cli report export lab json path
~~~

Expected baseline counts are two accepted, one duplicate, one invalid and one outside. Update has one new and two already indexed. The cumulative count is three. Snapshot one has two unique URLs, snapshot two has three. /c was added and /a went from two occurrences to one. The GUI shows one unchanged. CLI differences omit unchanged records. Filters are added, absent, frequency and parameters. An unknown filter returns an error. Parameter sets compare names by path. The last report command searches metric labels and groups.

To reproduce visually, reopen the workspace after the CLI writes. Choose lab, inspect History, filter Inventory for /c, select it and check update.txt row 3. Export an HTML summary. Import update.txt again. Expect zero new cumulative URLs but a new three-URL snapshot.

### Mapped files and jobs

~~~powershell
@('link','https://example.org/docs') | Set-Content -Encoding ascii links.csv
& $cli import lab links.csv link
'[{"url":"https://example.org/docs"}]' | Set-Content -Encoding ascii links.json
& $cli import lab links.json
'{"url":"https://example.org/guide"}' | Set-Content -Encoding ascii links.jsonl
& $cli import lab links.jsonl
~~~

TXT uses one address per line. CSV requires a matching header. JSON expects an array of objects and JSONL one object per line. The optional mapping defaults to url. A malformed JSONL row counts as invalid. A broken JSON array can abort the transaction. Supply UTF-8 without BOM. The default file limit is 64 MiB. Override with BEASTY_MAX_BYTES in bytes. TXT and JSONL lines must stay below the roughly 1 MiB scanner boundary. check-url reads one address from stdin up to 8192 bytes.

Run jobs list in a second terminal in the same directory. For a running ID such as 7, use the first command. Use the second only after cancellation or failure. It starts from row one.

~~~powershell
& $cli jobs cancel 7
& $cli jobs resume 7
~~~

### Manual entry and recovery

~~~powershell
'https://example.org/manual' | & $cli add-url lab
& $cli jobs recover
~~~

The new manual record is visible in Inventory without adding a snapshot. The desktop runs recovery at startup. When no import is running, recovery reconciles new-format jobs using transaction receipts. Interrupted writes with no receipt can retry. Older attempts without receipts require a manual check of history. Recovery and retry are separate. Do not use old and new writers in one workspace.

Report preview outputs metadata and up to 251 groups. The desktop shows 250 and indicates additional rows. Export writes the complete report. Discard incomplete exports after a storage error. Importing a file, including a one-row or empty dataset, still creates a snapshot. Use Paste URL for isolated entries.

## Backup and recovery

1. Close all writers and desktop windows. Copy the entire hidden .beastyrecon folder, midnight.ini and original input files to a private backup outside the workspace. Preserve the source path mapping. Records do not contain full originals.
2. In a new trusted folder, restore .beastyrecon and midnight.ini from the backup. Keep the originals untouched. Change directories there and run doctor, project list, snapshot list and report export. Compare known counts and exported rows.
3. Open the restored parent using Open existing project. Verify evidence before adopting it. A legacy pre-history.db contains only the older inventory. To test it copy it as inventory.db in a new .beastyrecon directory.

| Symptom | Check |
|---|---|
| Empty project list | Compare the working directory and Settings path. |
| Storage denied | Choose a private writable workspace outside the installation. |
| All rows outside | Compare exact hosts including www. |
| Failure or empty data | Check encoding, mapping, file size, JSON structure, line length and rejection totals. |
| Database locked | Wait for writers to finish. Check disk space and back up before repair. |
| Unexpected missing count | Check for one-row pastes or incomplete files. |
| Export refused | Choose a new writable filename. Shell redirection can overwrite existing files. |