# ♿ APEX Accessibility Report

| | |
|---|---|
| **Generated** | 2026-04-10 06:43 UTC |
| **Scan ID** | `1d36f69c-cdd1-4267-a5bd-36a4dc5837df` |
| **Total occurrences** | 2289 across all pages |
| **Unique root causes** | 449 distinct issues |
| **Critical** | 400 occurrences |
| **Serious** | 1181 occurrences |
| **Auto-patched in this PR** | 3 file(s) |
| **Need developer review** | 72 unique issues |

> **Note on counts:** A single root cause (e.g. missing focus indicator) can appear
> hundreds of times across pages. This report groups by root cause so you fix the
> component once and all occurrences are resolved.

## 🎯 Top root causes to fix first

Fix these components first — each fix resolves dozens of page-level occurrences.

| Priority | Component | Root Cause | Occurrences | Effort | Impact |
|----------|-----------|------------|-------------|--------|--------|
| 1 | Page content | Image missing alt attribute: top_logo_next_end.gif [int | 66× | 🟠 Medium | Screen reader users get no image description |
| 2 | Page content | Element does not have an alt attribute | 56× | 🟠 Medium | Screen reader users get no image description |
| 3 | Page content | Shift+Tab did not move focus away from element — possib | 35× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 4 | Form element | Invalid ARIA attribute name: aria-role | 18× | 🟠 Medium | Screen reader cannot identify or operate this control |
| 5 | Page content | Element does not have an alt attribute | 14× | 🟠 Medium | Screen reader users get no image description |
| 6 | Page content | Shift+Tab did not move focus away from element — possib | 12× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 7 | Page content | Link has no accessible name — screen reader announces ' | 12× | 🟠 Medium | Screen reader users cannot tell links apart |
| 8 | Page content | Link has no accessible name — screen reader announces ' | 12× | 🟠 Medium | Screen reader users cannot tell links apart |
| 9 | Page content | Link has no accessible name — screen reader announces ' | 12× | 🟠 Medium | Screen reader users cannot tell links apart |
| 10 | Page content | Link has no accessible name — screen reader announces ' | 12× | 🟠 Medium | Screen reader users cannot tell links apart |
| 11 | Page content | Possible keyboard trap: focus stuck on 'iframe' — Tab k | 10× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 12 | Page content | Shift+Tab did not move focus away from element — possib | 10× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 13 | Page content | Element does not have an alt attribute | 10× | 🟠 Medium | Screen reader users get no image description |
| 14 | Page content | Element does not have an alt attribute | 10× | 🟠 Medium | Screen reader users get no image description |
| 15 | Page content | Element does not have an alt attribute | 10× | 🟠 Medium | Screen reader users get no image description |

## ✅ Auto-patched in this PR

The following source files were **directly modified** by APEX.
Review the diff before merging.

| WCAG | Severity | Source File | Line | Fix Type | Description |
|------|----------|-------------|------|----------|-------------|
| registry | — | `pages/about/translating/wcag/update/wcag22-2023-10-05.md` |  | 🟠 Medium | 2 fixes |
| 2.4.7 | serious | `collections/_tips/css/tips.css` | 1062 | 🟢 Low | 27 interactive element(s) have no visible focus indicat |
| 1.4.1 | serious | `collections/_tips/css/tips.css` | 157 | 🟢 Low | Link 'Skip to content' is distinguished from surroundin |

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
**Element selector:** `img[7]`  
**Occurrences:** 66 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `home.html` · `news.html` _+63 more pages_

_Image missing alt attribute: top_logo_next_end.gif [intent: informative]_

### Issue 2 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `td[width="155px"][background="./img/marker2_w.gif"] > img[src$="marker2_w.gif"][width="78px"][height="1px"]`  
**Occurrences:** 56 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+53 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/marker2_w.gif" width="78px" height="1px">
```
**After:**
```html
<img alt="Marker2 W" src="./img/marker2_w.gif" width="78px" height="1px">
```

### Issue 3 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `td[colspan="5"][background="../img/marker2_w.gif"][width="780px"] > img[src$="marker2_w.gif"][width="78px"][height="1px"]`  
**Occurrences:** 14 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+11 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="../img/marker2_w.gif" width="78px" height="1px">
```
**After:**
```html
<img alt="Marker2 W" src="../img/marker2_w.gif" width="78px" height="1px">
```

### Issue 4 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[15]`  
**Occurrences:** 12 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `home.html` · `news.html` _+9 more pages_

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="javascript:location.href='home.html';" onfocus="blur();"><img name="nav_home" src="../img/nav_home.gif" width="88" height="27" hspace="15" border="0px"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 5 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[16]`  
**Occurrences:** 12 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `home.html` · `news.html` _+9 more pages_

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="javascript:location.href='news.html';" onfocus="blur();"><img src="../img/nav_news.gif" name="nav_news" width="90" height="21" hspace="12" border="0px"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 6 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[17]`  
**Occurrences:** 12 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `home.html` · `news.html` _+9 more pages_

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="javascript:location.href='tickets.html';" onfocus="blur();"><img name="nav_facts" src="../img/nav_facts.gif" width="105" height="23" hspace="9" border="0px"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 7 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[18]`  
**Occurrences:** 12 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `home.html` · `news.html` _+9 more pages_

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="javascript:location.href='survey.html';" onfocus="blur();"><img src="../img/nav_survey.gif" name="nav_survey" width="107" height="32" hspace="8" border="0px"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 8 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_left_top.gif"]`  
**Occurrences:** 10 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+7 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_left_top.gif" width="10px" height="10px">
```
**After:**
```html
<img alt="Border Left Top" src="./img/border_left_top.gif" width="10px" height="10px">
```

### Issue 9 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_top.gif"]`  
**Occurrences:** 10 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+7 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_top.gif" height="10px">
```
**After:**
```html
<img alt="Border Top" src="./img/border_top.gif" height="10px">
```

### Issue 10 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_right_top.gif"]`  
**Occurrences:** 10 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+7 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_right_top.gif" width="10px" height="10px">
```
**After:**
```html
<img alt="Border Right Top" src="./img/border_right_top.gif" width="10px" height="10px">
```

### Issue 11 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_left.gif"]`  
**Occurrences:** 10 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+7 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_left.gif" width="10px">
```
**After:**
```html
<img alt="Border Left" src="./img/border_left.gif" width="10px">
```

### Issue 12 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `td[colspan="5"][background="./img/marker2_w.gif"][width="780px"] > img[src$="marker2_w.gif"][width="78px"][height="1px"]`  
**Occurrences:** 10 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+7 more pages_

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
**Occurrences:** 10 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+7 more pages_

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
**Component:** Media player (AblePlayer)  
**Element selector:** `table[cellspacing="0"][cellpadding="0"][width="100%"] > tbody > tr:nth-child(1) > td[background="./img/marker2_t.gif"][rowspan="9"][valign="top"] > img[height="30"][src$="marker2_t.gif"][width="1"]`  
**Occurrences:** 8 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `news.html` _+5 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img height="30" src="./img/marker2_t.gif" width="1">
```
**After:**
```html
<img alt="Marker2 T" height="30" src="./img/marker2_t.gif" width="1">
```

### Issue 15 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `table[cellspacing="0"][cellpadding="0"][width="100%"] > tbody > tr:nth-child(1) > td[background="./img/marker2_w.gif"] > img[height="1"][width="78"][src$="marker2_w.gif"]`  
**Occurrences:** 8 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `news.html` _+5 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img height="1" src="./img/marker2_w.gif" width="78">
```
**After:**
```html
<img alt="Marker2 W" height="1" src="./img/marker2_w.gif" width="78">
```

### Issue 16 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_right.gif"]`  
**Occurrences:** 8 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `survey.html` · `template.html` · `tickets.html` _+5 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_right.gif" width="10px">
```
**After:**
```html
<img alt="Border Right" src="./img/border_right.gif" width="10px">
```

### Issue 17 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `td[width="20px"]:nth-child(2) > img[src$="blank_5x5.gif"][height="5px"][width="20px"]`  
**Occurrences:** 7 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+4 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/blank_5x5.gif" width="20px" height="5px">
```
**After:**
```html
<img alt="Blank 5X5" src="./img/blank_5x5.gif" width="20px" height="5px">
```

### Issue 18 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_bottom_left.gif"]`  
**Occurrences:** 7 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `survey.html` · `tickets.html` · `home.html` _+4 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_bottom_left.gif" width="10px" height="10px">
```
**After:**
```html
<img alt="Border Bottom Left" src="./img/border_bottom_left.gif" width="10px" height="10px">
```

### Issue 19 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_bottom.gif"]`  
**Occurrences:** 7 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `survey.html` · `tickets.html` · `home.html` _+4 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_bottom.gif" height="10px">
```
**After:**
```html
<img alt="Border Bottom" src="./img/border_bottom.gif" height="10px">
```

### Issue 20 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[20]`  
**Occurrences:** 6 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+3 more pages_

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="news.html" onfocus="blur();"><img src="./img/morearrow.gif" width="48" height="10" alt="" border="0" onmouseover="this.src='./img/morearrow_a.gif'" onmouseout="this.src='./img/morearrow.gif'" style="vertical-align: bottom"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 21 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `.newsheadline.annot_link_parent > img[src$="headline_middle.gif"][width="23"][height="24"]`  
**Occurrences:** 6 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+3 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="../img/headline_middle.gif" width="23" height="24" align="absmiddle">
```
**After:**
```html
<img alt="Headline Middle" src="../img/headline_middle.gif" width="23" height="24" align="absmiddle">
```

### Issue 22 — WCAG 1.3.1 · Critical · 🟠 Medium
**Component:** Form element  
**Element selector:** `select[0]`  
**Occurrences:** 6 times across pages  
**User impact:** Screen readers misread page structure  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `home.html` · `news.html` _+3 more pages_

_Form select field has no accessible label_

**Before:**
```html
<select onchange="location.href = this.value;">
            <option selected="">QUICKMENU ----&gt;
            </option><option value="../../offsite.html">Broadcasting
            </option><option value="../../offsite.html">Education
            </option><option value="../../offsite.html">Electricit
```
**After:**
```html
<label for="field-id">[Field Label]</label>
<select onchange="location.href = this.value;">
            <option selected="">QUICKMENU ----&gt;
            </option><option value="../../offsite.html">Broadcasting
            </option><option value="../../offsite.html">Education
            </option><option value="../../offsite.html">Electricit
```

### Issue 23 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `.newsheadline:nth-child(1) > img[src$="headline_middle.gif"][width="23"][height="24"]`  
**Occurrences:** 6 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+3 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/headline_middle.gif" width="23" height="24" align="absmiddle">
```
**After:**
```html
<img alt="Headline Middle" src="./img/headline_middle.gif" width="23" height="24" align="absmiddle">
```

### Issue 24 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_bottom_right.gif"]`  
**Occurrences:** 6 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `survey.html` · `home.html` · `news.html` _+3 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/border_bottom_right.gif" width="10px" height="10px">
```
**After:**
```html
<img alt="Border Bottom Right" src="./img/border_bottom_right.gif" width="10px" height="10px">
```

### Issue 25 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[24]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+2 more pages_

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="../news/annotations" onfocus="blur();"><img src="../img/morearrow.gif" width="48" height="10" alt="" border="0" onmouseover="this.src='../img/morearrow_a.gif'" onmouseout="this.src='../img/morearrow.gif'" style="vertical-align: bottom"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 26 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="top_logo_next_end.gif"]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+2 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/top_logo_next_end.gif" width="24px" height="86px">
```
**After:**
```html
<img alt="Top Logo Next End" src="./img/top_logo_next_end.gif" width="24px" height="86px">
```

### Issue 27 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="top_weather.gif"]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+2 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/top_weather.gif" width="128px" height="86px">
```
**After:**
```html
<img alt="Top Weather" src="./img/top_weather.gif" width="128px" height="86px">
```

### Issue 28 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="top_logo_next_start.gif"]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+2 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/top_logo_next_start.gif" width="22px" height="86px">
```
**After:**
```html
<img alt="Top Logo Next Start" src="./img/top_logo_next_start.gif" width="22px" height="86px">
```

### Issue 29 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="mark.gif"]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+2 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/mark.gif" width="158px" height="7px">
```
**After:**
```html
<img alt="Mark" src="./img/mark.gif" width="158px" height="7px">
```

### Issue 30 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `img[name="nav_home"]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+2 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img name="nav_home" src="./img/nav_home.gif" width="88" height="27" hspace="15" border="0px">
```
**After:**
```html
<img alt="Nav Home" name="nav_home" src="./img/nav_home.gif" width="88" height="27" hspace="15" border="0px">
```

### Issue 31 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `img[src$="nav_news.gif"]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+2 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/nav_news.gif" name="nav_news" width="90" height="21" hspace="12" border="0px">
```
**After:**
```html
<img alt="Nav News" src="./img/nav_news.gif" name="nav_news" width="90" height="21" hspace="12" border="0px">
```

### Issue 32 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `img[name="nav_facts"]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+2 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img name="nav_facts" src="./img/nav_facts.gif" width="105" height="23" hspace="9" border="0px">
```
**After:**
```html
<img alt="Nav Facts" name="nav_facts" src="./img/nav_facts.gif" width="105" height="23" hspace="9" border="0px">
```

### Issue 33 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `img[src$="nav_survey.gif"]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `news.html` · `survey.html` _+2 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/nav_survey.gif" name="nav_survey" width="107" height="32" hspace="8" border="0px">
```
**After:**
```html
<img alt="Nav Survey" src="./img/nav_survey.gif" name="nav_survey" width="107" height="32" hspace="8" border="0px">
```

### Issue 34 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="marker2_t.gif"][height="30px"][width="1px"]`  
**Occurrences:** 4 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` · `template.html` _+1 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img src="./img/marker2_t.gif" width="1px" height="30px">
```
**After:**
```html
<img alt="Marker2 T" src="./img/marker2_t.gif" width="1px" height="30px">
```

### Issue 35 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `table[cellspacing="0"][cellpadding="0"][width="100%"] > tbody > tr[bgcolor="#ededed"] > td:nth-child(1) > .headline > img[height="24"][src$="headline_middle.gif"][width="23"]`  
**Occurrences:** 4 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `news.html` _+1 more pages_

_Element does not have an alt attribute_

**Before:**
```html
<img height="24" src="./img/headline_middle.gif" width="23" align="absmiddle">
```
**After:**
```html
<img alt="Headline Middle" height="24" src="./img/headline_middle.gif" width="23" align="absmiddle">
```

### Issue 36 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `.self-link`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a class="self-link" href="#s-mathml-for-css"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 37 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_left_top.gif"]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="../img/border_left_top.gif" width="10px" height="10px">
```
**After:**
```html
<img alt="Border Left Top" src="../img/border_left_top.gif" width="10px" height="10px">
```

### Issue 38 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_top.gif"]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="../img/border_top.gif" height="10px">
```
**After:**
```html
<img alt="Border Top" src="../img/border_top.gif" height="10px">
```

### Issue 39 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_right_top.gif"]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="../img/border_right_top.gif" width="10px" height="10px">
```
**After:**
```html
<img alt="Border Right Top" src="../img/border_right_top.gif" width="10px" height="10px">
```

### Issue 40 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_left.gif"]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Element does not have an alt attribute_

**Before:**
```html
<img src="../img/border_left.gif" width="10px">
```
**After:**
```html
<img alt="Border Left" src="../img/border_left.gif" width="10px">
```

## 📋 Requires developer judgment

These issues **cannot be auto-fixed** because the correct fix depends on
content meaning (alt text, link purpose, reading order). An AI can describe
what needs to change, but a human must decide the actual wording/structure.

- [ ] **WCAG 2.1.2** (critical) × 2 — `.card__link` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'W3C Invites Implementations of RDF 1.2 Concepts an' — Tab key not moving to next_
  - **Fix:** Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'W3C Invites Implementations of RDF 1.2 C
- [ ] **WCAG 2.1.2** (critical) × 12 — `#A` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical) × 2 — `iframe` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element_
  - **Fix:** Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next ele
- [ ] **WCAG 2.1.2** (critical) × 3 — `#IFRAME` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical) × 1 — `#BODY` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical) × 35 — `#A` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical) × 1 — `#BODY` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical) × 1 — `#ableMediaId_0_youtube` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 1 — `summary` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'dansk (Danish)' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 1 — `#SUMMARY` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical) × 10 — `iframe` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 10 — `#IFRAME` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical) × 5 — `a` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on '4' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 4 — `.button` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'Contribute' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 2 — `#BUTTON` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical) × 2 — `.heading-anchor` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on '§anchor' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 4 — `.card__link` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'Aalto University' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 1 — `.tocxref` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on '1. 
        Introduction' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 1 — `.with-icon--before` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'Catrina's Github account' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 4.1.2** (critical) × 6 — `select` · Screen reader cannot identify or operate this control
  - _Element does not have an implicit (wrapped) <label>_
  - **Fix:** Fix WCAG 4.1.2: Element does not have an implicit (wrapped) <label>
