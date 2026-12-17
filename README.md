# Hermes Skills

A collection of [Hermes Agent](https://hermesagent.com) skills by alex-tyson.

## Install: run in terminal
```
hermes skills tap add alex-tyson/hermes-skills
hermes skills install <skill-name>
```
Or manual: copy the skill's folder from `skills/` into `~/.hermes/skills/`.

## Skills

| Skill | What it does |
|---|---|
| [deductible-categorizer](skills/deductible-categorizer/) | Saves time for freelancers with mixed income who use business deductions: turns raw bank/card/PayPal/Amazon exports into a tax-ready deductibles workbook. macOS/Linux. |

Each skill folder contains its own README with full details and its `SKILL.md`.

## Privacy by design
Transaction and other personal data never leaves your machine. Where a skill
uses the network at all, it is opt-in and sends anonymous, cleaned identifiers
only — never amounts, dates, locations, people's or clients' names. Anything a
skill *learns* from your real usage (rule files, logs) is never committed
here: each ships as a header-only `.example`, and the real filenames are
blocked in `.gitignore`.
