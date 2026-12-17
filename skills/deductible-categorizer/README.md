# deductible-categorizer

Turns raw bank/card/PayPal exports into a tax-ready deductibles workbook:
suggested categories with evidence-based confidence scores, a REVIEW column
for anything uncertain, learned rules from your corrections, duplicate
scanning, and final DETAILS + SUMMARY sheets. macOS/Linux; needs Python +
openpyxl (a local venv is auto-created on first run).

## Privacy by design
Transaction data never leaves your machine. The only optional network use
is an anonymous merchant-name search you explicitly enable
(`Web lookup: on`) — cleaned business names only, never amounts, dates,
locations, people's or clients' names.

## Install
```
hermes skills tap add alex-tyson/hermes-skills
hermes skills install deductible-categorizer
```

## First run
```
Use the deductible-categorizer skill. Run mode. Tax year 2027.
Workbook: /full/path/to/workbook.xlsx
I'm located in <your metro area>. Web lookup: on   # both optional
```
Ask the agent to open `templates/user_howto.html` for a plain-English guide.

## Notes
- `references/merchant_rules.csv.example` is header-only by design: rules
  are personal transaction history. Each user builds their own automatically
  by reviewing — every corrected or vetoed row is saved for next year.
- The skill never decides tax treatment; totals go to your accountant.
