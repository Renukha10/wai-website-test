# ♿ APEX Accessibility Report

| | |
|---|---|
| **Generated** | 2026-04-13 16:18 UTC |
| **Scan ID** | `ef66e0f0-716a-448f-9170-3bd9ead62ca0` |
| **Total occurrences** | 173 across all pages |
| **Unique root causes** | 88 distinct issues |
| **Critical** | 53 occurrences |
| **Serious** | 75 occurrences |
| **Auto-patched in this PR** | 10 file(s) |
| **Need developer review** | 3 unique issues |

> **Note on counts:** A single root cause (e.g. missing focus indicator) can appear
> hundreds of times across pages. This report groups by root cause so you fix the
> component once and all occurrences are resolved.

## 🎯 Top root causes to fix first

Fix these components first — each fix resolves dozens of page-level occurrences.

| Priority | Component | Root Cause | Occurrences | Effort | Impact |
|----------|-----------|------------|-------------|--------|--------|
| 1 | Page content | Image missing alt attribute: top_logo_next_end.gif [int | 13× | 🟠 Medium | Screen reader users get no image description |
| 2 | Page content | Element does not have an alt attribute | 12× | 🟠 Medium | Screen reader users get no image description |
| 3 | Page content | Element does not have an alt attribute | 6× | 🟠 Medium | Screen reader users get no image description |
| 4 | Page content | Link has no accessible name — screen reader announces ' | 5× | 🟠 Medium | Screen reader users cannot tell links apart |
| 5 | Page content | Link has no accessible name — screen reader announces ' | 2× | 🟠 Medium | Screen reader users cannot tell links apart |
| 6 | Page content | Link has no accessible name — screen reader announces ' | 2× | 🟠 Medium | Screen reader users cannot tell links apart |
| 7 | Page content | Link has no accessible name — screen reader announces ' | 2× | 🟠 Medium | Screen reader users cannot tell links apart |
| 8 | Page content | Link has no accessible name — screen reader announces ' | 2× | 🟠 Medium | Screen reader users cannot tell links apart |
| 9 | Page content | Element does not have an alt attribute | 2× | 🟠 Medium | Screen reader users get no image description |
| 10 | Page content | Element does not have an alt attribute | 2× | 🟠 Medium | Screen reader users get no image description |
| 11 | Page content | Element does not have an alt attribute | 2× | 🟠 Medium | Screen reader users get no image description |
| 12 | Page content | Element does not have an alt attribute | 2× | 🟠 Medium | Screen reader users get no image description |
| 13 | Page content | Element does not have an alt attribute | 2× | 🟠 Medium | Screen reader users get no image description |
| 14 | Page content | Element does not have an alt attribute | 2× | 🟠 Medium | Screen reader users get no image description |
| 15 | Page content | Element does not have an alt attribute | 2× | 🟠 Medium | Screen reader users get no image description |

## ✅ Auto-patched in this PR

The following source files were **directly modified** by APEX.
Review the diff before merging.

| WCAG | Severity | Source File | Line | Fix Type | Description |
|------|----------|-------------|------|----------|-------------|
| full-file-ai | — | `pages/test-evaluate/easy-checks/skip-link.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `pages/about/using-wai-material.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `pages/standards-guidelines/wcag-mob-overlap.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `index.md` |  | 🟠 Medium | 3 fixes |
| full-file-ai | — | `README.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `pages/fundamentals/people/people-use-web/user-stories/story-five.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `collections/_perspective-videos/captions.md` |  | 🟠 Medium | 3 fixes |
| registry | — | `pages/about/translating/wcag/update/wcag22-2023-10-05.md` |  | 🟠 Medium | 1 fixes |
| 2.1.2 | critical | `collections/_tips/css/tips.css` | 1062 | 🟢 Low | Possible keyboard trap: focus stuck on 'W3C Invites Imp |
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
**Occurrences:** 13 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+10 more pages_

_Image missing alt attribute: top_logo_next_end.gif [intent: informative]_

### Issue 2 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `td[width="155px"][background="./img/marker2_w.gif"] > img[src$="marker2_w.gif"][width="78px"][height="1px"]`  
**Occurrences:** 12 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+9 more pages_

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

### Issue 4 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[20]`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+2 more pages_

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="news.html" onfocus="blur();"><img src="./img/morearrow.gif" width="48" height="10" alt="" border="0" onmouseover="this.src='./img/morearrow_a.gif'" onmouseout="this.src='./img/morearrow.gif'" style="vertical-align: bottom"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 5 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[13]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="javascript:location.href='home.html';" onfocus="blur();"><img name="nav_home" src="./img/nav_home.gif" width="88" height="27" hspace="15" border="0px"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 6 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[14]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="javascript:location.href='news.html';" onfocus="blur();"><img src="./img/nav_news.gif" name="nav_news" width="90" height="21" hspace="12" border="0px"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 7 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[15]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="javascript:location.href='tickets.html';" onfocus="blur();"><img name="nav_facts" src="./img/nav_facts.gif" width="105" height="23" hspace="9" border="0px"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 8 — WCAG 2.4.4 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[16]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Link has no accessible name — screen reader announces 'link' with no context_

**Before:**
```html
<a href="javascript:location.href='survey.html';" onfocus="blur();"><img src="./img/nav_survey.gif" name="nav_survey" width="107" height="32" hspace="8" border="0px"></a>
```
**After:**
```html
<a href="..." aria-label="Descriptive link name">...</a>
```

### Issue 9 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_left_top.gif"]`  
**Occurrences:** 2 times across pages  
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

### Issue 10 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_top.gif"]`  
**Occurrences:** 2 times across pages  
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

### Issue 11 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_right_top.gif"]`  
**Occurrences:** 2 times across pages  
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

### Issue 12 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="border_left.gif"]`  
**Occurrences:** 2 times across pages  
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

### Issue 13 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `td[colspan="5"][background="./img/marker2_w.gif"][width="780px"] > img[src$="marker2_w.gif"][width="78px"][height="1px"]`  
**Occurrences:** 2 times across pages  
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

### Issue 14 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[width="1"]`  
**Occurrences:** 2 times across pages  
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

### Issue 15 — WCAG 1.1.1 · Critical · 🟠 Medium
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

### Issue 16 — WCAG 1.1.1 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[src$="marker2_t.gif"][height="30px"][width="1px"]`  
**Occurrences:** 2 times across pages  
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

### Issue 17 — WCAG 2.1.2 · Critical · 🟢 Low
**Component:** Page content  
**Element selector:** `.card__link`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_Possible keyboard trap: focus stuck on 'W3C Invites Implementations of RDF 1.2 Concepts an' — Tab key not moving to next element_

**Before:**
```css
.card__link
```
**After:**
```css
.card__link {
  /* Ensure no pointer-events: none; */
  /* Ensure no tabindex="-1" on element */
  /* Remove any JavaScript that prevents default Tab behavior */
  pointer-events: auto;
}

.card__link:focus {
  outline: 2px solid #005A9C;
  outline-offset: 2px;
}
```

### Issue 18 — WCAG 2.1.2 · Critical · 🔴 High
**Component:** Page content  
**Element selector:** `#A`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_Shift+Tab did not move focus away from element — possible keyboard trap_

**Before:**
```html
#A
```
**After:**
```html
<div id="A" onkeydown="if(event.shiftKey && event.key === 'Tab') { this.blur(); return true; }"></div>
```

### Issue 19 — WCAG 2.1.2 · Critical · 🔴 High
**Component:** Page content  
**Element selector:** `iframe`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element_

**Before:**
```html
<iframe></iframe>
```
**After:**
```html
<iframe tabindex="0" onload="this.contentWindow.document.addEventListener('keydown', function(e) { if (e.key === 'Tab' && !e.shiftKey && !document.activeElement.nextElementSibling) { e.preventDefault(); window.parent.document.querySelector('iframe').nextElementSibling?.focus(); } });"></iframe>
```

### Issue 20 — WCAG 2.1.2 · Critical · 🔴 High
**Component:** Page content  
**Element selector:** `#IFRAME`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_Shift+Tab did not move focus away from element — possible keyboard trap_

**Before:**
```html
#IFRAME
```
### Issue 21 — WCAG 2.1.2 · Critical · 🔴 High
**Component:** Page content  
**Element selector:** `#BODY`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `home.html`

_Shift+Tab did not move focus away from element — possible keyboard trap_

**Before:**
```html
#BODY
```
**After:**
```html
<!-- Ensure no keydown/keyup event listeners trap Shift+Tab -->
<script>
// Remove any existing keyboard trap
document.body.addEventListener('keydown', function(e) {
  // Allow Shift+Tab (and all keys) to function normally
  // Do NOT prevent default on Tab or Shift+Tab
  if (e.key === 'Tab') {
    // Let browser handle focus management naturally
    return true;
  }
});
</script>
```

### Issue 22 — WCAG 2.1.2 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `#A`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `home.html`

_Shift+Tab did not move focus away from element — possible keyboard trap_

**Before:**
```html
#A
```
**After:**
```html
<div id="A" tabindex="0">Content</div>
```

### Issue 23 — WCAG 1.1.1 · Critical · 🟠 Medium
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

### Issue 24 — WCAG 1.1.1 · Critical · 🟠 Medium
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

### Issue 25 — WCAG 1.1.1 · Critical · 🟠 Medium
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

### Issue 26 — WCAG 1.1.1 · Critical · 🟠 Medium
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

### Issue 27 — WCAG 1.1.1 · Critical · 🟠 Medium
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

### Issue 28 — WCAG 1.1.1 · Critical · 🟠 Medium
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

### Issue 29 — WCAG 1.1.1 · Critical · 🟠 Medium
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

### Issue 30 — WCAG 1.1.1 · Critical · 🟠 Medium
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

### Issue 31 — WCAG 1.3.1 · Critical · 🟠 Medium
**Component:** Form element  
**Element selector:** `select[0]`  
**Occurrences:** 1 times across pages  
**User impact:** Screen readers misread page structure  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Form select field has no accessible label_

**Before:**
```html
<select onchange="location.href = this.value;">
            <option selected="">QUICKMENU ----&gt;
            </option><option value="../offsite.html">Broadcasting
            </option><option value="../offsite.html">Education
            </option><option value="../offsite.html">Electricity
```
**After:**
```html
<label for="field-id">[Field Label]</label>
<select onchange="location.href = this.value;">
            <option selected="">QUICKMENU ----&gt;
            </option><option value="../offsite.html">Broadcasting
            </option><option value="../offsite.html">Education
            </option><option value="../offsite.html">Electricity
```

### Issue 32 — WCAG 4.1.2 · Critical · 🟡 Medium
**Component:** Form element  
**Element selector:** `select`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader cannot identify or operate this control  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `home.html`

_Element does not have an implicit (wrapped) <label>_

**Before:**
```html
<select onchange="location.href = this.value;">
```
**After:**
```html
<select aria-label="Navigation menu" onchange="location.href = this.value;">
```

### Issue 34 — WCAG 2.4.7 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 4 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `home.html` _+1 more pages_

_27 interactive element(s) have no visible focus indicator: a_

**Before:**
```css
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```css
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Issue 35 — WCAG 1.3.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `#p`  
**Occurrences:** 4 times across pages  
**User impact:** Screen readers misread page structure  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html` _+1 more pages_

_Table has 52 header cell(s) missing scope attribute_

**Before:**
```html
<th>Header</th>
```
**After:**
```html
<th scope="col">Header</th>  <!-- or scope="row" for row headers -->
```

### Issue 36 — WCAG 2.4.4 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `a[23]`  
**Occurrences:** 3 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Link text 'Click here' is generic — out of context screen reader users cannot determine destination_

**Before:**
```html
<a onfocus="blur();" href="../offsite.html" target="_blank">Click here</a>
```
**After:**
```html
<a onfocus="blur();" href="../offsite.html" target="_blank">Click here about [topic]</a>
<!-- Or: aria-label="Read more about [specific topic]" -->
```

### Issue 37 — WCAG 1.4.1 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 3 times across pages  
**User impact:** Affects assistive technology users  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `Overview.html` · `home.html` · `home.html`

_Link 'Home' is distinguished from surrounding text by color alone — no underline, no font-weight difference. Users with color blindness may not recognise it as a link._

**Before:**
```css
a { color: rgb(34, 34, 34); text-decoration: none; }
```
**After:**
```css
a { color: rgb(34, 34, 34); text-decoration: underline; }
/* or at minimum: */
a:hover, a:focus { text-decoration: underline; }
```

### Issue 38 — WCAG 2.4.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `body`  
**Occurrences:** 2 times across pages  
**User impact:** Affects assistive technology users  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `Overview.html` · `home.html`

_No skip navigation link found. With 43 focusable elements, keyboard users must Tab through all navigation on every page._

**Before:**
```html
<body>
  <header>...
```
**After:**
```html
<body>
<a href="#main" class="skip-link">Skip to main content</a>
<header>...

/* CSS */
.skip-link { position:absolute; top:-40px; left:0; }
.skip-link:focus { top:0; }
```

### Issue 40 — WCAG 1.1.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `img[29]`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `home.html`

_Alt text 'bullet' appears to be a filename, not a description_

**Before:**
```html
<img src="./img/list_bullets.gif" alt="bullet" border="0" align="absmiddle">
```
**After:**
```html
<!-- Remove filename. Write alt text describing what the image communicates, e.g.: alt="Woman smiling at camera" -->
```

## 📋 Requires developer judgment

These issues **cannot be auto-fixed** because the correct fix depends on
content meaning (alt text, link purpose, reading order). An AI can describe
what needs to change, but a human must decide the actual wording/structure.

- [ ] **WCAG 2.4.4** (serious) × 1 — `.story:nth-child(2) > span > a[href$="news.html"][onfocus="blur();"]` · Screen reader users cannot tell links apart
  - _Element does not have text that is visible to screen readers_
  - **Fix:** Add visually-hidden accessible text, aria-label, or meaningful link text to describe the link's destination or purpose
- [ ] **WCAG 2.5.8** (serious) × 4 — `.inaccessible > .report[href$="home.html"]` · Touch users cannot tap — target too small
  - _Target has insufficient size (94px by 20px, should be at least 24px by 24px)_
  - **Fix:** Increase touch/click target to minimum 24×24px
- [ ] **WCAG 2.4.3** (moderate) × 3 — `[tabindex]` · Focus jumps to unexpected location
  - _Focus order does not follow visual reading order — focus jumps backwards 4 time(s) during keyboard navigation_
  - **Fix:** Ensure focus order follows logical reading sequence

---
_Generated by APEX Accessibility Platform · scan `ef66e0f0` · 2026-04-13 16:18 UTC_