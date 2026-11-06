# Recipes

Task-oriented walkthroughs. Key names are in [Keybindings](Keybindings).

## What can this user actually see, and why?
1. `alt+6` (Permissions), choose the user.
2. Read the object permission grid. Each cell says which permission set or the profile grants it.
3. Press `f` on an object to switch to field-level permissions.

Use this before adding a permission set. The answer is often "they already have it from somewhere else".

## Why did this field change?
1. Run a query for the record in `alt+1`, then press `w` on its row. (Or open `alt+0` and paste the Id.)
2. Press `ctrl+r` to trace it.
3. Find the save in the timeline that changed the field. Check the badge: `AUTO` means an automated process, `INTEG` an integration, `GUEST` a guest user.
4. Look at the automation list for that field. Automation is shown in order of execution, so the last writer wins. Press `i` if you suspect something inactive.
5. `ctrl+o` on an automation opens it in Setup.

Field history must be enabled for the field to show up in the timeline. The Why tab can only show what Salesforce tracked.

## Did my sandbox drift from production?
1. `alt+9` (Compare), select the first org and press `ctrl+r`.
2. Select the second org and press `ctrl+r` again.
3. Scan the sobject-level diff, then press `enter` on a row for the field-level diff.
4. `c` clears and lets you compare another pair.

## Run tests and find uncovered lines
1. `alt+7`, select classes with `space`.
2. `ctrl+r` to run.
3. Read the uncovered line numbers listed under each red class.

## Safely preview a deploy
1. `alt+8`, review the preview of what would deploy, delete or conflict.
2. `ctrl+r` for a dry-run.
3. Only then `ctrl+d`. On a protected org you type the org name to confirm.

## Edit one record without leaving the terminal
1. Query the record in `alt+1`.
2. `enter` on the row, edit fields, `ctrl+s` to save.
3. On a protected org you'll be asked to confirm and the org is named in the prompt. On a locked org the save is blocked. See [Safety and the Write Gate](Safety-and-the-Write-Gate).

## Find an object or field quickly
`alt+2`, then either press `/` to filter or just start typing to jump to the first name that matches.

## Prototype Apex and see the debug log
`alt+4`, write code, `ctrl+r`. The compile or runtime status and the debug log appear in the output pane. For a structured view of a longer log, use `alt+3` with `ctrl+i`.
