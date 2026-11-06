# Getting Started

## Requirements

- The `sf` CLI on your `PATH` (check with `sf --version`).
- At least one authenticated org: `sf org login web`.

sf-tui has no login flow of its own. It reads the orgs `sf` already knows about.

## Install

**macOS / Linux (Homebrew)**

```
brew install 0xguy07/tap/sftui
```

**Windows (Scoop)**

```
scoop bucket add 0xguy07 https://github.com/0xguy07/scoop-bucket
scoop install sftui
```

**Manual:** download the archive for your platform from the [latest release](https://github.com/0xguy07/sf-tui/releases/latest), extract `sftui` (or `sftui.exe`), and put it on your `PATH`.

**From source** (Go 1.24+):

```
go install github.com/0xguy07/sf-tui@latest
```

This installs a binary named `sf-tui`, while packaged builds name it `sftui`. Symlink one to the other if you want them to match.

## First run

```
sftui
```

1. Choose an org in the **Orgs** list (focus starts there; `tab` moves between panes, `↑ ↓` or `j k` to pick). Each tab scopes to the selected org.
2. Watch the org badge in the header. Production orgs show `PROD · LOCKED` and cannot be written to. See [Safety and the Write Gate](Safety-and-the-Write-Gate).
3. Press `?` at any time for the help overlay, or `ctrl+k` for the command palette, which fuzzy-finds every action.

## A five-minute tour

1. **Query** (`alt+1`): type `SELECT Id, Name FROM Acc` and let autocomplete finish it. Run with `ctrl+r`.
2. **Objects** (`alt+2`): browse every SObject and its fields. `/` filters.
3. **Limits** (`alt+5`): see which API limits are close to the ceiling.
4. **Permissions** (`alt+6`): pick a user and see their effective object permissions and where each comes from.
5. **Why** (`alt+0`): paste a record Id and press `ctrl+r`.

Quit with `q` or `ctrl+c`.

Next: the [Tab Guide](Tab-Guide).