- [ ] **WCAG 4.1.2** (critical) × 1 — `#em` · Screen reader cannot identify or operate this control
  - _Element does not have an implicit (wrapped) <label>_
  - **Fix:** Fix WCAG 4.1.2: Element does not have an implicit (wrapped) <label>
- [ ] **WCAG 4.1.2** (critical) × 1 — `#n` · Screen reader cannot identify or operate this control
  - _Element does not have an implicit (wrapped) <label>_
  - **Fix:** Fix WCAG 4.1.2: Element does not have an implicit (wrapped) <label>
- [ ] **WCAG 4.1.2** (critical) × 1 — `#ev` · Screen reader cannot identify or operate this control
  - _Element does not have an implicit (wrapped) <label>_
  - **Fix:** Fix WCAG 4.1.2: Element does not have an implicit (wrapped) <label>
- [ ] **WCAG 4.1.2** (critical) × 1 — `select[name="cc"]` · Screen reader cannot identify or operate this control
  - _Element does not have an implicit (wrapped) <label>_
  - **Fix:** Fix WCAG 4.1.2: Element does not have an implicit (wrapped) <label>
- [ ] **WCAG 4.1.2** (critical) × 18 — `#s-ATAG20 > .details > li > span[aria-labelledby="Authorized Translation"][aria-role="img"]` · Screen reader cannot identify or operate this control
  - _Invalid ARIA attribute name: aria-role_
  - **Fix:** Fix WCAG 4.1.2: Invalid ARIA attribute name: aria-role
