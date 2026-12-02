---
name: catalog-item-request
description: "Checks an equipment request against the catalog. Use when asking for a headset, a laptop, or another catalog item."
license: MIT
---

# Catalog request

The item is in the catalog.

This is for People ordering equipment from an approved catalog. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the allowed list from the source document, then the items you want to keep.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed": [
    "headset",
    "laptop stand",
    "keyboard",
    "webcam"
  ],
  "picked": [
    "headset",
    "laptop stand",
    "keyboard"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the kept items. Anything not on the source list stays off.

Ask: Ship it, or change it?
