---
name: verify-cli-sync
description: Use when a change touches src/ui-ux-pro-max/data/, src/ui-ux-pro-max/scripts/, or src/ui-ux-pro-max/templates/, or before publishing uipro-cli, to confirm cli/assets/ mirrors the source of truth.
allowed-tools: [Bash, Read]
---

# Verify CLI asset sync

`cli/assets/{data,scripts,templates}/` is a snapshot of `src/ui-ux-pro-max/{data,scripts,templates}/`. The copy is manual (see CLAUDE.md "Sync Rules"), so any edit to the source can leave the shipped CLI stale. Publishing a stale `cli/assets/` ships wrong data to every `uipro init` user.

## Check

Run each pair. Every line of output is a drift and must be resolved before the check passes:

```bash
diff -rq src/ui-ux-pro-max/data      cli/assets/data
diff -rq src/ui-ux-pro-max/scripts   cli/assets/scripts
diff -rq src/ui-ux-pro-max/templates cli/assets/templates
```

Silent output on all three = in sync. Report the check as passed.

## Fix

For each pair that reported drift, re-run the sync command from CLAUDE.md:

```bash
cp -r src/ui-ux-pro-max/data/*      cli/assets/data/
cp -r src/ui-ux-pro-max/scripts/*   cli/assets/scripts/
cp -r src/ui-ux-pro-max/templates/* cli/assets/templates/
```

Then re-run the three `diff -rq` commands. If any still reports drift, investigate — do not paper over it by force-copying in the other direction. `src/ui-ux-pro-max/` is the source of truth; `cli/assets/` is the derived copy. Never edit `cli/assets/` to resolve a mismatch.

Deletions in the source are a special case: `cp -r` only adds and overwrites, so a file removed from `src/` still lingers in `cli/assets/`. When `diff -rq` reports `Only in cli/assets/...`, delete that path from `cli/assets/` explicitly.

## Report

State one of:

- `verify-cli-sync: in sync` — all three diffs were silent.
- `verify-cli-sync: fixed <N> drift(s)` — list what drifted and what you copied or removed.
- `verify-cli-sync: unresolved drift in <path>` — the fix step didn't clear it; hand back to the human with the exact `diff -rq` output.
