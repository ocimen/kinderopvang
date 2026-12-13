# AGENTS.md

## Project

Single-page **kinderopvangtoeslag calculator for 2027**. Parents enter gross salaries, working
hours, childcare hours and an hourly rate; the page shows the monthly allowance, own contribution,
net salaries, and a comparison of working-hour alternatives (including a papadag scenario).

- One file: `index.html` (HTML + CSS in `<style>` + vanilla JS in `<script>`).
- No build step, no dependencies, no framework, no package manager.
- UI copy is Dutch; code and comments are a mix of English/Dutch. Keep new UI text Dutch.
- Open `index.html` directly or run `python3 -m http.server` from this folder.

## Changelog

`CHANGELOG.md` is the shared history across tools and models. Add an entry under `[Unreleased]` for
every user-visible change: what changed, why, how it was verified, and the tool/model when relevant.
Add the commit hash once the work lands. Keep the newest entry at the top.

## Domain rules (2027)

These are deliberate and verified against official sources; do not "simplify" them away.

- **Allowance** = `min(hours, 230) × min(rate, maxRate) × percentage`.
- Max reimbursed hours: **230 per child per month** (`MAX_HOURS_PER_MONTH`).
- Max hourly rates (`MAX_RATE`, 2027): dagopvang **€ 11,60**, BSO **€ 10,31**, gastouder **€ 8,77**.
  Source: definitieve maximum uurprijzen 2027 (3,32% indexatie).
- Percentage table (`BRACKETS`): joint annual income → first-child percentage, 96% down to **39,1%**.
  The array is `[upperBound, percentage]`; the last bound is `Infinity`. Source: Staatsblad 2026, 391
  (`Besluit kinderopvangtoeslag`, bijlage I, in force 1 January 2027). The 96% band now runs to
  € 71.903 and the table has 69 rows, so do not rebuild it from the old 2026 shape.
- The "lowest percentage" warning compares against `BRACKETS[BRACKETS.length - 1][1]`, not a
  hardcoded 36,5%/39,1%, so it survives the next table revision.
- **The 140%-rule no longer exists.** Since 1 January 2023 working hours do not cap the number of
  reimbursed hours (Belastingdienst: "Het maakt niet uit hoeveel uur u per maand werkt"). The only
  hourly caps are the contract hours and the 230-hour limit. Working hours still matter for the
  **arbeidseis** (both parents must work/study) and for the number of months worked.
- Own contribution = total cost − allowance. `Netto over` = net salary − own contribution.

## Net salary estimate

`incomeTax`, `generalCredit`, `labourCredit`, `netFromGross` implement a simplified **2026** payroll
tax. The 2026 constants are still in place while the app shows 2027 toeslag figures: the definitive
2027 heffingskortingen/box-1 rates were not available in a verifiable official source when the 2027
toeslag table landed, and the UI says so explicitly (`netNote`, footer). Replace them together with
the year switch once the 2027 amounts are published, and update those two strings in both languages.

- Box 1: 35,75% up to € 38.883 · 37,56% up to € 78.426 · 49,50% above.
- Algemene heffingskorting: max € 3.115, phased out from € 29.736 at 6,398%.
- Arbeidskorting: 2026 build-up/phase-out schedule, max € 5.685.
- Calculated annually on `monthly × 12`, then divided by 12.

**Known exclusions** (documented in the UI): pension premium, IACK, holiday allowance/13th month,
other employer deductions. Do not present these numbers as exact payslip values.

## Implementation notes

State and money flow:

- `period` (`'maand' | 'jaar'`, default `'jaar'`) is a display unit only. `monthlyIncome(id)` always
  returns a monthly amount. Switching the toggle **converts** the input values (×12 or ÷12); it must
  not reinterpret them, otherwise the calculated income silently changes.
- `workRate` stores salary per weekly hour; `lastWork` stores the previous hours. When hours change,
  `scaleSalary` rewrites the salary from the remembered rate. Editing a salary calls `syncRate` to
  re-anchor that rate. Do not replace this with repeated percentage math — it drifts.
