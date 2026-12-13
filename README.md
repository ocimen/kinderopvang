# Kinderopvangtoeslag Calculator 2027

A transparent, privacy-friendly calculator for the **Dutch kinderopvangtoeslag** (childcare
allowance) for 2027 — built as a single self-contained HTML page. Parents enter both gross
salaries, working hours, childcare hours and the hourly rate; the page shows the monthly
allowance, own contribution, estimated net salaries, and a comparison of working-hour
alternatives (including a **papadag** what-if).

No build step, no dependencies, no framework, no tracking: one `index.html` with inline CSS and
vanilla JavaScript. Everything runs locally in the browser — no data ever leaves the machine.

![Screenshot of the calculator: inputs on the left, the monthly outcome card on the right, with a
sticky result bar showing allowance, own contribution and net result.](docs/screenshot.png)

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

## 2027 rules applied

- Allowance = `min(hours, 230) × min(rate, maxRate) × percentage`.
- Maximum **230 reimbursed hours per child per month**.
- Maximum hourly rates (2027): dagopvang € 11,60 · BSO € 10,31 · gastouder € 8,77.
- First-child percentage table by joint annual income: 96% down to **39,1%** (definitive 2027 table,
  Staatsblad 2026, 391).
- **No working-hours cap** on reimbursed hours — the pre-2023 "140% rule" no longer exists.
  Working hours matter only for the *arbeidseis* (both parents must work/study).
- Own contribution = total cost − allowance.
- Net salaries are a **simplified 2026 payroll-tax estimate** (Box 1 rates, algemene
  heffingskorting, arbeidskorting). The definitive 2027 tax amounts are not used yet, so net salary
  can differ from a 2027 payslip. Pension premiums, IACK, holiday allowance and other employer
  deductions are not modelled — do not treat the numbers as exact payslip values.

## Why a single HTML file

This is a deliberate design decision, not an accident:

- **Privacy by construction.** The calculator handles salaries and childcare costs, both at home
  and via the website. Shipping the app — not the data — is the only role of the hosting server:
  the browser downloads the file once, and every calculation, saved scenario and setting stays on
  the user's machine. No requests, no analytics, no backend to trust.
- **Runs anywhere.** No build step, no CDN, no framework runtime: the file works opened directly
  via `file://`, from a USB stick, or on GitHub Pages. "Double-click the file" is the whole
  deployment story, so the same artifact serves the local copy and the hosted one.
- **Cheap to maintain and audit.** Everything an interested parent needs to check the math —
  markup, styles, logic, and the 2027 constants — is in one readable file with no dependencies to
  update and no supply chain to trust. A non-developer can open it, read the percentage table and
  verify the rules against the Belastingdienst.
- **Low-friction annual updates.** Each January only a handful of constants change (max hourly
  rates, percentage table, tax credits). Updating one file with no tooling keeps the yearly
  refresh a five-minute edit instead of a release cycle.

The trade-offs are accepted knowingly: no component framework, no tests, and everything in one
namespace — fine at this code size. The conventions that keep `index.html` maintainable are
documented in `AGENTS.md`; the rule there is simply: *"Keep the page self-contained. Do not add
CDNs, build tooling or external assets."*

## Run it

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server
# → http://localhost:8000
```

## Project layout

- `index.html` — the entire app (HTML + inline CSS + vanilla JS).
- `docs/screenshot.png` — the screenshot shown above.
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
constants, and the year in the title, eyebrow and disclaimers. Re-check the official values at
[belastingdienst.nl](https://www.belastingdienst.nl) / [rijksoverheid.nl](https://www.rijksoverheid.nl)
— see the checklist in `AGENTS.md`.

---

*Estimates only, not tax advice. Always verify against the official Belastingdienst tools.*
