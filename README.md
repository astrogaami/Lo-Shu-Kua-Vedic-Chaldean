# ✦ Numerology Suite Pro — Lo Shu · Kua · Vedic · Chaldean

A single-file, browser-based numerology workbench that turns a birth date (and
optional name) into a **full, styled, exportable report** — combining Lo Shu grid,
Chaldean, Vedic (Driver/Conductor), and Feng Shui Kua systems into one accuracy-audited tool.

Three tools in one screen:

- 👤 **Personal Report** — the complete life reading
- 🔍 **Number Checker** — audit any phone / flat / vehicle / bank / date / business name
- ❤️ **A vs B Compatibility** — full numerological match between two people

No installation, no server, no account. Open the HTML file and it runs entirely in the browser.

---

## Why this tool exists

Most numerology apps give a shallow, one-system readout. This suite is built to be a
**practitioner's working instrument**:

1. **Four systems, cross-referenced.** Instead of a single "life path number," it reads a
   chart through Vedic **Driver & Conductor**, the **Lo Shu grid** (present, missing, and
   repeated numbers), the **Chaldean** compound values, and the Feng Shui **Kua** direction
   system — and lets them inform one another (e.g. missing Lo Shu numbers partially supplied
   by the Driver or Conductor).

2. **Accuracy-audited calculation.** Several common numerology-app bugs are explicitly fixed
   in the code — the Lo Shu grid is built from **birth-date digits only** (not padded with the
   Driver/Conductor), the **Personal Year respects the birthday cut-off**, the **Kua year uses
   the Feb-4 solar boundary**, and there's an optional **before-sunrise** correction that shifts
   the whole date to the previous day. These are the details that separate a real reading from a toy.

3. **Decisions, not just descriptions.** The Number Checker is the heart of the practical value:
   it scores any number a person is about to *choose* — a new SIM, a flat, a number plate, a
   bank account, a launch date, a business name — against their own chart, with clear Do / Avoid
   guidance. Numbers are treated as an operating manual, not a fixed fate.

4. **Timing built in.** Every report includes a **7-day power dashboard**, a **Personal Month**,
   a **daily tip**, and a **life timeline** of 9-year planetary cycles, so guidance is tied to
   *when* to act.

5. **Client-ready output.** Clean report with the practitioner's name, designation, and
   signature, plus one-click **PDF** (full styled fidelity) or **PNG** (shareable) export.

---

## The three tools

### 👤 Personal Report
From name + date of birth (plus optional place, time, gender, focus area), it generates:

- **Driver (Mulank)** and **Conductor (Bhagyank)** with their ruling planets
- **Lo Shu grid** — present, **missing**, and **repeated** numbers, with plane/arrow analysis
  (Mind / Soul / Physical rows; Action / Will / Result columns) and 40-day remedies for gaps
- **Kua number** with auspicious/inauspicious directions, element, colour, and sleep/desk guidance
- **Personal Year / Personal Month** (birthday-adjusted) with a **Lucky Guide**
  (colours, what to wear, lucky items, foods, and what to avoid this year)
- **Life Timeline** — the 9-year planetary cycles, marking past / active / future
- **Journey reading** — the Driver × Conductor combination interpreted as a life arc
- **Career** guidance, **conflict** pairings with remedies, and a **holistic summary**
- Optional Golden Yog (4-5-6) and Silver Yog (2-5-8) detection

### 🔍 Number Checker
Enter any value and pick a type — **Phone · Flat · Vehicle · Bank · Date · Business** — and it returns:

- The **single** (reduced) and **compound** number, with its planet and meaning
- A **compatibility score (0–100)** against the person's Driver/Conductor chart
- **Alphanumeric handling** — flat numbers (`402B`) and number plates (`MH01AB1234`) mix
  Chaldean letter values with digits automatically
- **Phone tail** analysis (the last four digits read separately)
- **Business-name** Chaldean compound value with name-correction hints
- Per-type **Do / Avoid** advice tuned to that person's ideal and avoid numbers

### ❤️ A vs B Compatibility
Two names + two dates + a relationship type (**Romantic / Business / Friendship / Family**)
produces a full cross-match: personality, life-path alignment, and practical guidance.

---

## How to use it

1. **Open** `LoShu_Numerology_report_v1.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. On the home screen, pick one of the three tools.
3. **Personal Report:** enter name and date of birth (the only required fields), then optionally
   place, time, focus area, gender (for Kua), the before-sunrise toggle, and your practitioner
   name / designation / signature. Click **✦ Generate Report**.
4. Explore the report — tap through the **7-day dashboard** to see any day's score and guidance.
5. **Export** with the **⎙ Export Report** button:
   - **Save as PDF** — captures the full styled report (recommended for clients).
   - **Download as PNG** — a canvas render, good for quick sharing.
6. Use **← Edit** to adjust inputs, or the top-left **←** to return home and switch tools.

> **Tip:** In the Personal Report you can pre-load numbers to analyse (comma-separated) in the
> *Numbers to analyse* field, or use the standalone **Number Checker** for one-off audits.

---

## Input notes

- **Date of birth** drives everything; name is optional but enables the Chaldean/name layers.
- **Before sunrise?** — if set to *Yes*, the entire birth date is shifted to the **previous
  calendar day** for all calculations (traditional day-boundary rule).
- **Kua number** needs gender; the Kua year uses the **Feb 4** solar-year boundary, and the
  traditional Kua-5 substitution is applied (male 5 → 2, female 5 → 8).
- **Chaldean values** are used for all letters (business names, alphanumeric flats/plates),
  and numbers are reduced to a single digit while preserving the **compound** value for
  interpretation (10–52 compound meanings included).

---

## Tech & privacy

- **One HTML file.** All logic, interpretation tables, remedies, and styling are embedded —
  no framework, no build step.
- **Runs fully in the browser.** Nothing is sent anywhere; all calculation is local.
- **No persistence.** Nothing is stored between sessions — generate and then **export** (PDF/PNG)
  anything you want to keep.
- **PDF export** uses the browser's own print-to-PDF (best fidelity). **PNG export** is a
  hand-drawn canvas render of the report cards (lighter, for sharing).
- Uses the **Inter** web font and Tabler icon classes; the core report works offline once loaded.

---

## Systems & references at a glance

| Layer | What it reads |
|-------|---------------|
| **Driver (Mulank)** | Reduced birth-day number → ruling planet & core nature |
| **Conductor (Bhagyank)** | Reduced full-date number → life-path/destiny energy |
| **Lo Shu Grid** | Present / missing / repeated 1–9, with plane & arrow analysis |
| **Kua (Feng Shui)** | Direction, element, colour, sleep/desk orientation |
| **Chaldean** | Letter & compound values for names, flats, plates, business |
| **Personal Year / Month** | Birthday-adjusted timing + Lucky Guide |
| **9-Year Cycles** | Life timeline of planetary periods |

---

## A note on use

Built as a practitioner's aid and a gift to the numerology community. As the report's own
footer states: this is provided **for guidance and reflection only** — it is not medical,
legal, financial, or psychological advice, and important decisions deserve your own judgment
and qualified professionals.

---

## License

MIT

## Credits

Built and maintained by **Astrogaami**.