- `renderScenarios` builds the comparison table: three options per parent (current, −4, −8 hours,
  floored at 0), 3×3 = 9 rows, current row first and marked "huidig". Salaries scale with the hours;
  childcare hours and rate stay constant. If a scenario has 0 working hours for a parent, its
  toeslag is forced to 0 (arbeidseis).
- Papadag (`papaParent`, `papa-days`, `papa-pct`, default vader / 1 day / 70%): hours become
  `current hours × (1 − days/5)`. Only the papadag day(s) are paid at the given percentage, so
  salary = `current gross × (1 − (days/5) × (1 − pct/100))` — one day at 70% keeps 94% of the
  monthly salary, two days keep 88%. Never apply the percentage to the whole salary. The row is
  inserted right after the current scenario, uses the reduced income for both the toeslag
  percentage and the net salary, keeps costs unchanged, and is hidden when `days = 0` or the
  resulting hours are 0. Days are clamped to 0–4, percentage to 0–100. The papadag never alters
  the main result or the net overview; it is a what-if only.
- Calendar (`calState`, `calRender`, `calCycle`, `calCounts`, `calApply/calClear`): a month grid
  showing only weekdays (Mon–Fri) with ‹ › navigation, opening on the month of the weekly-pattern
  start date (`#pattern-start`) and falling back to the current month. Changing that date,
  "Fill year" and loading a scenario re-sync the visible month (`calSyncToPatternStart`); manual
  ‹ › navigation is not overridden. Clicking a weekday cycles none → daycare → papadag → home
  (`.daycare` / `.papa` / `.home` styles). Day marks
  are stored per ISO date in `calState` — `'YYYY-MM-DD'` → `'daycare' | 'papa' | 'home'`. "Apply"
  (`#cal-apply`) counts the marked daycare days in the visible month, multiplies by `#cal-hours`
  (default 8) and writes that into `#hours`; the counted papadag days select the matching day button
  (clamped to 0–4). It then calls `calculate()`, so the calendar drives the numbers. "Clear month"
  (`#cal-clear`) deletes the marks for the visible month. `calRender()` re-renders the grid and is
  called from `applyLanguage()` so the month label and weekday header follow the language. The grid
  is built from the month's workdays with blank cells only before the first weekday, so there is
  never a fully blank week row (e.g. a month starting on a Sunday).
- `parseNum` accepts both Dutch and English input: comma decimals, `.`/`,` thousands separators,
  `€` and spaces. A lone comma is a decimal, unless the value looks like English grouping
  (`42,000` → 42000) while the page is in English.
- Currency/percent formatting: `Intl.NumberFormat`, locale `nl-NL` or `en-GB` (`euro`, `pctFmt`,
  `numFmt`, rebuilt by `rebuildFormatters()`).

Language (NL/EN):

- Every UI string lives in `I18N.nl` / `I18N.en` at the top of the script. `t(key, vars)` looks a
  key up in the active language and replaces `{placeholders}`. Never hardcode Dutch text in
  `calculate()` or `renderScenarios()` — route it through `t()` and add the key to **both** tables.
- Static markup is translated by `applyLanguage()`: `data-i18n="key"` (textContent),
  `data-i18n-html="key"` (innerHTML, used for the footer), `data-label-key="key"` (the `data-label`
  used by the stacked mobile layout).
- `lang` defaults to `nl`, is persisted in `localStorage['kot-lang']`, and drives
  `document.documentElement.lang`, `document.title` and the formatters.
- On a language switch the input fields are read with the *old* locale first, then rewritten by
  `formatInput()` (`42.000` ↔ `42,000`, `95,33` ↔ `95.33`). Reading them after the switch
  reinterprets the numbers.
- Dutch domain terms stay recognisable in English (`papadag`, `arbeidseis`, `gastouder`, `BSO`), with
  an English gloss where it helps.

UI conventions:

