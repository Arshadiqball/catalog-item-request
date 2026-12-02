# catalog-item-request

People ordering equipment from an approved catalog.

The item is in the catalog.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/catalog-item-request
```

Manual:

```bash
cp -r skills/catalog-item-request ~/.claude/skills/catalog-item-request
```

## Command

```bash
python skills/catalog-item-request/scripts/check.py check skills/catalog-item-request/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
