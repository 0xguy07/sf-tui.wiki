# Scripting and JSON

Two commands run without the TUI, for scripts, CI jobs, `jq` pipelines and AI agents: [`why`](#why) and [`perms`](#perms). Both are read-only and never touch the [write gate](Safety-and-the-Write-Gate).

## why

`sftui why` runs the Why tab's investigation without the TUI, so you can use it in scripts, CI jobs, `jq` pipelines and AI agents. It is read-only and never touches the [write gate](Safety-and-the-Write-Gate).

### Synopsis

```
sftui why <recordId> [--org <alias|username>] [--format text|json] [--refresh]
```

| Flag | Meaning |
|---|---|
| `--org`, `-o` | Org to query. Default: the `sf` default target org (`sf config get target-org`) |
| `--format` | `text` (default) or `json`, case-insensitive |
| `--refresh` | Bypass the 24-hour automation cache, like `ctrl+r` in the TUI |

The record Id may come before or after the flags, and surrounding whitespace is trimmed. It must be 15 or 18 alphanumeric characters.

### Output rules

- **stdout carries data only.** In `json` mode it is exactly one JSON document.
- **stderr carries diagnostics**: usage errors, runtime errors and `warning: <section>: <message>` lines for sections that failed to load.
- `text` output has no colors or escape codes. Timestamps are UTC.

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Success, including partial results. Failed sections appear in `errors` and as warnings on stderr |
| `1` | Runtime failure: record not resolvable, auth failure, `sf` not found |
| `2` | Usage error: bad flags, missing or invalid Id, no org resolvable |

### JSON field reference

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

### Examples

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

## perms

`sftui perms` answers "what can this user do, and which permission set or profile grants it?" with per-permission precision. The same code drives the Perms tab.

### Synopsis

```
sftui perms <user> [--org <alias|username>] [--object <SObject>] [--format text|json]
```

| Flag | Meaning |
|---|---|
| `--org`, `-o` | Org to query. Default: the `sf` default target org |
| `--object` | Also report field-level Read/Edit on this object |
| `--format` | `text` (default) or `json` |

`<user>` resolution:

| Looks like | Rule |
|---|---|
| 15 or 18 characters starting with `005` | User Id |
| contains `@` | Username, case-insensitive |
| anything else | Exact display name; must match exactly one user |

Inactive users are included. No match exits 2. Several name matches exit 2 and list each candidate as `Name  Username  Id` so you can rerun with the username.

Output rules and exit codes are the same as `why`. Runtime errors from the `sf` CLI are surfaced with their name, for example `perms: INVALID_FIELD: …` or `perms: NamedOrgNotFound: …`. Failure to load object or field permissions is a partial result: the rest of the report is printed, the failure is listed in `errors`, a warning goes to stderr, and the exit code is 0. Failure to load the assignments is exit 1.

**Scope:** object and field permissions only. Sharing rules, roles, record ownership and other record-level access are not evaluated. The text output says so in its last line.

### JSON field reference

Top level (`PermissionsReport`):

| Field | Type | Meaning |
|---|---|---|
| `user` | object | `id`, `name`, `username`, `isActive`, `profile` |
| `assignments` | Assignment[] | Every permission set assigned to the user, including the profile-owned one |
| `overrides` | object | `modifyAllData` and `viewAllData`: source labels granting those system permissions. Reported, not applied to `objects` |
| `objects` | ObjectPerm[] | One per object with any permission row, sorted by name |
| `object` | string | The `--object` value; absent when not given |
| `fields` | FieldPerm[] | Always an array; populated only with `--object`, empty otherwise |
| `errors` | {section, message}[] | `objects` or `fields` when that query failed |

`Assignment`: `permSetId`, `label`, `isProfile`, `profileName`, `groupLabel` (the permission set group it came through, if any).

`ObjectPerm`: `sobject`; booleans `read`, `create`, `edit`, `delete`, `viewAll`, `modifyAll`; `sources` (every label granting anything on the object); `grants`: an object keyed `read`, `create`, `edit`, `delete`, `viewAll`, `modifyAll`, each a list of source labels. Every key is present; an empty list means not granted.

`FieldPerm`: `field` (API name without the object prefix); `read`, `edit`; `sources`; `grants` keyed `read` and `edit`.

Source labels are the permission set label, or `Profile: <name>` for the profile.

### Examples

Objects the user can delete:

```
sftui perms alex@acme.example --org prod --format json \
  | jq -r '.objects[] | select(.grants.delete | length > 0) | .sobject'
```

Every source granting Edit on Account:

```
sftui perms alex@acme.example --format json \
  | jq -r '.objects[] | select(.sobject=="Account") | .grants.edit[]'
```

Does this user have a system-wide override?

```
sftui perms alex@acme.example --format json \
  | jq -r '.overrides | to_entries[] | select(.value|length>0) | "\(.key): \(.value|join(", "))"'
```

Field-level view for one object, as text:

```
sftui perms alex@acme.example --object Account
```
