# sf-tui

A keyboard-driven terminal UI for Salesforce developers and admins. It runs on top of the official `sf` CLI, so it inherits your existing org logins. It is a single binary, with no Electron, browser or JVM, and it works over SSH.

New here? Start with **[Getting Started](Getting-Started)**.

## Where to go

| If you want to... | Read |
|---|---|
| Install it and open your first org | [Getting Started](Getting-Started) |
| Learn what each tab does | [Tab Guide](Tab-Guide) |
| Solve a real problem (who can see this? why did this field change?) | [Recipes](Recipes) |
| Look up a key | [Keybindings](Keybindings) |
| Understand why production orgs are locked | [Safety and the Write Gate](Safety-and-the-Write-Gate) |
| Find where data and caches live | [Configuration and Data](Configuration-and-Data) |
| Fix something that isn't working | [Troubleshooting](Troubleshooting) |
| Use `why`, `perms`, `compare` or `limits` in scripts, CI or `jq` | [Scripting and JSON](Scripting-and-JSON) |
| Hack on the code | [Architecture](Architecture) and [Contributing](Contributing) |

## The short pitch

- **SOQL with live autocomplete**, backed by a describe cache that persists to disk.
- **Permission Explorer**: what can this user do, and which perm set grants each permission? Flags Modify/View All Data overrides.
- **Why tab**: why did this record change? Field history plus every automation on the object, in order of execution.
- **Org Compare**: schema diff between two orgs, down to the field attribute; `sftui compare --exit-code` makes it a CI gate.
- **Apex scratchpad, log tail and inspector, test runner with coverage, limits dashboard, deploy preview.**
- **Safe by default**: production orgs are locked against writes until you deliberately unlock them.

Source and releases: https://github.com/0xguy07/sf-tui
