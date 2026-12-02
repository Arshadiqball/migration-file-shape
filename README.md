# migration-file-shape

People naming a migration file.

The filename is eight digits, an underscore, then lowercase words.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/migration-file-shape
```

Manual:

```bash
cp -r skills/migration-file-shape ~/.claude/skills/migration-file-shape
```

## Command

```bash
python skills/migration-file-shape/scripts/check.py check skills/migration-file-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
