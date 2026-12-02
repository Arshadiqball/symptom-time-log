---
name: symptom-time-log
description: "Checks a symptom log for time order and rejects a diagnosis. Use when preparing notes for a visit."
license: MIT
---

# Symptom times

Times increase. The notes do not name a diagnosis.

This is for People writing down when a symptom showed up, without naming a disease. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the entries with clock times in the order they happened.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "at": "06:40",
      "note": "Headache started"
    },
    {
      "at": "18:15",
      "note": "Headache returned"
    }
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

Show the log in time order.

Ask: Ship it, or change it?
