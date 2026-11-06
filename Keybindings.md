# Keybindings

Press `?` inside sf-tui for the live help overlay. This page mirrors the README.

## Global

| Key | Action |
|---|---|
| `tab` / `shift+tab` | Switch pane within the current tab |
| `alt+1` … `alt+0` | Switch tab |
| `ctrl+k` | Command palette (fuzzy-pick any action, including Unlock/Lock writes) |
| `ctrl+o` | Open in org: selected record (Query), object in Setup (Objects), traced record or selected automation (Why), or Setup home |
| `?` | Help overlay |
| `/` | Filter the current list |
| `esc` | Close autocomplete or overlay |
| `ctrl+c` / `q` | Quit |

## Navigation

| Key | Action |
|---|---|
| `↑ ↓` / `j k` | Navigate list or table |
| `← →` / `h l` | Page through list or table |
| `g` / `home` | Jump to top |
| `G` / `end` | Jump to bottom |

## Query tab

| Key | Action |
|---|---|
| `ctrl+r` | Run query |
| `ctrl+space` | Force autocomplete |
| `tab` / `enter` | Accept suggestion when the popup is open |
| `ctrl+t` | Toggle Tooling API |
| `ctrl+s` | Save query (or save record in the editor) |
| `ctrl+p` | Saved queries and history picker |
| `ctrl+e` | Export query to `~/sf-tui-queries/*.soql` |
| `ctrl+y` | Copy results as TSV |
| `ctrl+x` | Write results as CSV to `~/sf-tui-queries/*.csv` |
| `enter` (on a result) | Open the record editor |
| `w` (on a result) | Trace the row in the Why tab |

## Other tabs

| Key | Where | Action |
|---|---|---|
| `ctrl+r` | Objects | Refresh schema cache |
| `ctrl+r` | Apex | Execute |
| `ctrl+r` | Tests | Run selected |
| `ctrl+r` | Meta | Dry-run deploy |
| `ctrl+r` | Compare | Load a side |
| `ctrl+r` | Why | Trace a record; again to refresh |
| `ctrl+d` | Meta | Real deploy (asks first) |
| `ctrl+l` | Logs | Start/stop tail |
| `ctrl+i` | Logs | Toggle structured inspector |
| `space` | Tests | Toggle class selection |
| `f` | Permissions | Field-level permissions |
| `c` | Compare | Clear |
| `i` | Why | Show/hide inactive automation |
