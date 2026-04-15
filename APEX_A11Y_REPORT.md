# ♿ APEX Accessibility Report

| | |
|---|---|
| **Generated** | 2026-04-15 07:00 UTC |
| **Scan ID** | `983c77aa-2d70-4e2e-97e3-1d39585bbaae` |
| **Total occurrences** | 117 across all pages |
| **Unique root causes** | 99 distinct issues |
| **Critical** | 49 occurrences |
| **Serious** | 50 occurrences |
| **Auto-patched in this PR** | 3 file(s) |
| **Need developer review** | 74 unique issues |

> **Note on counts:** A single root cause (e.g. missing focus indicator) can appear
> hundreds of times across pages. This report groups by root cause so you fix the
> component once and all occurrences are resolved.

## 🎯 Top root causes to fix first

Fix these components first — each fix resolves dozens of page-level occurrences.

| Priority | Component | Root Cause | Occurrences | Effort | Impact |
|----------|-----------|------------|-------------|--------|--------|
| 1 | Page content | Element does not have an alt attribute | 5× | 🟠 Medium | Screen reader users get no image description |
| 2 | Page content | Element does not have an alt attribute | 3× | 🟠 Medium | Screen reader users get no image description |
| 3 | Page content | Element does not have an alt attribute | 2× | 🟠 Medium | Screen reader users get no image description |
| 4 | Page content | Shift+Tab did not move focus away from element — possib | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 5 | Page content | [Keyboard flow: Skip link navigation flow] Keyboard tra | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 6 | Page content | Link has no accessible name — screen reader announces ' | 1× | 🟠 Medium | Screen reader users cannot tell links apart |
| 7 | Page content | Link has no accessible name — screen reader announces ' | 1× | 🟠 Medium | Screen reader users cannot tell links apart |
| 8 | Page content | Link has no accessible name — screen reader announces ' | 1× | 🟠 Medium | Screen reader users cannot tell links apart |
| 9 | Page content | Link has no accessible name — screen reader announces ' | 1× | 🟠 Medium | Screen reader users cannot tell links apart |
| 10 | Page content | Link has no accessible name — screen reader announces ' | 1× | 🟠 Medium | Screen reader users cannot tell links apart |
| 11 | Page content | Link has no accessible name — screen reader announces ' | 1× | 🟠 Medium | Screen reader users cannot tell links apart |
| 12 | Page content | Link has no accessible name — screen reader announces ' | 1× | 🟠 Medium | Screen reader users cannot tell links apart |
| 13 | Page content | Image missing alt attribute: top_logo_next_end.gif [int | 1× | 🟠 Medium | Screen reader users get no image description |
| 14 | Page content | Image missing alt attribute: top_weather.gif [intent: i | 1× | 🟠 Medium | Screen reader users get no image description |
| 15 | Page content | Image missing alt attribute: top_logo_next_start.gif [i | 1× | 🟠 Medium | Screen reader users get no image description |

## ✅ Auto-patched in this PR

The following source files were **directly modified** by APEX.
Review the diff before merging.

| WCAG | Severity | Source File | Line | Fix Type | Description |
|------|----------|-------------|------|----------|-------------|
| full-file-ai | — | `pages/standards-guidelines/wcag-mob-overlap.md` |  | 🟠 Medium | 1 fixes |
| registry | — | `collections/_perspective-videos/voice.md` |  | 🟠 Medium | 2 fixes |
| 2.4.7 | serious | `collections/_tips/css/tips.css` | 1062 | 🟢 Low | 14 interactive element(s) have no visible focus indicat |

## 🔧 Developer fix queue

> **AI-assisted** means APEX can suggest the exact code change, but a developer
> must review the suggestion before applying — the AI cannot verify semantic
> correctness (e.g. whether an `aria-label` text is meaningful).
>
> **Developer review required** means the fix needs human judgment —
> it is NOT that AI cannot suggest anything, but that the fix depends on
> content decisions (alt text meaning, reading order, link purpose).

### Issue 1 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `td[width="155px"][background="./img/marker2_w.gif"] > img[src$="marker2_w.gif"][width="78px"][height="1px"]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+2 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/marker2_w.gif" width="78px" height="1px">
```
**After:**
```html
<img alt="Marker2 W" src="./img/marker2_w.gif" width="78px" height="1px">
```

### Issue 2 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `.newsheadline:nth-child(1) > img[src$="headline_middle.gif"][width="23"][height="24"]`  
**Occurrences:** 3 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/headline_middle.gif" width="23" height="24" align="absmiddle">
```
**After:**
```html
<img alt="Headline Middle" src="./img/headline_middle.gif" width="23" height="24" align="absmiddle">
```

### Issue 3 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `td[width="20px"]:nth-child(2) > img[src$="blank_5x5.gif"][height="5px"][width="20px"]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/blank_5x5.gif" width="20px" height="5px">
```
**After:**
```html
<img alt="Blank 5X5" src="./img/blank_5x5.gif" width="20px" height="5px">
```

### Issue 4 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_left_top.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_left_top.gif" width="10px" height="10px">
```
**After:**
```html
<img alt="Border Left Top" src="./img/border_left_top.gif" width="10px" height="10px">
```

### Issue 5 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_top.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_top.gif" height="10px">
```
**After:**
```html
<img alt="Border Top" src="./img/border_top.gif" height="10px">
```

### Issue 6 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_right_top.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_right_top.gif" width="10px" height="10px">
```
**After:**
```html
<img alt="Border Right Top" src="./img/border_right_top.gif" width="10px" height="10px">
```

### Issue 7 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_left.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_left.gif" width="10px">
```
**After:**
```html
<img alt="Border Left" src="./img/border_left.gif" width="10px">
```

### Issue 8 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="top_logo_next_end.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/top_logo_next_end.gif" width="24px" height="86px">
```
**After:**
```html
<img alt="Top Logo Next End" src="./img/top_logo_next_end.gif" width="24px" height="86px">
```

### Issue 9 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="top_weather.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/top_weather.gif" width="128px" height="86px">
```
**After:**
```html
<img alt="Top Weather" src="./img/top_weather.gif" width="128px" height="86px">
```

### Issue 10 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="top_logo_next_start.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/top_logo_next_start.gif" width="22px" height="86px">
```
**After:**
```html
<img alt="Top Logo Next Start" src="./img/top_logo_next_start.gif" width="22px" height="86px">
```

### Issue 11 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="mark.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/mark.gif" width="158px" height="7px">
```
**After:**
```html
<img alt="Mark" src="./img/mark.gif" width="158px" height="7px">
```

### Issue 12 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `td[colspan="5"][background="./img/marker2_w.gif"][width="780px"] > img[src$="marker2_w.gif"][width="78px"][height="1px"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src=".img/marker2_w.gif" width="78px" height="1px">
```
**After:**
```html
<img alt="Marker2 W" src=".img/marker2_w.gif" width="78px" height="1px">
```

### Issue 13 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[width="1"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/marker2_t.gif" width="1" height="30px">
```
**After:**
```html
<img alt="Marker2 T" src="./img/marker2_t.gif" width="1" height="30px">
```

### Issue 14 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `img[name="nav_home"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img name="nav_home" src="./img/nav_home.gif" width="88" height="27" hspace="15" border="0px">
```
**After:**
```html
<img alt="Nav Home" name="nav_home" src="./img/nav_home.gif" width="88" height="27" hspace="15" border="0px">
```

### Issue 15 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `img[src$="nav_news.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/nav_news.gif" name="nav_news" width="90" height="21" hspace="12" border="0px">
```
**After:**
```html
<img alt="Nav News" src="./img/nav_news.gif" name="nav_news" width="90" height="21" hspace="12" border="0px">
```

### Issue 16 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `img[name="nav_facts"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img name="nav_facts" src="./img/nav_facts.gif" width="105" height="23" hspace="9" border="0px">
```
**After:**
```html
<img alt="Nav Facts" name="nav_facts" src="./img/nav_facts.gif" width="105" height="23" hspace="9" border="0px">
```

### Issue 17 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `img[src$="nav_survey.gif"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/nav_survey.gif" name="nav_survey" width="107" height="32" hspace="8" border="0px">
```
**After:**
```html
<img alt="Nav Survey" src="./img/nav_survey.gif" name="nav_survey" width="107" height="32" hspace="8" border="0px">
```

### Issue 18 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="marker2_t.gif"][height="30px"][width="1px"]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/marker2_t.gif" width="1px" height="30px">
```
**After:**
```html
<img alt="Marker2 T" src="./img/marker2_t.gif" width="1px" height="30px">
```

### Issue 19 — WCAG 2.4.7 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_14 interactive element(s) have no visible focus indicator: a_

**Before:**
```css
#a:focus { outline: none; }
```
**After:**
```css
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Issue 20 — WCAG 1.1.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `img`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Alt text is 80 characters — exceeds 125 char limit. Screen readers read the full text which overwhelms users._

**Before:**
```html
<img src="./img/top_logo.gif" width="443px" height="86px" alt="Red dot with a white letter 'C' that symbolizes a moon crescent as well as the sun. This logo is followed by a black banner that says 'CI
```
**After:**
```html
<img src="./img/top_logo.gif" width="443px" height="86px" alt="Red dot with a white letter 'C' that symbolizes a moon crescent as well as the sun. This logo is followed by a black banner that says 'CI
```

### Issue 21 — WCAG 1.3.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `table[2]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen readers misread page structure  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_<table> appears to be used for visual layout (contains 6 image(s), 1 form control(s); no <th>, scope, or caption). Layout tables break reading order for screen readers and linearise content incorrectly._

**Before:**
```html
<table width="780px" height="144px" border="0px" cellspacing="0px" cellpadding="0px" bgcolor="WHITE">
      <tbody><tr height="86px">
        <td width="443px" background="./img/top_logo_next.gif" valign="MIDDLE"><div><a href="home.html"><img src="./img/top_logo.gif" width="443px" height="86px" alt=
```
**After:**
```html
<table width="780px" height="144px" border="0px" cellspacing="0px" cellpadding="0px" bgcolor="WHITE">
      <tbody><tr height="86px">
        <td width="443px" background="./img/top_logo_next.gif" valign="MIDDLE"><h2><a href="home.html"><img src="./img/top_logo.gif" width="443px" height="86px" alt=
```

### Issue 22 — WCAG 3.1.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `html`  
**Occurrences:** 1 times across pages  
**User impact:** Screen readers announce wrong language  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_The <html> element does not have a lang attribute_

**Before:**
```html
<html>
```
**After:**
```html
<html lang="en">
```

### Issue 23 — WCAG 1.4.10 · Moderate · 🟢 Low
**Component:** Page content  
**Element selector:** `hr`  
**Occurrences:** 2 times across pages  
**User impact:** Content broken on mobile / narrow viewport  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element uses overflow:hidden and may not reflow correctly at 320px viewport width_

**Before:**
```css
overflow: hidden;
```
**After:**
```css
overflow-x: auto;
max-width: 100%;
```

### Issue 24 — WCAG 1.4.12 · Minor · 🟢 Low
**Component:** Navigation component  
**Element selector:** `#skipnav`  
**Occurrences:** 3 times across pages  
**User impact:** Text spacing overrides break layout  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Line height ratio 1.4 is below 1.5 minimum — affects readability for users with dyslexia_

**Before:**
```css
line-height: 1.2;
```
**After:**
```css
line-height: 1.5;  /* WCAG 1.4.12 minimum */
```

### Issue 25 — WCAG 3.2.2 · Minor · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[23]`  
**Occurrences:** 2 times across pages  
**User impact:** Affects assistive technology users  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Link 'Click here' opens in new tab/window without warning users_

**Before:**
```html
target="_blank"
```
**After:**
```html
target="_blank" rel="noopener noreferrer"
```

## 📋 Requires developer judgment

These issues **cannot be auto-fixed** because the correct fix depends on
content meaning (alt text, link purpose, reading order). An AI can describe
what needs to change, but a human must decide the actual wording/structure.

- [ ] **WCAG 2.1.2** (critical) × 1 — `#BODY` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** [Manual] WCAG 2.1.2: Review WCAG 2.1.2 and apply the appropriate fix
- [ ] **WCAG 2.1.2** (critical) × 1 — `body` · Keyboard users are trapped — cannot escape
  - _[Keyboard flow: Skip link navigation flow] Keyboard trap detected: Tab key does not move focus (step 2)_
  - **Fix:** [Manual] WCAG 2.1.2: Review WCAG 2.1.2 and apply the appropriate fix
- [ ] **WCAG 2.4.4** (critical) × 1 — `a[13]` · Screen reader users cannot tell links apart
  - _Link has no accessible name — screen reader announces 'link' with no context_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (critical) × 1 — `a[14]` · Screen reader users cannot tell links apart
  - _Link has no accessible name — screen reader announces 'link' with no context_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (critical) × 1 — `a[15]` · Screen reader users cannot tell links apart
  - _Link has no accessible name — screen reader announces 'link' with no context_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (critical) × 1 — `a[16]` · Screen reader users cannot tell links apart
  - _Link has no accessible name — screen reader announces 'link' with no context_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (critical) × 1 — `a[20]` · Screen reader users cannot tell links apart
  - _Link has no accessible name — screen reader announces 'link' with no context_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (critical) × 1 — `a[21]` · Screen reader users cannot tell links apart
  - _Link has no accessible name — screen reader announces 'link' with no context_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (critical) × 1 — `a[22]` · Screen reader users cannot tell links apart
  - _Link has no accessible name — screen reader announces 'link' with no context_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[7]` · Screen reader users get no image description
  - _Image missing alt attribute: top_logo_next_end.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[8]` · Screen reader users get no image description
  - _Image missing alt attribute: top_weather.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[9]` · Screen reader users get no image description
  - _Image missing alt attribute: top_logo_next_start.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[10]` · Screen reader users get no image description
  - _Image missing alt attribute: mark.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[14]` · Screen reader users get no image description
  - _Image missing alt attribute: nav_home.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[16]` · Screen reader users get no image description
  - _Image missing alt attribute: nav_news.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[18]` · Screen reader users get no image description
  - _Image missing alt attribute: nav_facts.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[20]` · Screen reader users get no image description
  - _Image missing alt attribute: nav_survey.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[22]` · Screen reader users get no image description
  - _Image missing alt attribute: blank_5x5.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[32]` · Screen reader users get no image description
  - _Image missing alt attribute: blank_5x5.gif [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[35]` · Screen reader users get no image description
  - _Image missing alt attribute: teaser_right1.jpg [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `img[37]` · Screen reader users get no image description
  - _Image missing alt attribute: teaser_right2.jpg [intent: informative]_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.1.1** (critical) × 1 — `` · Screen reader users get no image description
  - _Ensure <img> elements have alternative text or a role of none or presentation — 33 total elements affected_
  - **Fix:** [Manual] WCAG 1.1.1: Write alt text that conveys the image's purpose (not just its appearance). For c
- [ ] **WCAG 1.3.1** (critical) × 1 — `select[0]` · Screen readers misread page structure
  - _Form select field has no accessible label_
  - **Fix:** [Manual] WCAG 1.3.1: Use semantic HTML: <label> for form fields, <th scope> for table headers, <h1>–<
- [ ] **WCAG 4.1.2** (critical) × 1 — `select` · Screen reader cannot identify or operate this control
  - _Element does not have an implicit (wrapped) <label>_
  - **Fix:** [Manual] WCAG 4.1.2: Add role, aria-label/aria-labelledby, and state attributes (aria-expanded, aria-
- [ ] **WCAG 2.4.4** (serious) × 1 — `a[23]` · Screen reader users cannot tell links apart
  - _Link text 'Click here' is generic — out of context screen reader users cannot determine destination_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (serious) × 1 — `a[24]` · Screen reader users cannot tell links apart
  - _Link text 'Click here' is generic — out of context screen reader users cannot determine destination_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (serious) × 1 — `#home > a[onfocus="blur();"]` · Screen reader users cannot tell links apart
  - _Element does not have text that is visible to screen readers_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (serious) × 1 — `#news > a[onfocus="blur();"]` · Screen reader users cannot tell links apart
  - _Element does not have text that is visible to screen readers_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (serious) × 1 — `#tickets > a[onfocus="blur();"]` · Screen reader users cannot tell links apart
  - _Element does not have text that is visible to screen readers_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make
- [ ] **WCAG 2.4.4** (serious) × 1 — `#survey > a[onfocus="blur();"]` · Screen reader users cannot tell links apart
  - _Element does not have text that is visible to screen readers_
  - **Fix:** [Manual] WCAG 2.4.4: Replace generic text ('click here', 'read more') with descriptive text that make

---
_Generated by APEX Accessibility Platform · scan `983c77aa` · 2026-04-15 07:00 UTC_