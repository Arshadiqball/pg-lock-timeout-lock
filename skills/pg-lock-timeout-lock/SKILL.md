---
name: pg-lock-timeout-lock
description: "Checks that lock_timeout is the number in the migration note. Use when writing a migration preamble."
license: MIT
---

# lock_timeout

The lock_timeout number is the one in the note.

This is for People setting lock_timeout from the migration note. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "note lock timeout 1500",
  "anchor": "lock timeout",
  "draft": "Set lock timeout to 1500."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
