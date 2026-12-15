# MGS-UP-03 — Browser UI Variable Binding + Dropdown Regression Investigation

**Project:** Prompt Library Engine v2.5.5  
**Task type:** Investigation only — no code changes  
**Classification:** **G. Unresolved** — actual browser symptom could not be reproduced because no browser runtime was available.  
**Report date:** 2026-12-11

## 1. Executive Summary

No real browser was available in the workspace, so the Customize Prompt UI could not be opened and the reported “all dropdowns show identical options” symptom could not be reproduced. Browser-specific evidence—including actual `data-var`, DOM `id`, selected option, rendered `<option>` values, console output, switching, custom entry, reset, and cache behavior—is therefore **NOT TESTED**.

Static source tracing shows that the renderer loops over each variable object and emits options from that object’s own `v.options`; it writes that variable’s name into `data-var`. The earlier MGS-UP-02 parser-level investigation reported six distinct expected arrays from Wedding Prompt #1 and #2. Neither observation proves what a browser actually rendered.

**No root cause is confirmed. No correction is proposed as a code patch.** The next step is a browser reproduction with DOM evidence, followed by a minimal fix only if a specific fault is demonstrated. This report does not claim Browser PASS.

## 2. Environment and Version Details

| Item | Recorded value |
|---|---|
| Branch | `arena/365be56f-prompt-library-engine-v2-5-5` |
| HEAD commit | `46f94f5a13dd42f40f506b480f8628d419e28401` (`Add variable options investigation report`) |
| Engine file | `Prompt Library Engine v2.5.5.html` |
| Engine SHA-256 | `c88994bcd1f26b416326f745b6fbc642d08882d30daa37c94ff24259a214b494` |
| Engine file vs HEAD | Identical SHA-256; working tree was clean at inspection start. |
| v5.1 template | `prompt-library-template-v5.1.md` |
| Template SHA-256 | `113098bbb685ce90cf5b2d26a53574e5fd5e25e5754d2ef920c9efc9a6d9b23a` |
| v5.0 uploaded backup | `/tmp/arena-coding-uploads/prompt-library-template-v5.0 (4).md`; not modified |
| v5.0 backup SHA-256 | `5749d39415362677b45c04d0c6b2d274d92bceeada2f764aac73fdf43d1491fd` |
| Browser URL / served file | None. The Engine was inspected as a local source file only; it was not opened in a browser. |

The complete MGS-UP-02 report and complete v5.1 template were read. The Wedding fixture was inspected from `main` at commit `3b35c741bab918902f31dbc0bd1db7e3e2c3af01` and matched the fixture used by MGS-UP-02.

## 3. Workspace Safety Verification

- Initial Git status: clean on the active branch; no pre-existing staged, unstaged, or untracked workspace changes were present at this task’s start.
- No stash, reset, checkout, formatter, cleanup, or package installation was used.
- The Engine, v5.1 template, v5.0 backup, and Wedding fixture were not edited.
- A read-only `git fetch` of `main` was used to identify the exact Wedding fixture revision; this updated Git’s `FETCH_HEAD` metadata only, not the working tree.
- After the investigation, the only new workspace deliverable is this report. No commit or push was performed.

## 4. Browser Availability

**Browser testing status: NOT TESTED.** Environment discovery found:

- Chromium / Chromium Browser: not found
- Google Chrome: not found
- Firefox: not found
- Playwright / Playwright Core: unavailable
- Puppeteer / Puppeteer Core: unavailable
- Selenium WebDriver / Python Selenium: unavailable
- jsdom: unavailable
- Browser or driver processes: none found
- Local DevTools/WebDriver debug ports checked (`9222`, `9223`, `4444`): none listening
- Project-specific browser test files/configuration: none found

No browser, browser package, or test environment was installed. Node/parser evidence is not presented as browser evidence.

## 5. Engine Source Identification

**Exact file inspected:** `/home/user/Prompt-Library-Engine-v2.5.5/Prompt Library Engine v2.5.5.html`  
**Source commit:** `46f94f5a13dd42f40f506b480f8628d419e28401`  
**SHA-256:** `c88994bcd1f26b416326f745b6fbc642d08882d30daa37c94ff24259a214b494`

