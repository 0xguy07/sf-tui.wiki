# Scripting and JSON

Four commands run without the TUI, for scripts, CI jobs, `jq` pipelines and AI agents: [`why`](#why), [`perms`](#perms), [`compare`](#compare) and [`limits`](#limits). All are read-only and never touch the [write gate](Safety-and-the-Write-Gate).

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

### Comparing two users

```
sftui perms <userA> --diff <userB> [--org] [--object X] [--format text|json]
```

Both users resolve with the rules above; naming the same user on both sides (even via different identifiers) exits 2. The output lists assignments only on one side, Modify/View All Data overrides that differ, and one row per (object, permission) — or (field, permission) with `--object` — where the users differ in grant or in the sources granting it. `sameGrant: true` marks rows where both have the permission from different sources. Identical users produce no rows and `different: false`. No exit-code gate.

JSON (`PermissionsDiff`): `a`, `b` (users); `assignments {onlyA, onlyB}` (source labels, compared by permission set Id); `overrides [{name, a, b, sameGrant}]`; `objects` and `fields` as `[{name, perm, a, b, sameGrant}]` sorted by name then permission order, with every source list sorted; `object`; `notCompared` (sections skipped because one side failed to load them — a failure on one side invalidates that section rather than reading as "B lacks X"); `different`; `errors` with sections prefixed `a:` / `b:`.

Permissions B is missing:

```
sftui perms alex@acme.example --diff bob@acme.example --format json \
  | jq -r '.objects[] | select(.b|length==0) | "\(.name) \(.perm)"'
```

Same access, different reason:

```
sftui perms alex@acme.example --diff bob@acme.example --format json \
  | jq -r '.objects[] | select(.sameGrant) | "\(.name) \(.perm): A \(.a|join("+")) / B \(.b|join("+"))"'
```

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

## compare

`sftui compare` answers "did these two orgs drift?" The same diff code drives the Compare tab.

### Synopsis

```
sftui compare <orgA> <orgB> [--object <SObject> | --fields [--custom-only]] [--exit-code] [--refresh] [--format text|json]
```

| Flag | Meaning |
|---|---|
| `--object X` | Field-level diff for one object. Mutually exclusive with `--fields` |
| `--fields` | Field-level diff for every object present on both sides (4 concurrent describes) |
| `--custom-only` | With `--fields`: only custom objects (`__c`, `__mdt`, `__e`, `__x`, `__b`, …) |
| `--exit-code` | Exit `3` when `different` is true |
| `--refresh` | Bypass the 24-hour sobject-list and describe caches |
| `--format` | `text` (default) or `json` |

Both orgs are required and must differ; "only in A" means present in the first org only. `--object` is matched case-insensitively; a name present in neither org exits 1, as does an object whose describe failed on a side so nothing could be compared. Without `--object` or `--fields` the compare is object-level only: one `sf sobject list` per org, so it finishes in a second or two. Field-level diffs cost one `sf sobject describe` per object per org (~1–2 s each, cached for 24 hours), so use `--custom-only` for whole-org CI checks.

### Exit codes

Same as the other commands, plus `3`: differences were found and `--exit-code` was given. Under `--fields`, a describe that fails on one side is a partial result (section error, warning on stderr, that object skipped) and does not count as drift. `--exit-code` gates on one-sided objects of any kind plus field changes in the compared objects; `--custom-only` narrows the field-level pass, not the gate.

A CI step:

```yaml
- run: sftui compare uat prod --fields --custom-only --exit-code
```

**Scope:** objects and their fields (type, length, required, updateable, createable, custom, formula, references, active picklist values). Validation rules, flows, permission sets, layouts and record types are not compared.

### JSON field reference

Top level (`SchemaDiff`):

| Field | Type | Meaning |
|---|---|---|
| `a`, `b` | object | `org`, `sobjects` (count), `cached` (served from the on-disk cache) |
| `objects` | ObjectState[] | `name`, `custom`, `state` ∈ `only-a`, `only-b`, `both`; sorted by name |
| `fieldLevel` | bool | A field-level pass ran (`--object` or `--fields`) |
| `object` | string | The canonical `--object` name; absent otherwise |
| `fields` | ObjectFieldDiff[] | One per object compared at field level; empty otherwise |
| `summary` | object | `onlyA`, `onlyB`, `both`, `objectsCompared`, `objectsChanged` |
| `different` | bool | Any one-sided object, or any field-level difference |
| `errors` | {section, message}[] | `describe-a:<X>` / `describe-b:<X>` when a side could not be described or the object is absent there |

`ObjectFieldDiff`: `sobject`; `onlyA`, `onlyB` (each `{name, type}` where `type` is the compact label, e.g. `string(80) [custom]`); `changed` (`{name, attrs}` with lines like `length: 80 → 255`, `picklist values differ`); `same` (count of identical fields); `different`.

### Examples

Objects that exist only in the second org:

```
sftui compare uat prod --format json \
  | jq -r '.objects[] | select(.state=="only-b") | .name'
```

What changed on one object:

```
sftui compare uat prod --object Widget__c --format json \
  | jq -r '.fields[] | select(.sobject=="Widget__c") | .changed[] | "\(.name): \(.attrs|join("; "))"'
```

Gate on drift without the text output:

```
sftui compare uat prod --fields --custom-only --format json | jq -e '.different | not' > /dev/null
```

## limits

`sftui limits` prints every API limit with its usage, highest first, and can fail when any limit is at or above a threshold. The same parser drives the Limits tab.

### Synopsis

```
sftui limits [--org <alias|username>] [--warn <percent>] [--format text|json] [--timeout <d>]
```

| Flag | Meaning |
|---|---|
| `--org`, `-o` | Org to query. Default: the `sf` default target org |
| `--warn N` | Whole number 1–100. Exit `3` when any limit's `pct` ≥ N |
| `--format` | `text` (default) or `json` |

Without `--warn` the command exits 0 on success. Exit codes 1 and 2 are as for the other commands. Soft limits in overage (`remaining` below zero) show above 100 % and breach any threshold.

A cron line:

```
sftui limits --org prod --warn 80 || notify "Salesforce limits"
```

### JSON field reference

| Field | Type | Meaning |
|---|---|---|
| `org` | string | The org queried |
| `limits` | LimitUsage[] | `name`, `max`, `remaining`, `used`, `pct` (0–100, one decimal). Sorted by `pct` descending, then name. `used` clamps to 0 when Salesforce reports `remaining > max`; `max 0` gives `pct 0` |
| `warn` | int | The `--warn` threshold; absent when not given |
| `breached` | string[] | Names with `pct` ≥ `warn`, compared on the displayed one-decimal `pct` (89.96 % rounds to 90.0 and breaches `--warn 90`); `[]` otherwise |
| `errors` | [] | Always empty for `limits` (one call, no partial results); present so every command shares the same top-level shape |

### Examples

Limits at or above 80 %:

```
sftui limits --org prod --format json \
  | jq -r '.limits[] | select(.pct >= 80) | "\(.name) \(.pct)%"'
```

How many limits breached the threshold:

```
sftui limits --org prod --warn 90 --format json | jq '.breached | length'
```

The single most-used limit:

```
sftui limits --org prod --format json | jq -r '.limits[0].name'
```
