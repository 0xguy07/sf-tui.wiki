# Configuration and Data

## Where things live

| OS | Directory |
|---|---|
| macOS | `~/Library/Application Support/sf-tui/` |
| Linux | `~/.config/sf-tui/` |
| Windows | `%AppData%\sf-tui\` |

What is stored there:

| Item | Purpose |
|---|---|
| Saved queries and history | Per-org query history and named saved queries (`ctrl+s`, `ctrl+p`) |
| `config.json` | Write-gate overrides; see [Safety and the Write Gate](Safety-and-the-Write-Gate) |
| `cache/` | On-disk schema cache and Why-tab automation cache |

## Caches

- **Schema cache**: per-org sobject lists and describes, served for **24 hours** before a refetch. `ctrl+r` on the Objects tab forces a refresh.
- **Why-tab automation inventory**: each object's automation list is cached for 24 hours. `ctrl+r` on an already-traced record refreshes it. Activated flow versions are cached too and never expire, because they never change.
- **Never written to disk:** field history and record data.

The whole `cache/` folder is safe to delete at any time. It rebuilds on next use.

## Exported files

`ctrl+e` (`.soql`) and `ctrl+x` (CSV) write to `~/sf-tui-queries/`.

## Authentication

sf-tui stores no credentials. It asks the `sf` CLI for the org's access token when it needs to call the REST API directly. To change which orgs are available, use `sf org login web` / `sf org logout`.
