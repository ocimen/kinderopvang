# Kinderopvangtoeslag Calculator 2026

A transparent, privacy-friendly calculator for the **Dutch kinderopvangtoeslag** (childcare
allowance) for 2026 — built as a single self-contained HTML page. Parents enter both gross
salaries, working hours, childcare hours and the hourly rate; the page shows the monthly
allowance, own contribution, estimated net salaries, and a comparison of working-hour
alternatives (including a **papadag** what-if).

No build step, no dependencies, no framework, no tracking: one `index.html` with inline CSS and
vanilla JavaScript. Everything runs locally in the browser — no data ever leaves the machine.

## Features

- **Rekenen (Calculate)** — gross salaries (per month or per year), working hours, care type
  (dagopvang / BSO / gastouder), childcare hours and hourly rate. Sticky result bar with monthly
  allowance, own contribution and net result, plus a warning counter.
- **Planning** — a weekday calendar to mark daycare / papadag / home days, driven by a weekly
  pattern with a start date and "Fill year". Papadag-aware of leave: days inside the birth-leave
  window (5 weeks at 70%, 6 months) or parental-leave window (9 weeks at 70%, 1 year) are counted
  against the entitlement based on the child's birth date.
- **Overzicht (Overview)** — estimated net salary per parent, a 3×3 scenario table comparing
  fewer working hours (current, −4, −8 per parent), and papadag what-if rows where only the
  papadag day(s) are paid at the chosen percentage.
- **Named scenarios** saved to `localStorage` that restore the full state.
- **NL/EN language switch**, persisted, with locale-aware number, currency and percentage
  formatting (41.234 ↔ 41,234 style inputs both work).

## 2026 rules applied

- Allowance = `min(hours, 230) × min(rate, maxRate) × percentage`.
- Maximum **230 reimbursed hours per child per month**.
- Maximum hourly rates: dagopvang € 11,23 · BSO € 9,98 · gastouder € 8,49.
- First-child percentage table by joint annual income: 96% down to 36,5%.
- **No working-hours cap** on reimbursed hours — the pre-2023 "140% rule" no longer exists.
  Working hours matter only for the *arbeidseis* (both parents must work/study).
- Own contribution = total cost − allowance.
- Net salaries are a **simplified 2026 payroll-tax estimate** (Box 1 rates, algemene
  heffingskorting, arbeidskorting). Pension premiums, IACK, holiday allowance and other employer
  deductions are not modelled — do not treat the numbers as exact payslip values.

## Run it

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server
# → http://localhost:8000
```

## Project layout

- `index.html` — the entire app (HTML + inline CSS + vanilla JS).
- `AGENTS.md` — domain rules, implementation notes and the annual update checklist.
- `CHANGELOG.md` — dated milestone history of user-visible changes.

## Verifying changes

There is no test suite. Typical checks:

```bash
# Syntax-check the inline script
python3 - <<'PY'
import re
html = open('index.html').read()
open('/tmp/kot.js', 'w').write(re.search(r'<script>(.*?)</script>', html, re.S).group(1))
PY
node --check /tmp/kot.js
```

Plus headless-Chrome renders and hand-checked defaults — see `AGENTS.md` for the full procedure
and the expected numbers.

## Updating for a new year

The allowance rules and tax constants change annually: refresh `MAX_RATE`, `BRACKETS`, the tax
constants, and the "2026" strings. Re-check the official values at
[belastingdienst.nl](https://www.belastingdienst.nl) / [rijksoverheid.nl](https://www.rijksoverheid.nl)
— see the checklist in `AGENTS.md`.

---

*Estimates only, not tax advice. Always verify against the official Belastingdienst tools.*
