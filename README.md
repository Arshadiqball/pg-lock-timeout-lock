# pg-lock-timeout-lock

People setting lock_timeout from the migration note.

The lock_timeout number is the one in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-lock-timeout-lock
```

Manual:

```bash
cp -r skills/pg-lock-timeout-lock ~/.claude/skills/pg-lock-timeout-lock
```

## Command

```bash
python skills/pg-lock-timeout-lock/scripts/check.py check skills/pg-lock-timeout-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