The tracked Engine file matched HEAD at inspection time. The remote Engine URL was not opened by a browser, so no browser-loaded version/hash can be recorded.

## 6. Loaded Library Identification

**Browser-loaded library:** None; browser unavailable.  
**Static fixture inspected:** `Wedding-Edit-Prompts.md`, from `main` commit `3b35c741bab918902f31dbc0bd1db7e3e2c3af01`, read-only temporary copy `/tmp/Wedding-Edit-Prompts.md`.

- Size: 3,011 lines; 214,847 bytes
- SHA-256: `750e16e36c70f999af5028b74f61fc1b092e2c92b3d4ca1fbe22c98ab5c4e45a`
- Prompt #1 title: `Professional Bridal Portrait Skin Retouching Prompt`
- Prompt #2 title: `Wedding Couple Photo Natural Glow Enhancement Prompt`

This identifies the fixture content examined, **not** a claim that it was loaded into an Engine UI.

## 7. Prompt #1 DOM Results

**DOM test status: NOT TESTED.** No browser DOM was available. The expected values below are from the library source; actual DOM observations were not collected.

| Variable | Expected options from fixture | Actual `data-var` | Actual DOM `id` | Actual `<option>` values/labels | Selected option | Custom Value / Reset |
|---|---|---|---|---|---|---|
| `BRIDE LOOK` | classic bridal / modern minimal / reception glam | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| `EYE DETAIL` | soft kohl eyes / nude eye makeup / smoky reception eyes | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| `LIGHTING MOOD` | warm tungsten glow / soft window light / diffused flash | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |

## 8. Prompt #2 DOM Results

**DOM test status: NOT TESTED.** No browser DOM was available. The expected values below are from the library source; actual DOM observations were not collected.

| Variable | Expected options from fixture | Actual `data-var` | Actual DOM `id` | Actual `<option>` values/labels | Selected option | Custom Value / Reset |
|---|---|---|---|---|---|---|
| `COUPLE OUTFIT` | red lehenga and sherwani / ivory gown and tuxedo / pastel saree and kurta | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| `GLOW FINISH` | soft golden hour / candlelight warm / clean studio glow | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| `BACKDROP TYPE` | floral stage / palace courtyard / open garden lawn | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |

## 9. Variable-to-Dropdown Mapping

**Confirmed by static source inspection only; not confirmed against rendered DOM.**

In `varControlsInner(p, anchor)`, the code loops through `an.vars`, reads `v.name` and `v.options`, and builds each select from that same `v.options`. The select’s `data-var` is generated from that variable’s name. With the current call’s `anchor` value (`panel`), the source pattern implies these IDs for the supplied names:

| Variable | Source-inferred `data-var` | Source-inferred `id` |
|---|---|---|
| BRIDE LOOK | `BRIDE LOOK` | `var-panel-BRIDE_LOOK` |
| EYE DETAIL | `EYE DETAIL` | `var-panel-EYE_DETAIL` |
| LIGHTING MOOD | `LIGHTING MOOD` | `var-panel-LIGHTING_MOOD` |
| COUPLE OUTFIT | `COUPLE OUTFIT` | `var-panel-COUPLE_OUTFIT` |
| GLOW FINISH | `GLOW FINISH` | `var-panel-GLOW_FINISH` |
| BACKDROP TYPE | `BACKDROP TYPE` | `var-panel-BACKDROP_TYPE` |

These are source-derived predictions, **not actual DOM observations**. Within each of the two supplied prompts, the three names sanitize to distinct IDs. The renderer displays one selected prompt card at a time, so these six controls are not rendered together as a single prompt’s controls.

## 10. Actual Options Comparison

