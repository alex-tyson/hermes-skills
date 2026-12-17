# hermes-skills

A collection of [Hermes Agent](https://hermesagent.com) skills by alex-tyson.

## Install (works for every skill in this tap)
```
hermes skills tap add alex-tyson/hermes-skills
hermes skills install <skill-name>
```

## Skills

| Skill | What it does |
|---|---|
| [deductible-categorizer](skills/deductible-categorizer/) | Turns raw bank/card/PayPal exports into a tax-ready deductibles workbook: evidence-scored category suggestions, a REVIEW column, learned rules, duplicate scanning, final DETAILS + SUMMARY sheets. macOS/Linux. |

Each skill folder contains its own README with details and its `SKILL.md`.

## Privacy

Skills here are built to keep personal data off the internet: anything a
skill *learns* from your real usage (rule files, logs) is never committed —
each ships as a header-only `.example`, and the real filenames are blocked
in `.gitignore`. Where a skill optionally touches the network, it sends
anonymous, cleaned identifiers only, and only when you opt in.