- [ ] **WCAG 2.4.4** (serious) × 1 — `.story:nth-child(1) > .annot_link_parent > .targeted[href$="annotations"][onfocus="blur();"]` · Screen reader users cannot tell links apart
  - _Element does not have text that is visible to screen readers_
  - **Fix:** Rewrite link text to describe the link destination
- [ ] **WCAG 2.1.1** (serious) × 6 — `#ableMediaId_0-prefs-menu` · Keyboard-only users cannot reach this element
  - _Menu '#ableMediaId_0-prefs-menu': ArrowDown did not move focus to the next menuitem. ARIA menus must support arrow-key n_
  - **Fix:** Add ArrowDown/ArrowUp keyboard handler for menu navigation
- [ ] **WCAG 2.4.4** (serious) × 1 — `p:nth-child(6) > a[target="_blank"]` · Screen reader users cannot tell links apart
  - _Element does not have text that is visible to screen readers_
  - **Fix:** Rewrite link text to describe the link destination
- [ ] **WCAG 2.1.1** (serious) × 1 — `div[role="combobox"].input-wrapper` · Keyboard-only users cannot reach this element
  - _Combobox 'div[role="combobox"].input-wrapper': ArrowDown did not open the listbox (aria-expanded remained 'false'). Comb_
  - **Fix:** Add ArrowDown handler to open combobox listbox
- [ ] **WCAG 2.4.4** (serious) × 1 — `a[href$="#s-xmldsig-p3p-profile"]` · Screen reader users cannot tell links apart
  - _Element does not have text that is visible to screen readers_
  - **Fix:** Rewrite link text to describe the link destination

---
_Generated by APEX Accessibility Platform · scan `1d36f69c` · 2026-04-10 06:43 UTC_