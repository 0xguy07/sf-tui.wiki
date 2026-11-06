# Safety and the Write Gate

sf-tui will not write to a production org unless you deliberately unlock it. Reads are never gated.

## What counts as a write

Three actions, all routed through a single gate:

1. Saving a record in the inline editor.
2. Executing anonymous Apex.
3. A real (non-dry-run) deploy.

Not gated: queries (regular and Tooling), dry-run deploys, test runs, log tail, and the Why tab.

## How an org is classified

Each org is classified once per session, when you select it.

| Class | Detected by |
|---|---|
| `SCRATCH` | `sf org list --json` lists it as a scratch org |
| `SANDBOX` | `Organization.IsSandbox = true` |
| `DEV` | `Organization.OrganizationType = 'Developer Edition'` |
| `PROD` | everything else, **including when classification fails** |

The gate fails closed: if sf-tui cannot tell what an org is, it treats it as production.

## Header badges

| Badge | Meaning |
|---|---|
| `PROD · LOCKED` (red) | Production; writes blocked (the default) |
| `PROD · UNLOCKED` (red, reversed) | Production, unlocked by you |
| `SANDBOX` (yellow) | Writes allowed |
| `SCRATCH` / `DEV` (dim) | Writes allowed |
| `<CLASS> · LOCKED` | A non-prod org locked by config or by **Lock writes** |
| `CLASSIFYING…` | Still checking; writes are blocked until it finishes |

A blocked write shows: `Blocked: <org> is locked. ctrl+k → Unlock writes for this session.`

## Unlocking

**For this session:** press `ctrl+k`, choose **Unlock writes for this session**, then type the org's alias (or its username if it has no alias). The unlock lasts until you quit and is never saved. **Lock writes** re-locks the org mid-session.

**Permanently**, or to protect a shared sandbox: add the org to `config.json` in the [config directory](Configuration-and-Data), keyed by **username** (aliases change):

```json
{
  "orgs": {
    "admin@acme.com":     { "writes": "unlocked" },
    "admin@acme.com.uat": { "writes": "locked" }
  }
}
```

If `config.json` cannot be parsed, or contains a `writes` value other than `locked` or `unlocked`, **every org stays locked** until you fix it. A message at startup tells you so.

## Confirmation prompts

Protected orgs are production orgs plus any org whose config says `locked`. Even when unlocked, writes ask first:

| Action | Protected org | Unprotected org |
|---|---|---|
| Real deploy | type the org's name | `y/n` |
| Record save | `y/n` naming the org | runs immediately |
| Anonymous Apex | `y/n` naming the org | runs immediately |

## Why it works this way

The gate exists because a terminal UI is fast: one `ctrl+s` is all it takes to change data. Making production read-only by default means a slip is a blocked action and not an incident.
