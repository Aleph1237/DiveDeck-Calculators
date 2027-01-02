# DiveDeck Website Roadmap — Site-Wide Improvements

**Document:** `WEBSITE_ROADMAP.md`
**Created:** 2026-12-27
**Scope:** Entire DiveDeck-Calculators website (all pages)
**Companion doc:** `WEIGHT_CALCULATOR_FIXES.md` (per-calculator fixes)

---

## Site Inventory

| Page | Location | On GitHub? | Has Header? | Has Nav? |
|---|---|---|---|---|
| Home / Index | `index.html` | ✅ | ✅ | n/a (is the hub — has 9 links) |
| Tank Air Time Calculator | `Planning_Calculators/Scuba_Tank_Air_Time_Calc.html` | ✅ | ✅ | ✅ |
| NDL Calculator | `Planning_Calculators/NDL_Calculator.html` | ✅ | ✅ | ✅ |
| Nitrox Gas Mix Planner | `Planning_Calculators/Nitrox_Gas_Mix_Planner.html` | ✅ | ✅ | ✅ |
| Repeat Group Calculator | `Planning_Calculators/Repeat_Group_Calculator.html` | ✅ | ✅ | ✅ |
| SAC/RMV Calculator | `Planning_Calculators/SAC_RMV_Calculator.html` | ✅ | ✅ | ✅ |
| Air Sharing Calculator | `Situational_Calculators/Air_Sharing_Calculator.html` | ✅ | ✅ | ✅ |
| Thermal Protection Estimator | `Situational_Calculators/Thermal_Protection_Estimator.html` | ✅ | ✅ | ✅ |
| Unit Converter | `Situational_Calculators/Unit_Converter.html` | ✅ | ✅ | ✅ |
| Weight Calculator | `Situational_Calculators/Weight_Calculator.html` | ✅ | ✅ | ✅ |

---

## 🟢 #5 — Site-Wide ARIA Accessibility Pass

**Status: ✅ COMPLETE — all 10 pages done and verified byte-perfect on GitHub (2027-01-01).**

- **Problem:** No page had `aria-*` attributes (tracked per-page in
  `WEIGHT_CALCULATOR_FIXES.md` fix #6, but it's really a site-wide concern).
- **Fix applied:** One pass across all pages: `<main>` wrapper, `role="region"` +
  `aria-labelledby` on panels/cards, `for=` on every label, `aria-label` on selects/
  inputs/toggle groups, `aria-pressed` (statically AND kept in sync via JS) on toggle
  buttons, `aria-live="polite"` on dynamic result areas.
- **Verification discipline:** each push was downloaded from GitHub raw and diffed
  byte-by-byte against the local file (CRLF→LF normalized). All 10 matched exactly.

---
| Scuba Calc (diver image) | `The_Weird_Lab/scuba_calculator_with_diver.html` | ❌ local only (permanent) | ❌ | n/a |
| Scuba Calc (Rin image) | `The_Weird_Lab/scuba_calculator_with_Rin.html` | ❌ local only (permanent) | ❌ | n/a |

---

## 🔴 #1 — Site-Wide Navigation Bar (HIGHEST PRIORITY)

**Status: ✅ COMPLETE — all 9 calculator pages live on GitHub.**

- **Problem:** No calculator page has any link back to the home index. Once a user
  opens a calculator, the only way out is the browser back button. This breaks the
  site flow on GitHub Pages and makes the calculators feel like dead ends.
- **Impact:** Poor UX on every single page; users can't discover sibling calculators.
- **Fix (per page):** Add a styled "← All Calculators" pill link as the first element
  inside each page's `<header>`, pointing to `../index.html` (one level up for pages in
  subfolders). Hover state brightens the pill.

### Reference implementation (Weight Calculator, commit pending)

```html
<a class="home-link" href="../index.html">← All Calculators</a>
```

```css
.home-link {
  display: inline-block;
  margin-bottom: 10px;
  color: rgba(255,255,255,0.9);
  text-decoration: none;
  font-size: 0.8rem;
  font-weight: 600;
  padding: 6px 14px;
  border: 1px solid rgba(255,255,255,0.35);
  border-radius: 20px;
  transition: all 0.2s;
}
.home-link:hover { background: rgba(255,255,255,0.15); color: #fff; }
```

### Rollout checklist

