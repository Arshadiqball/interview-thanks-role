# interview-thanks-role

Candidates thanking an interviewer without inventing a metric.

The note names the conversation and contains no number.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/interview-thanks-role
```

Manual:

```bash
cp -r skills/interview-thanks-role ~/.claude/skills/interview-thanks-role
```

## Command

```bash
python skills/interview-thanks-role/scripts/check.py check skills/interview-thanks-role/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