| Prompt / variable | Expected source options | Actual browser options | Result |
|---|---|---|---|
| #1 `BRIDE LOOK` | classic bridal / modern minimal / reception glam | NOT TESTED | NOT TESTED |
| #1 `EYE DETAIL` | soft kohl eyes / nude eye makeup / smoky reception eyes | NOT TESTED | NOT TESTED |
| #1 `LIGHTING MOOD` | warm tungsten glow / soft window light / diffused flash | NOT TESTED | NOT TESTED |
| #2 `COUPLE OUTFIT` | red lehenga and sherwani / ivory gown and tuxedo / pastel saree and kurta | NOT TESTED | NOT TESTED |
| #2 `GLOW FINISH` | soft golden hour / candlelight warm / clean studio glow | NOT TESTED | NOT TESTED |
| #2 `BACKDROP TYPE` | floral stage / palace courtyard / open garden lawn | NOT TESTED | NOT TESTED |

MGS-UP-02 records a prior **parser-level** test with separate expected arrays. That is useful parser evidence, but it cannot establish the options actually rendered in a browser and is not counted as a browser PASS here.

## 11. Rendering and DOM Investigation

Static trace of the current source:

- `cardHTML(p, L)` inserts `customizePanel(p)` for the currently selected prompt (`2521–2547`).
- `customizePanel(p)` passes that prompt’s own analyzed variable list to `varControlsInner(p, 'panel')` (`2704–2721`).
- `varControlsInner()` loops each `v`; when it emits a select, it iterates `v.options` directly for the option markup (`2676–2701`). No first-variable options array is visibly reused in this code.
- The `data-var` value uses `v.name`, while `id` uses that name with non-alphanumeric characters replaced by underscores (`2686–2695`). The six fixture names do not collide under that transformation.
- `renderLibraryTab()` replaces the selected library-body content with `cardHTML(p, L)` and wires delegated variable controls (`2419–2474`). The lazy preview path does the same once its callback completes (`2399–2409`).

This code review does not inspect real `<select>` nodes, browser normalization, CSS presentation, or a browser console. Rendering cause remains unverified.

## 12. Event and State Investigation

Static source trace:

- `pkey(p)` scopes state by `libId + '|' + uid` (`1521`).
- `valuesFor(p)` starts with an entry for each variable name and merges saved values from that prompt’s `S.custom[pkey(p)]` (`1671–1676`). It concerns selected values, not the options array.
- Delegated `change` and `input` handlers read `control.dataset.var`, update matching input controls by that same name, call `setVar(p, name, value)`, and rerender (`2723–2753`).
- `setVar()` stores under the prompt key and exact variable name, then marks UI sections dirty and calls `render()` (`2755–2762`).
- Reset’s `clearvars` action deletes only that prompt’s custom-value and custom-mode entries, then rerenders (`3676`).
- The inspected code keeps `S.custom` in app memory; no variable-options persistence to LocalStorage was identified. The preset has separate LocalStorage handling.

These paths appear scoped in source, but no interaction test confirmed that one change leaves other controls untouched or that prompt switching restores state correctly.

## 13. Browser Console Findings

**Status: NOT TESTED.** No browser console was available. No claim is made about runtime console errors or warnings.

## 14. Regression Test Results

All listed tests require actual browser interaction and use only the required status vocabulary.

| Test | Required behavior | Status |
|---|---|---|
| TEST 01 — Prompt #1 Initial Rendering | Each of the three dropdowns displays its own expected options. | **NOT TESTED** |
| TEST 02 — Prompt #2 Initial Rendering | Each of the three dropdowns displays its own expected options. | **NOT TESTED** |
| TEST 03 — Cross-variable Isolation | Changing `BRIDE LOOK` leaves other Prompt #1 options and selections intact. | **NOT TESTED** |
| TEST 04 — Reverse Isolation | Changing `EYE DETAIL` / `LIGHTING MOOD` leaves the other Prompt #1 variable intact. | **NOT TESTED** |
| TEST 05 — Prompt Switching | Switching #1 → #2 → #1 retains each prompt’s correct options and values. | **NOT TESTED** |
| TEST 06 — Custom Value | A custom value affects only its own variable. | **NOT TESTED** |
| TEST 07 — Reset to Original | Reset restores original values/options as specified. | **NOT TESTED** |
| TEST 08 — Repeated Rendering | Repeated opening/rendering adds no duplicate/stale controls or IDs. | **NOT TESTED** |
| TEST 09 — Console Errors | No variable-rendering/selector/state errors or warnings. | **NOT TESTED** |
| TEST 10 — Prompt Isolation | Prompt #1 changes do not modify Prompt #2. | **NOT TESTED** |

