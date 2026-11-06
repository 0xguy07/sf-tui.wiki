# Contributing

Thanks for taking a look. sf-tui is small and young, so issues, ideas and pull requests are all welcome.

## Setup

You need Go 1.24+ and the `sf` CLI.

```
git clone https://github.com/0xguy07/sf-tui.git
cd sf-tui
go build ./...
go run .
```

## Checks

CI runs these on every pull request, so run them first:

```
gofmt -l .        # should print nothing
go vet ./...
go test ./...
go build ./...
```

## Pull requests

- Branch from `main`; one logical change per PR.
- Add or update tests when you change behavior. Fixtures go in `testdata/`.
- **Anything that writes to an org must go through the write gate** (`gateWrite` in `main.go`). Reads must never be gated.
- Update the README tab/keybinding tables if you add or change a key.
- Keep fixtures free of real org usernames, Ids or record data.

## Good first areas

- More `panes` helper tests.
- Docs and recipes on this wiki.
- Bug reports with the OS, install method and `sf --version`.

See [Architecture](Architecture) for how the pieces fit together.
