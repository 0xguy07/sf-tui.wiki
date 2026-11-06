# Tab Guide

Switch tabs with `alt+1` … `alt+0`. Each tab works against the org selected in the Orgs list. Tabs marked **write gate** go through the [write gate](Safety-and-the-Write-Gate).

| Key | Tab | One-line summary |
|---|---|---|
| `alt+1` | [Query](#query) | SOQL with autocomplete, history, record editor, export |
| `alt+2` | [Objects](#objects) | Browse SObjects, fields, picklists |
| `alt+3` | [Logs](#logs) | Live Apex debug log tail and inspector |
| `alt+4` | [Apex](#apex) | Anonymous Apex scratchpad (write gate) |
| `alt+5` | [Limits](#limits) | API limits as usage bars |
| `alt+6` | [Permissions](#permissions) | Effective permissions for a user |
| `alt+7` | [Tests](#tests) | Apex test runner with coverage |
| `alt+8` | [Meta](#meta) | Deploy preview, dry-run, real deploy (write gate) |
| `alt+9` | [Compare](#compare) | Schema diff between two orgs |
| `alt+0` | [Why](#why) | Why did this record change? |

## Query
Write SOQL and run it with `ctrl+r`.

- **Autocomplete** comes from a describe cache. After `FROM Account`, field names complete in `SELECT`, `WHERE` and `ORDER BY`, and dotted relationship walks such as `Account.Owner.Email` work. `ctrl+space` forces the popup; `tab` or `enter` accepts.
- **History and saved queries** are per org. `ctrl+s` saves the current query, and `ctrl+p` opens the fuzzy picker.
- **Tooling API:** `ctrl+t` switches the tab to Tooling mode so you can query `ApexClass`, `FlowDefinition`, `CustomField` and so on. A yellow `TOOLING` badge shows when it is on.
- **Results:** `enter` on a row opens the **record editor**, where `ctrl+s` writes the change back (write gate). `w` on a row traces it in the Why tab. `ctrl+o` opens the record in your browser.
- **Export:** `ctrl+y` copies TSV to the clipboard, `ctrl+x` writes CSV, and `ctrl+e` writes the `.soql` file. Files go to `~/sf-tui-queries/`.

## Objects
Fuzzy-search every SObject in the org. See fields, types, required flags, relationships and picklist values. Typing jumps to the first object whose name starts with what you typed. `ctrl+r` refreshes the schema cache, and `ctrl+o` opens the object in Setup.

## Logs
`ctrl+l` starts and stops a live tail of Apex debug logs. `ctrl+i` flips between raw text and a structured, indented tree of code units, methods, SOQL and `DEBUG` events, with timing and exceptions highlighted.

## Apex
A real editor pane for anonymous Apex. `ctrl+r` runs it and shows compile or runtime status plus the debug log inline. Execution is write-gated, since anonymous Apex can do anything.

## Limits
Every API limit in the org as a colored bar (green, yellow, red), sorted by percent used so the risky ones float to the top. `ctrl+r` refreshes. From scripts, `sftui limits --warn N` exits 3 at or above a threshold; see [Scripting and JSON](Scripting-and-JSON).

## Permissions
Pick a user and see every object permission they effectively have (R/C/E/D, View All, Modify All), and which permission set or profile grants each one, shown as `R:Profile: Sales  C,E:Sales Ops`. A **System overrides** section appears when any assigned set grants Modify All Data or View All Data. Press `f` for field-level permissions on the selected object. The same report is available from scripts as `sftui perms`; see [Scripting and JSON](Scripting-and-JSON).

## Tests
List test classes, multi-select with `space`, run with `ctrl+r`. You get pass/fail and per-class line coverage, with coverage under 75% in red. The result lists the uncovered line numbers for each class.

## Meta
Deploy preview for the current project: what would deploy, delete, or conflict. `ctrl+r` runs a dry-run. `ctrl+d` runs a real deploy, which asks for confirmation first and is write-gated.

## Compare
Schema diff between two orgs. Pick org A and press `ctrl+r`, then pick org B and press `ctrl+r` again. The result is an sobject-level diff. Press `enter` on a row to drill into a field-by-field comparison: only in A, only in B, and changed, with the attribute that moved (type, length, required, formula, picklist values). A side loaded from the 24-hour cache is marked `(cached)`. `c` clears. The same diff is available from scripts as `sftui compare`; see [Scripting and JSON](Scripting-and-JSON).

## Why
Enter a record Id and press `ctrl+r`. You get:

- A timeline of the record's tracked field changes, grouped into saves, each badged `AUTO`, `INTEG` or `GUEST` by who made it.
- Every flow, trigger, validation rule, assignment rule, workflow rule and process on the object, in Salesforce order of execution.
- For each changed field, the automation that could have written it.

`i` toggles inactive automation, `ctrl+o` opens the record or the selected automation in the org. The tab is read-only. See the [Recipes](Recipes) page for a worked example.