## 15. Screenshots / Evidence References

- Screenshots: none; there was no browser session.
- DOM dumps: none.
- Source evidence: Engine line references in Sections 9–12; Wedding fixture lines 37–40 and 97–100 contain the Step 4 definitions.
- Prior parser evidence: `MGS-UP-02_Variable_Options_Investigation.md` (parser-level only).

## 16. Confirmed Root Cause or Unresolved Status

**Classification: G. Unresolved.**

**Confirmed by static source inspection:** the current renderer is written to use each variable object’s own `v.options`; the six supplied names map to distinct source-inferred `data-var` values and IDs; app state keys include prompt identity and variable name.

**Confirmed by the prior parser-level report, not by browser runtime:** the six Wedding definitions parse into different expected option sets.

**Not confirmed:** what Engine HTML and library the user’s browser loaded, actual select option values/labels, selected values, DOM identity, browser cache, event effects, rerender behavior, or console output. Therefore the user-visible symptom’s exact cause is not established. Stale served source/library is a possibility to check, not a finding.

## 17. Exact File and Function References

- Engine: `Prompt Library Engine v2.5.5.html`
  - `RE_DEF`: line 716
  - `extractStep4()`: lines 718–762
  - `hasDefAhead()`: lines 764–767
  - `parseOptions()`: lines 768–772
  - `analyzeCustomization()`: lines 791–816
  - `pkey()`: line 1521
  - `valuesFor()`: lines 1671–1676
  - `addLibrary()` / analysis attachment: lines 2175–2209
  - `renderLibraryTab()`: lines 2419–2474
  - `cardHTML()`: lines 2521 onward; Customize panel insertion at 2546–2547
  - `varControlsInner()`: lines 2676–2702
  - `customizePanel()`: lines 2704–2721
  - delegated variable handlers: lines 2723–2754
  - `setVar()`: lines 2755–2762
  - Reset action: line 3676
- Template: `prompt-library-template-v5.1.md`, Prompt #1 Section 9 Step 4 at lines 251–254.
- Test library: main’s `Wedding-Edit-Prompts.md`, Prompt #1 Step 4 at lines 37–40; Prompt #2 Step 4 at lines 97–100.

## 18. Minimal Correction Proposal

**No code correction proposed yet.** Since the reported failure was not reproduced in a browser, a code change would be speculative. The minimum missing evidence is an actual browser session that records, for each prompt:

1. The exact Engine file/version/hash and loaded library hash.
2. Each relevant select’s `data-var`, `id`, selected value, and all `option.value` plus visible labels.
3. The same DOM data before and after changing one variable, switching prompts, using Custom Value, resetting, and rerendering.
4. Browser console output for those steps.

Once that evidence identifies whether parser output, generated HTML, DOM selection, event/state, or source caching diverges, propose only the smallest correction to the proven faulty function. Do not change the fixture options or template variables.

## 19. Regression Risks

No patch was made, so there are no code-change regressions from this task. Any future fix must be tested against:

- the six different option arrays and exact variable names;
- names with spaces/punctuation that can sanitize to the same ID;
- per-prompt state when switching prompts/libraries;
- the Custom Value input and Reset to Original behavior;
- full rerender after selection changes;
- v5.0-compatible Step 4 alternative formats and v5.1 canonical `->` format.

## 20. Final Recommendation

Provide an actual browser runtime (or browser-captured DOM/console evidence tied to a verified Engine hash and Wedding library hash) before assigning a root cause. Keep this issue **UNRESOLVED** until then. No fix should be implemented before the user approves the next phase.

## Files Modified During This Task

- Created: `MGS-UP-03_Browser_UI_Variable_Regression_Report.md`
- Engine / CSS / templates / v5.0 backup / Wedding fixture: **not modified**
- Git commit/push: **none**