- [x] `Situational_Calculators/Weight_Calculator.html` — first implementation
- [x] `Planning_Calculators/Scuba_Tank_Air_Time_Calc.html`
- [x] `Planning_Calculators/NDL_Calculator.html`
- [x] `Planning_Calculators/Nitrox_Gas_Mix_Planner.html`
- [x] `Planning_Calculators/Repeat_Group_Calculator.html`
- [x] `Planning_Calculators/SAC_RMV_Calculator.html`
- [x] `Situational_Calculators/Air_Sharing_Calculator.html`
- [x] `Situational_Calculators/Thermal_Protection_Estimator.html`
- [x] `Situational_Calculators/Unit_Converter.html`
- [x] ~~Decide fate of `The_Weird_Lab/` pages~~ — **DECIDED: keep local only, never published** (see #4)

**Note:** All subfolder pages use the same relative depth (`../index.html`). The index
itself doesn't need this link. If any page ever moves folders, only its href changes.

---

## 🟠 #2 — Index Page: Missing SAC/RMV Link

**Status: ✅ COMPLETE — card added and pushed to GitHub.**

- **Problem:** `index.html` linked to 8 calculators but omitted
  `Planning_Calculators/SAC_RMV_Calculator.html`, which exists and is live.
- **Impact:** The SAC/RMV calculator was undiscoverable from the home page.
- **Fix applied:** Card added to the Planning Calculators section, matching the
  existing card style (icon 🧮, title, one-line description).

---

## 🟡 #3 — Consistent Footer Across Pages

**Status: ✅ COMPLETE — all 10 pages updated and pushed to GitHub.**

- **Problem:** Footers varied in structure and wording; some pages lacked the brand line.
- **Fix applied:** Every page (index + all 9 calculators) now uses a unified footer:
  - `<footer class="site-footer">` wrapper with a top border separator
  - Page-specific **Disclaimer** paragraph (kept each page's tailored warning text)
  - Optional **extra info** paragraph (formulas / data sources, where applicable)
  - Brand line: "DiveDeck Calculators · Built with 🤿" — on calculator pages the brand
    name is a link back to `../index.html` (second way home besides the header pill)
- Index page keeps its full-width tinted background variant; calculator pages use the
  compact centered variant. Same fonts, colors, and structure otherwise.

---

## 🟢 #4 — The_Weird_Lab Pages: Publish or Archive?

**Status: ✅ DECIDED — keep local only, permanently.**

- **Decision (2026-12-27):** The two experimental pages (`scuba_calculator_with_diver.html`,
  `scuba_calculator_with_Rin.html`) stay on this machine and will NOT be uploaded to GitHub.
- No header/nav/footer work needed for them; they are excluded from all site-wide passes
  (nav #1, footer #3, accessibility #5).
- They remain unlinked from `index.html` (already the case).

---



## Suggested Execution Order

1. ~~**#1 Navigation**~~ — ✅ complete (all 9 calculator pages)
2. ~~**#2 Index SAC/RMV link**~~ — ✅ complete
3. ~~**#3 Footer consistency**~~ — ✅ complete
4. ~~**#4 Weird Lab decision**~~ — ✅ decided: local only, never published
5. ~~**#5 Accessibility pass**~~ — ✅ complete (all 10 pages, verified byte-perfect)

---

## Progress Log

| Date | Change | Commit |
|---|---|---|
| 2026-12-27 | Roadmap document created | (local) |
| 2026-12-27 | Weight Calculator: nav link added (#1) | [`29f709f`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/29f709fa0b4b1af03b39460b12a9cc4370939651) |
| 2026-12-27 | Scuba Tank Air Time Calc: nav link added (#1) | [`3fa22de`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/3fa22de108e5d74701d206beee0cc0c7f6ad6641) |
| 2026-12-27 | Nav button moved to left side of header (both pages) | [`b9103c8`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/b9103c8758198e16f6bf3cd7272d49b244981b61), [`1037256`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/10372566bbb9b1c979f2f8264f08830cf701e481b61) |
| 2026-12-27 | NDL, Nitrox, Repeat Group nav links (#1) | [`e39b582`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/e39b582), [`db3cace`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/db3cace), [`910d8fb`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/910d8fb) |
| 2026-12-27 | Air Sharing + Thermal Protection nav links (#1) | [`65cfd3c`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/65cfd3c), [`03c1864`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/03c1864) |
| 2026-12-27 | Unit Converter nav link (#1) + SAC/RMV card on index (#2) | [`4e88b86`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/4e88b86), [`fc98bc0`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/fc98bc0) |
| 2026-12-27 | Consistent site-footer pass across all 10 pages (#3); Weird Lab decided local-only (#4) | [`560eb10`](https://github.com/Aleph1237/DiveDeck-Calculators/commit/560eb10), manual upload for Unit Converter + Weight Calculator |
| 2026-12-27 | **Roadmap complete** — all items #1–#4 done, #5 (ARIA) remaining | — |
| 2027-01-01 | **#5 ARIA pass complete** — index [`a83f2c1`], Air Time `2d94e6b`, NDL `de76804`, Nitrox/RepeatGroup/SAC-RMV (earlier commits), Air Sharing, Thermal Protection `c89ae93`, Unit Converter `58d2d46`, Weight Calculator `4dab595` — all verified byte-perfect via raw-URL download + diff | multiple |
| 2027-01-01 | New sections proposed: Rebreathers, Special Gases (Heliox/Trimix), Technical Diving, Altitude & Environment | (planning) |
| 2027-01-01 | Added #6–#10 section plans with full calculator lists and recommended build order | — |

---

## 🌀 #6 — Rebreather Calculators (`Rebreather_Calculators/`)

**Status: 📋 PLANNED — not started.**

*Sources: TDI rebreather courses, NOAA Advanced Diving Manual (closed-circuit chapter), xeric/Shearman CCR training.*

| # | Calculator | Description |
|---|---|---|
| 1 | **Diluent Gas Planner** | Calculates required diluent volume for a given ppO₂ at depth — the classic "how much O₂ do I need to carry" question for CCR/DCC/CRS transitions. Every rebreather course teaches this; open-circuit→CCR transition planning depends on it. |
| 2 | **Scrubber Duration Estimator** | Estimates scrubber life from CO₂ production rate (workload × metabolic rate) vs. scrubber canister capacity. The #1 unknown for new CCR divers; NOAA manual covers CO₂ tolerance tables. |
| 3 | **Loop Volume & Gas Demand** | Calculates breathing gas volume per minute at depth from loop volume + ppO₂ setpoint — helps estimate consumption for bailout planning. Critical for "how long will my open-circuit bailouts last" questions. |
| 4 | **Cylinder Duration on CCR** | Given cylinder size/fill and ppO₂ setpoint, estimates duration accounting for the fact that CCR gas use is *not* like open-circuit RMV. Rebreather divers often misestimate this — they breathe from a much smaller effective volume per breath. |
| 5 | **Bailout Gas Planner** | Calculates minimum bailout requirements for a two-person team at a given depth (the "1/3 rule adapted for CCR" — each diver carries enough for both to ascend). TDI tech rules; NOAA manual has the standard formulas. |

---

## 🧪 #7 — Special Gases (`Special_Gases/`)

**Status: 📋 PLANNED — not started.**

*Sources: TDI Helitrox/Tech Nitrogen courses, NOAA Saturation Diving Manual, BSAC Advanced Nitrox/Trimix.*

| # | Calculator | Description |
|---|---|---|
| 1 | **Heliox Mixer** | Given target O₂% and He%, calculates blend ratios for hypoxic mixes (e.g., O₂ 10/He 90, O₂ 15/He 85). Helitrox is the entry point to deep diving; TDI teaches manual blending math. |
| 2 | **Trimix Mixer** | Calculates O₂/He/N₂ blend for a target ppO₂ and ppN₂ at a given depth — the full tech mix equation. The core equation every tech diver must be able to do by hand. |
| 3 | **Equivalent Narcotic Depth (END) Calculator** | Given a trimix/helitrox mix, calculates END so you can compare narcosis risk to air depths. TDI's "narcosis equivalent" concept; NOAA manual has the table. |
| 4 | **Gas Density Checker** | Calculates working gas density (WGD) at depth — the real limit on deep air/mix diving (work of breathing, CO₂ retention). The modern limiter instead of END; NOAA saturation manual uses WGD tables. |
| 5 | **Deco Gas Planner** | Given a decompression schedule, calculates the O₂% needed for each stop (e.g., O₂ 50 at 18 m, O₂ 100 at 6 m). Every tech/deco dive needs this; TDI deco planner teaches it. |
| 6 | **Hypoxic Mix Checker** | Validates a mix is safe to breathe: ppO₂ within range for depth, CNS exposure limits, MOD check. Safety-critical; the "is this mix breathable?" question before every deep dive. |

---

## 🔬 #8 — Technical Diving (`Technical_Diving/`)

**Status: 📋 PLANNED — not started.**

*Sources: TDI/Tech diving standards, NOAA Commercial Diving Manual, PADI TecDeep.*

| # | Calculator | Description |
|---|---|---|
| 1 | **Deco Stop Planner** | Given NDL exceeded time, generates a staged deco schedule with depths/times (simplified Bühlmann ZH-L16 or NOAA tables). The big one — tech divers need quick deco planning; NOAA manual has the tables. |
| 2 | **Gas Management Calculator** | Turn pressure, rule of thirds adapted for stage bottles, reserve calculations for staged gas. TDI stage bottle management rules. |
| 3 | **Ascent Rate Planner** | Calculates safe ascent rates for deep dives (slower than recreational — NOAA/TDI recommend 9–10 m/min or less from depth). Deep ascents need controlled rates to avoid DCS; often overlooked. |
| 4 | **Oxygen Exposure Tracker** | CNS % oxygen toxicity clock + pulmonary O₂ tolerance units (OTUs) for repeated exposures. Tech divers on high-O₂ deco need this; NOAA has OTU tables. |
| 5 | **Stage Bottle Planner** | Given a dive profile, calculates how many stage bottles and what sizes are needed for the full gas plan. Core tech diving planning skill. |

---

## ⛰️ #9 — Altitude & Environment (`Altitude_Environment/`)

**Status: 📋 PLANNED — not started.**

*Sources: NOAA Diving Manual (altitude diving chapter), PADI Altitude Diving, SDI altitude course.*

| # | Calculator | Description |
|---|---|---|
| 1 | **Altitude Dive Planner** | Adjusts NDL/no-decompression limits for altitude (sea level vs. 1000 m+); NOAA has specific altitude tables. Altitude diving changes everything — NDLs shrink dramatically. |
| 2 | **Fly-Dive Interval Calculator** | Calculates minimum pre-flight surface interval after a dive (DAN/NOAA recommendations). Safety-critical for divers who fly; often miscalculated. |
| 3 | **Cold Water Exposure Risk** | Extends the Thermal Protection Estimator with cold-water-specific risks: hand/foot numbness, dexterity loss, gas viscosity changes. Cold water diving has unique physiology; NOAA manual covers it. |
| 4 | **Fresh vs. Salt Water Buoyancy Adjuster** | Calculates weight/buoyancy differences between fresh and salt water (already partially in Weight Calculator, but a dedicated tool could cover tank/BCD variations). Divers moving between lakes/ocean need this; simple but useful. |

---

## 🎯 #10 — Nitrox Advanced (`Nitrox_Advanced/`)

**Status: 📋 PLANNED — not started.** *Extends the existing Nitrox Gas Mix Planner.*

*Sources: TDI Advanced Nitrox, NOAA nitrox guidance.*

| # | Calculator | Description |
|---|---|---|
| 1 | **Enriched Air NDL Table Generator** | Generates full NDL tables for common EAN mixes (EAN32, EAN36, EAN40) at various depths. The existing planner does single-depth; a table generator is more useful for planning. |
| 2 | **O₂ Exposure Calculator** | Given a dive profile on nitrox, calculates %O₂ exposure and OTUs. Advanced nitrox divers need this for repeated exposures. |
| 3 | **Blending Air/Oxygen Calculator** | Given tank size and target %, calculates how much air and O₂ to add (the "partial pressure blending" method). Practical skill for nitrox blending; TDI teaches the formula. |

---

## 🚀 Recommended Build Order (new sections)

Priority order for building #6–#10, based on request frequency and how well-defined the math is:

| Priority | Calculator | Section | Rationale |
|---|---|---|---|
| 1 | **Heliox Mixer** | #7 Special Gases | Most requested tech calculator; math is well-defined (TDI teaches it) |
| 2 | **Trimix Mixer** | #7 Special Gases | Companion to Heliox Mixer; the full tech mix equation |
| 3 | **Deco Stop Planner** | #8 Technical Diving | Biggest value-add, though needs careful sourcing of tables/formulas |
| 4 | **Diluent Gas Planner** | #6 Rebreather Calculators | Fills a genuine gap; few sites have these |
| 5 | **Scrubber Duration Estimator** | #6 Rebreather Calculators | Pairs with Diluent Gas Planner for complete CCR planning |
| 6 | **Altitude Dive Planner** | #9 Altitude & Environment | NOAA has clear tables for this |
| 7 | Everything else | — | As demand grows |
