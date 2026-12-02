---
name: interview-thanks-role
description: "Checks a thank-you note so it names the role and contains no new number. Use after an interview."
license: MIT
---

# Interview thanks

The note names the conversation and contains no number.

This is for Candidates thanking an interviewer without inventing a metric. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the draft. Do not add a number, a dose, or a diagnosis.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "anchor": "editor conversation",
  "fact": "with Nia",
  "draft": "Thank you for the editor conversation with Nia."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft. Add any real number yourself after the check, from the bottle, card, or form.

Ask: Ship it, or change it?
