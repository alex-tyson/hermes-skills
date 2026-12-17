# Hermes Skills — tax deductible categorizer

A collection of Hermes Agent skills. Currently one:

## deductible-categorizer
This skill saves time for freelancers with mixed income who use business deductions.

Turns raw bank/card/PayPal/Amazon exports into a tax-ready deductibles workbook:
suggested categories with evidence-based confidence scores, a REVIEW column
for anything uncertain, learned rules from your corrections, duplicate
scanning, and final DETAILS + SUMMARY sheets. macOS/Linux.

**Privacy by design:** transaction data never leaves your machine. The only
optional network use is an anonymous merchant-name search you explicitly
enable (`Web lookup: on`) — cleaned business names only, never amounts,
dates, locations, people's or clients' names.

### Install: run in terminal
```
hermes skills tap add <yourname>/hermes-skills
hermes skills install deductible-categorizer
```
Or manual: copy `skills/deductible-categorizer/` into `~/.hermes/skills/`.

### First run: in Hermes
```
Use the deductible-categorizer skill. Run mode. Tax year: 2026, 2027 etc.
Workbook: /full/path/to/workbook.xlsx
I'm located in <your metro area>. Web lookup: on   
# both optional
```
Ask the agent to open `templates/user_howto.html` for a plain-English guide.

### Notes
- `references/merchant_rules.csv.example` is header-only by design: rules
  are personal transaction history. Each user builds their own automatically.
- Needs Python + openpyxl (skill auto-creates a local venv).
