# Architecture

A short tour for contributors. Everything is Go, built on [Bubble Tea](https://github.com/charmbracelet/bubbletea), [Bubbles](https://github.com/charmbracelet/bubbles) and [Lip Gloss](https://github.com/charmbracelet/lipgloss).

## Layout

```
main.go        the Bubble Tea model: state, Update, key handling, View
panes/         one file per UI component (query, objects, logs, apex, limits, ...)
sf/            everything that talks to Salesforce, plus caching and the write gate
testdata/      JSON fixtures captured from sf / the API (gate/, why/)
.github/       CI (vet, test, build) and release workflows
.goreleaser.yaml   cross-platform release builds
```

## The Elm-style loop

sf-tui follows Bubble Tea's model/update/view pattern. `main.go` owns a single `model`. `Update` receives messages (key presses, window size, results from Salesforce calls) and returns the next model plus a `tea.Cmd`. `View` renders from the model.

Slow work never blocks the UI. Functions in `sf/` return a `tea.Cmd` that runs in the background and later delivers a typed `...Msg` (for example `SObjectsLoadedMsg`, `DescribeLoadedMsg`). `Update` handles that message and stores the result.

## `sf/`: how it talks to Salesforce

There are two paths:

1. **Shelling out to the `sf` CLI** for most operations (`sf org list`, `sf sobject describe`, `sf apex run`, `sf apex tail log`, `sf project deploy`, `sf limits api display`, ...). This inherits the user's existing logins and keeps sf-tui free of auth code.
2. **A small REST client** (`sf/rest.go`) used where a direct API call is better, notably the Why tab's automation lookups. It gets the access token and instance URL by running `sf org display --json`. It does not persist credentials.

Other pieces:

| File(s) | Role |
|---|---|
| `cache.go`, `diskcache.go` | In-memory describe cache plus the 24-hour on-disk cache |
| `gate.go` | The write gate: org classification, lock state, confirmation rules |
| `storage.go` | Saved queries and history |
| `soqlctx.go` | Parses the cursor position in a query to drive autocomplete |
| `why*.go` | Field-history timeline and automation inventory for the Why tab |
| `compare.go` | Org-to-org schema diff |

## `panes/`

Each pane is a small struct with `Update` and `View` methods (and some pure render helpers) that `main.go` composes. Shared bits live in `styles.go`, `keys.go` and `text.go` (rune-safe truncation).

## The write gate

All three write paths (record save, anonymous Apex, real deploy) go through `gateWrite` in `main.go`, which asks `sf.Gate.Check`. The gate is an interface, so tests can substitute a fake. See [Safety and the Write Gate](Safety-and-the-Write-Gate) for behavior.

## Testing approach

- Parsing and classification logic is tested against fixtures in `testdata/` so tests need no org and no network.
- Where code calls an external command, a package-level function variable (for example `orgDisplay`) acts as a seam tests can replace.
- The `panes` package tests cover its pure formatting and comparison helpers.

## Releases

Pushing a `v*` tag triggers GoReleaser, which builds `sftui` for macOS, Linux and Windows on amd64 and arm64, with `version`, `commit` and `date` injected via ldflags. The Homebrew tap (`0xguy07/tap`) and Scoop bucket (`0xguy07/scoop-bucket`) publish the result.
