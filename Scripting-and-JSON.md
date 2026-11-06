# Scripting and JSON

`sftui why` runs the Why tab's investigation without the TUI, so you can use it in scripts, CI jobs, `jq` pipelines and AI agents. It is read-only and never touches the [write gate](Safety-and-the-Write-Gate).

## Synopsis

```
sftui why <recordId> [--org <alias|username>] [--format text|json] [--refresh]
```

| Flag | Meaning |
|---|---|
| `--org`, `-o` | Org to query. Default: the `sf` default target org (`sf config get target-org`) |
| `--format` | `text` (default) or `json`, case-insensitive |
| `--refresh` | Bypass the 24-hour automation cache, like `ctrl+r` in the TUI |

The record Id may come before or after the flags, and surrounding whitespace is trimmed. It must be 15 or 18 alphanumeric characters.

## Output rules

- **stdout carries data only.** In `json` mode it is exactly one JSON document.
- **stderr carries diagnostics**: usage errors, runtime errors and `warning: <section>: <message>` lines for sections that failed to load.
- `text` output has no colors or escape codes. Timestamps are UTC.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success, including partial results. Failed sections appear in `errors` and as warnings on stderr |
| `1` | Runtime failure: record not resolvable, auth failure, `sf` not found |
| `2` | Usage error: bad flags, missing or invalid Id, no org resolvable |

## JSON field reference

The document is the TUI's trace structure. **The shape is unstable until 1.0.**

Top level:

| Field | Type | Meaning |
|---|---|---|
| `record.id` | string | The record Id you asked about |
| `object` | object | `name`, `label`, `durableId`, `keyPrefix`, `historyObject` |
| `trackedFields` | string[] | Fields with history tracking on |
| `saves` | Save[] | Field-history changes grouped into saves, newest first |
| `historyTruncated` | bool | Only the most recent rows were loaded |
| `automation` | Section[] | Automation on the object, in order of execution |
| `errors` | {section, message}[] | Sections that failed to load |

`Save`:

| Field | Type | Meaning |
|---|---|---|
| `at` | RFC 3339 time | When the save happened |
| `createdById` | string | User Id |
| `user` | object or null | `id`, `name`, `username`, `userType`, `isActive`, `profile`, `license`, `badge` (`AUTO`, `INTEG`, `GUEST` or empty) |
| `hint` | string | Why the badge was assigned |
| `changes` | Change[] | Fields changed in this save |

`Change`:

| Field | Type | Meaning |
|---|---|---|
| `field` | string | Display name of the field |
| `canonicalField` | string | API name |
| `dataType` | string | Field type, when known |
| `created` | bool | This entry is the record's creation |
| `old`, `new` | any | Previous and new values |
| `oldId`, `newId` | string | For lookups, the referenced Ids |
| `writers` | Writer[] | Automation that could have written this field |

`Writer`: `kind`, `id`, `name`, `section` (which automation section it lives in), `note`.

`Section`: `key`, `title`, `note`, `items`. Each item: `kind` (`flow`, `process_builder`, `trigger`, `validation_rule`, `assignment_rule`, `workflow_rule`), `id`, `name`, `label`, `namespace`, `active`, `events` (`C`, `U`, `D`), `triggerOrder`, `versionId`, `writes` (`[{field, otherRecords}]`), `updatesRecordVariable`, `detail`.

## Examples

Who changed `Status`, and when:

```
sftui why 001XXXXXXXXXXXXXXX --org prod --format json \
  | jq -r '.saves[] | select(any(.changes[]; .field=="Status")) | "\(.at) \(.user.name)"'
```

Active automation that writes `Rating`:

```
sftui why 001XXXXXXXXXXXXXXX --format json \
  | jq -r '.automation[] | .title as $t | .items[] | select(.active and any(.writes[]?; .field=="Rating")) | "\($t): \(.name)"'
```

Fail a script if any section could not be loaded:

```
sftui why 001XXXXXXXXXXXXXXX --format json | jq -e '.errors | length == 0' > /dev/null
```

Plain text for a human, from a CI log:

```
sftui why 001XXXXXXXXXXXXXXX --org uat
```
