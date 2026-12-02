# symptom-time-log

People writing down when a symptom showed up, without naming a disease.

Times increase. The notes do not name a diagnosis.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/symptom-time-log
```

Manual:

```bash
cp -r skills/symptom-time-log ~/.claude/skills/symptom-time-log
```

## Command

```bash
python skills/symptom-time-log/scripts/check.py check skills/symptom-time-log/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