- Three tabs (`calculate`, `planning`, `overview`) live in `.tabs`; `setTab()` owns the active
  panel, `aria-selected`/`tabindex` and `localStorage['kot-tab']`. A valid `#planning` /
  `#overview` hash only wins when nothing is stored (replaceState throws on `file://`).
  Switching tabs scrolls back to the tab bar when it is off-screen.
- `.result-bar` is the sticky summary on every tab and is written from `calculate()`.
  `#rb-warn` shows the number of warnings and jumps to the calculation;
  `syncStickTop()` keeps the sticky result card (`--stick-top`) below the bar.
- Tabs: **Rekenen** (inputs + result card), **Planning** (calendar + leave/pattern/scenarios in a
  sidebar, one column below 980px), **Overzicht** (net overview + what-if scenarios, collapsed
  methodology in `<details>`).
- CSS variables in `:root`; cards use `.card`, results use `.result-card`.
- Responsive: `.app` and `.plan-grid` become one column at 860px / 980px. The tables
  (`data-label` attributes) reflow into stacked per-row lists at 820px — keep `data-label` in sync
  when adding columns.
- Results are sticky on desktop; warnings appear in `#warnings`, the working-hours note in
  `#work-note`.
- Keep the page self-contained. Do not add CDNs, build tooling or external assets.

## Verifying changes

There is no test suite. Verify with:

1. Syntax check the inline script:
   ```bash
   python3 - <<'PY'
   import re
   html = open('index.html').read()
   open('/tmp/kot.js', 'w').write(re.search(r'<script>(.*?)</script>', html, re.S).group(1))
   PY
   node --check /tmp/kot.js
   ```
2. Spot-check math by hand or by running the script in a Node `vm` with a stubbed `document`
   (`getElementById` returning `{ value, textContent, innerHTML, style, addEventListener,
   querySelectorAll, classList }`). Defaults: **per jaar** selected, € 42.000/€ 30.000 (=
   € 3.500/€ 2.500 p/m), 40/40 hours, 95,33 h, € 12,91 — expected toeslag € 1.057,17, own
   contribution € 173,54, net salary € 5.219,01, net over € 5.045,47 (2027 toeslag: 95,6% of
   95,33 × € 11,60). The default rate is above the dagopvang maximum (€ 11,60), so the rate warning
   is expected on load.
3. Render with headless Chrome (minimum window width on macOS is 500px):
   ```bash
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu \
     --hide-scrollbars --screenshot=/tmp/shot.png --window-size=1200,1500 "file://$PWD/index.html"
   ```
4. Check the English version by forcing the language and dumping the rendered DOM:
   ```bash
   sed "s/  let lang = 'nl';/  let lang = 'en';/" index.html > /tmp/kot-en.html
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu \
     --dump-dom "file:///tmp/kot-en.html" | grep -c "€"   # sanity check: page renders
   ```
   The screenshot at 500px is the one to check for wrapped labels and the language switch.

## Updating for a new year

Replace all of: `MAX_RATE`, `BRACKETS`, the tax constants in `incomeTax` / `generalCredit` /
`labourCredit`, the year in the title, eyebrow, and disclaimers (`docTitle`, `eyebrow`, `netNote`,
`footer` in both `I18N.nl` and `I18N.en`, plus the static markup copies). Re-check the maximum
hourly rates and the toeslag table at belastingdienst.nl / rijksoverheid.nl — they change annually.
Do not reintroduce the pre-2023 hours coupling. The 2027 table comes from Staatsblad 2026, 391; the
border rows shift every year, so copy all rows instead of assuming the 2026 layout.

## Known caveats

- The main calculation shows a warning for 0 working hours but still computes an allowance; the
  scenario table forces the allowance to 0 in that case. Leave the warning in place, and resolve the
  discrepancy in favour of the arbeidseis if you touch this logic.
- The scenario table's salary for the current row may differ by a euro from the net overview if a
  salary with cents was typed manually (scenario salaries are rounded to whole euros).
- Holiday allowance is not included anywhere; real toeslag income is higher, so real allowances may
  be slightly lower than shown.
