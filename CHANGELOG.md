# Changelog

All notable changes to the kinderopvangtoeslag calculator, newest first. This is the shared
history for humans, tools and models working on the same single-file app: **what** changed,
**when**, **why**, and how it was checked.

The format is loosely based on [Keep a Changelog](https://keepachangelog.com/). Dates are ISO 8601
(`YYYY-MM-DD`). The project has no version numbers yet, so dated milestones are used instead.

## How to update

1. Add your change under `[Unreleased]` at the top.
2. Write one bullet per user-visible change and say **why** it was made, not just what moved.
3. Note how it was verified (`node --check`, headless Chrome size, manual math) and any known gaps.
4. When the work is committed, add the short hash. When a batch ships, rename `[Unreleased]` to
   the date.
5. Record the tool or model in the metadata line — that is the point of keeping this in one place
   when different assistants touch the same file.

Keep entries short enough to scan. Link to `AGENTS.md` for domain rules and implementation details
instead of repeating them here.

## [Unreleased] · 2027 toeslag rates

`72d12bd` (merged into `main` as `b75e860`) · **Tool:** DeepSeek V4.1 Flash Free (OpenCode)

**Why:** the definitive 2027 toeslag table (Staatsblad 2026, 391) and the definitive 2027 maximum
hourly rates were published, and the app still calculated with 2026 amounts. From 1 January 2027 it
would have understated the allowance for every income group.

### Changed

- `MAX_RATE` to the 2027 maximum hourly rates: dagopvang € 11,60, BSO € 10,31, gastouder € 8,77
  (were € 11,23 / € 9,98 / € 8,49). The static `#max-rate-hint` fallback moved with it.
- `BRACKETS` to the 69-row 2027 table from bijlage I of the Staatsblad: the 96% band now runs to
  € 71.903 and the lowest percentage is 39,1% (was 36,5%). This is the main driver of the higher
  allowances; the 230-hour cap and the post-2023 decoupling from working hours are unchanged.
- Title, eyebrow and disclaimers now say 2027 in both languages, and the lowest-percentage warning
  text says 39,1%.

### Fixed

- The "lowest percentage" warning compared `pct <= 0.365`; it now compares against the last
  `BRACKETS` entry, so it cannot go stale when the table changes.

### Docs

- `README.md` (added on the remote in parallel) now describes 2027: title, maximum hourly rates,
  the 96% → 39,1% table and the "2027 constants". `docs/screenshot.png` was re-rendered so the
  README does not show last year's € 968,85.

### Known gaps

- The net-salary estimate still uses the 2026 payroll-tax constants (`incomeTax`, `generalCredit`,
  `labourCredit`): the definitive 2027 box-1 rates and heffingskortingen could not be verified from an
  official source during this update. `netNote` and the footer say this in both languages. Replace
  them when the 2027 amounts are published.

### Verified

- `node --check` on the extracted inline script.
- Headless Chrome dump of the rendered page with the documented defaults (per jaar, € 42.000 /
  € 30.000, 40/40 h, 95,33 h, € 12,91): toeslag € 1.057,17, eigen bijdrage € 173,54, net salary
  € 5.219,01, netto over € 5.045,47, percentage 95,6%, counted rate € 11,60, rate warning shown.
  Matches the independent hand calculation (`95,33 × 11,60 × 0,956`).
- Dutch and English renders at 500px width; English DOM shows `€1,057.17` / `95.6%` and the 2027
  strings.

## 2026-11-04 · Tabbed redesign and leave planning

`2a4fb13` · **Tool:** not recorded for the app changes; DeepSeek V4.1 Flash Free (OpenCode) for this
changelog

**Why:** The calculator had grown into one long page where inputs, planning and results competed
for attention. This pass makes the page easier to navigate, keeps the monthly outcome visible while
editing, and treats leave around a birth date as part of planning instead of a manual note.

### Added

- Three tabs — **Rekenen**, **Planning** and **Overzicht** — with keyboard navigation, `#planning` /
  `#overview` deep links and the active tab persisted in `localStorage['kot-tab']`.
- Sticky result bar on every tab showing allowance, own contribution and net result, plus a warning
  counter that jumps back to the calculation.
- Leave tracking card: enter the child's birth date and the leave parent to see used and remaining
  **geboorteverlof** (5 weeks, 70%, 6 months) and **ouderschapsverlof** (9 weeks, 70%, 1 year),
  including expiry dates.
- Leave-aware calendar: papadagen inside the birth-leave or parental-leave window are highlighted
  and counted against the entitlement.
- Papadag controls for both parents independently, with day buttons (0–4) and a paid percentage per
  parent.

### Changed

- The calendar opens on the month of the weekly-pattern start date and re-syncs when that date
  changes, when "Fill year" runs, or when a saved scenario is loaded; manual ‹ › navigation is left
  alone.
- "Apply" now selects the matching papadag day button instead of writing a free-form number.
- Layout and styling refreshed around the tabbed structure; the planning column stacks below 980px.

### Fixed

- Months starting on a Sunday no longer render a fully blank leading week row in the calendar.

**Verification:** `node --check` on the inline script passed. Headless Chrome at 1200×1500 rendered
the expected defaults: toeslag € 968,85, own contribution € 261,86, net over € 4.957,15. Not
re-checked in this pass: the 500px mobile layout and the forced-English render.

## 2026-11-03 · Weekly pattern, leave tracking and saved scenarios

`e15d378` · **Tool:** Claude Code

**Why:** A monthly calculator does not match how parents actually plan childcare. They think in
weekdays, around a birth date, and want to compare named arrangements without re-entering
everything.

### Added

- Weekly pattern panel for Mon–Fri (daycare / papadag / home), with a start date and "Fill year".
- Automatic leave type per papadag based on the child's birth date: birth leave within 6 months,
  parental leave within 12 months; the calendar legend and leave summary show both.
- Named scenarios that save the pattern, birth date, leave parent, papadag settings, inputs and
  results to `localStorage`; loading one restores the full state.

### Changed

- Calendar legend extended with leave colours; the calendar summary counts daycare and papadag
  days.
- Scenario management lives in the planning area, so saved arrangements sit next to the pattern
  and leave settings they capture.

## 2026-11-02 · Dutch/English language switch

`5934f0f` · **Tool:** not recorded

**Why:** The page was Dutch-only, which excluded English-speaking partners and made the domain
terms harder to review. A single dictionary also keeps future copy from drifting between screens.

### Added

- NL/EN switch in the header, persisted in `localStorage['kot-lang']` (Dutch remains the default).
- `I18N.nl` / `I18N.en` dictionaries and `t(key, vars)`, plus `data-i18n`, `data-i18n-html` and
  `data-label-key` hooks for the static markup.
- Locale-aware currency, percentage and number formatting; `parseNum` also accepts English
  grouping such as `42,000`.

### Changed

- All dynamic text (warnings, work note, papadag summary, scenario rows, table labels) now goes
  through the dictionary.
- Switching language reads input values with the old locale and rewrites them with the new one, so
  `42.000` ↔ `42,000` and `95,33` ↔ `95.33` keep their meaning.
- `document.title` and `<html lang>` follow the active language.

## 2026-11-02 · Mother's default working hours set to 40

`bd253fc` · **Tool:** not recorded

**Why:** The 36-hour default looked like an accidental part-time assumption and made the initial
allowance inconsistent with the 40-hour father. The defaults now describe two full-time parents.

### Changed

- `#work-mom` default and placeholder changed from 36 to 40 hours per week; the worked example in
  `AGENTS.md` updated to match.

## 2026-11-02 · Initial calculator

`6cb7ef0` · **Tool:** not recorded

**Why:** Give parents a transparent, local estimate of the 2026 kinderopvangtoeslag and what
childcare actually leaves them with, without a spreadsheet or a commercial calculator.

### Added

- Inputs for both parents' gross salary, working hours, care type, monthly childcare hours and
  hourly rate, with a per-month / per-year toggle that converts values instead of reinterpreting
  them.
- 2026 rules: 230 reimbursed hours per month per child, maximum hourly rates per care type, and the
  first-child percentage table (96% down to 36,5%).
- Estimated net salary per parent (box 1, algemene heffingskorting, arbeidskorting) and a net
  overview.
- Scenario comparison for fewer working hours (current, −4, −8) and a papadag what-if where only
  the papadag days are paid at the chosen percentage.
- Responsive layout that stacks tables on narrow screens, plus `AGENTS.md` with the domain rules,
  money flow, verification steps and yearly update checklist.
