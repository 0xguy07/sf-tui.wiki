# Troubleshooting

## Command not found: `sftui` / `sf-tui`
The packaged builds (Homebrew, Scoop, releases) install `sftui`. `go install` installs `sf-tui` into `$(go env GOPATH)/bin`, so make sure that directory is on your `PATH`. Symlink one name to the other if you like.

## No orgs show up
sf-tui lists the orgs `sf` knows about. Check with:

```
sf --version
sf org list
```

If the list is empty, authenticate with `sf org login web`. If `sf` isn't found, install the Salesforce CLI and make sure it is on your `PATH`.

## "Blocked: … is locked"
That is the [write gate](Safety-and-the-Write-Gate) doing its job. Use `ctrl+k` → **Unlock writes for this session**, or set the org to `unlocked` in `config.json`.

## Every org is locked, even sandboxes
Either classification hasn't finished (`CLASSIFYING…` in the header), or `config.json` is unreadable or has a bad `writes` value. A startup message says "config: … all orgs locked until it's fixed". Fix the JSON (valid values are `locked` and `unlocked`) and restart.

## A sandbox is treated as production
The gate fails closed. If the `Organization` query fails (for example, expired auth), the org is classified `PROD`. Re-authenticate with `sf org login web` and reselect the org.

## Autocomplete is missing a new field or object
Schema is cached for 24 hours. Press `ctrl+r` on the Objects tab to refresh, or delete the `cache/` folder (see [Configuration and Data](Configuration-and-Data)).

## The Why tab shows no field changes
Salesforce only records history for fields that have field history tracking turned on. The Why tab can only display what was tracked. The automation list is still shown.

## Still stuck?
[Open an issue](https://github.com/0xguy07/sf-tui/issues) with your OS, how you installed sf-tui, your `sf --version`, and what you saw. Please leave out org usernames and any record data.
