# ♿ APEX Accessibility Report

| | |
|---|---|
| **Generated** | 2026-04-13 18:46 UTC |
| **Scan ID** | `94e3e6fb-91be-4b25-ad9f-a34bf71a4855` |
| **Total occurrences** | 22 across all pages |
| **Unique root causes** | 15 distinct issues |
| **Critical** | 3 occurrences |
| **Serious** | 9 occurrences |
| **Auto-patched in this PR** | 3 file(s) |
| **Need developer review** | 4 unique issues |

> **Note on counts:** A single root cause (e.g. missing focus indicator) can appear
> hundreds of times across pages. This report groups by root cause so you fix the
> component once and all occurrences are resolved.

## 🎯 Top root causes to fix first

Fix these components first — each fix resolves dozens of page-level occurrences.

| Priority | Component | Root Cause | Occurrences | Effort | Impact |
|----------|-----------|------------|-------------|--------|--------|
| 1 | Page content | Possible keyboard trap: focus stuck on 'iframe' — Tab k | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 2 | Page content | Shift+Tab did not move focus away from element — possib | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 3 | Page content | Shift+Tab did not move focus away from element — possib | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 4 | Navigation component | 1 interactive element(s) have no visible focus indicato | 2× | 🟢 Low | Keyboard users cannot see which element is focused |
| 5 | Page content | Page has no <main> landmark — screen reader users canno | 2× | 🟠 Medium | Screen readers misread page structure |
| 6 | Page content | Link 'Skip to Content' is distinguished from surroundin | 2× | 🟠 Medium | Affects assistive technology users |
| 7 | Page content | 3 interactive element(s) have no visible focus indicato | 1× | 🟢 Low | Keyboard users cannot see which element is focused |
| 8 | Page content | Page has no H1 heading — screen reader users cannot ide | 1× | 🟠 Medium | Screen readers misread page structure |
| 9 | Page content | Page has no H1 heading — screen reader users cannot ide | 1× | 🟠 Medium | Screen readers misread page structure |
| 10 | Page content | <span> styled as a heading (font-size:36px, font-weight | 2× | 🟠 Medium | Affects assistive technology users |
| 11 | Page content | Element uses overflow:hidden and may not reflow correct | 2× | 🟢 Low | Content broken on mobile / narrow viewport |
| 12 | Navigation component | Disclosure button is missing aria-controls. Screen read | 2× | 🟡 Medium | Screen reader cannot identify or operate this control |
| 13 | Button component | Disclosure button is missing aria-controls. Screen read | 2× | 🟡 Medium | Screen reader cannot identify or operate this control |
| 14 | Page content | Focus order does not follow visual reading order — focu | 1× | 🟠 Medium | Focus jumps to unexpected location |
| 15 | Page content | Focus order does not follow visual reading order — focu | 1× | 🟠 Medium | Focus jumps to unexpected location |

## ✅ Auto-patched in this PR

The following source files were **directly modified** by APEX.
Review the diff before merging.

| WCAG | Severity | Source File | Line | Fix Type | Description |
|------|----------|-------------|------|----------|-------------|
| full-file-ai | — | `index.md` |  | 🟠 Medium | 4 fixes |
| full-file-ai | — | `collections/_perspective-videos/captions.md` |  | 🟠 Medium | 2 fixes |
| 2.4.7 | serious | `collections/_tips/css/tips.css` | 1062 | 🟢 Low | 1 interactive element(s) have no visible focus indicato |

## 🔧 Developer fix queue

> **AI-assisted** means APEX can suggest the exact code change, but a developer
> must review the suggestion before applying — the AI cannot verify semantic
> correctness (e.g. whether an `aria-label` text is meaningful).
>
> **Developer review required** means the fix needs human judgment —
> it is NOT that AI cannot suggest anything, but that the fix depends on
> content decisions (alt text meaning, reading order, link purpose).

### Issue 1 — WCAG 2.1.2 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `#IFRAME`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `#main`

_Shift+Tab did not move focus away from element — possible keyboard trap_

**Before:**
```html
<iframe id="IFRAME">...</iframe>
```
**After:**
```html
<iframe id="IFRAME" tabindex="-1">...</iframe>
```

### Issue 2 — WCAG 2.4.7 · Serious · 🟢 Low
**Component:** Navigation component  
**Element selector:** `#openmenu`  
**Occurrences:** 2 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main`

_1 interactive element(s) have no visible focus indicator: #openmenu_

**Before:**
```css
#openmenu:focus { outline: none; }
```
**After:**
```css
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Issue 3 — WCAG 1.4.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 2 times across pages  
**User impact:** Affects assistive technology users  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `#main`

_Link 'Skip to Content' is distinguished from surrounding text by color alone — no underline, no font-weight difference. Users with color blindness may not recognise it as a link._

**Before:**
```html
<a href="#main">Skip to Content</a>
```
**After:**
```html
<a href="#main" style="text-decoration: underline;">Skip to Content</a>
```

### Issue 4 — WCAG 2.4.7 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `iframe`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_3 interactive element(s) have no visible focus indicator when reached via keyboard Tab: iframe_

**Before:**
```css
#iframe:focus { outline: none; }
```
**After:**
```css
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Issue 5 — WCAG 1.3.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `document`  
**Occurrences:** 1 times across pages  
**User impact:** Screen readers misread page structure  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_Page has no H1 heading — screen reader users cannot identify the main topic of the page_

### Issue 6 — WCAG 1.3.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `document`  
**Occurrences:** 1 times across pages  
**User impact:** Screen readers misread page structure  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `#main`

_Page has no H1 heading — screen reader users cannot identify the main topic of the page_

**Before:**
```html
<body>...</body>
```
**After:**
```html
<body>
  <h1>Web Accessibility Initiative</h1>
  ...
</body>
```

### Issue 7 — WCAG 2.4.6 · Moderate · 🟠 Medium
**Component:** Page content  
**Element selector:** `span.title`  
**Occurrences:** 2 times across pages  
**User impact:** Affects assistive technology users  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `#main`

_<span> styled as a heading (font-size:36px, font-weight:700) but is not a semantic heading element. Screen readers will not announce 'Making the Web Accessible' as a heading._

**Before:**
```html
<span class="title">Making the Web Accessible</span>
```
**After:**
```html
<h2 class="title">Making the Web Accessible</h2>
```

### Issue 8 — WCAG 1.4.10 · Moderate · 🟢 Low
**Component:** Page content  
**Element selector:** `div`  
**Occurrences:** 2 times across pages  
**User impact:** Content broken on mobile / narrow viewport  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main`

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

### Issue 9 — WCAG 4.1.2 · Moderate · 🟡 Medium
**Component:** Navigation component  
**Element selector:** `#openmenu`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader cannot identify or operate this control  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main`

_Disclosure button is missing aria-controls. Screen readers cannot find the controlled panel._

**Before:**
```html
<button class="button button-menu" aria-haspopup="true" aria-expanded="false" id="openmenu"><span><svg focusable="false" aria-hidden="true" class="icon-menu "><use xlink:href="/wai-website/assets/images/icons.svg#icon-menu"></use></svg> Menu</span></button>
```
**After:**
```html
<button class="button button-menu" aria-haspopup="true" aria-expanded="false" aria-controls="menu" id="openmenu"><span><svg focusable="false" aria-hidden="true" class="icon-menu "><use xlink:href="/wai-website/assets/images/icons.svg#icon-menu"></use></svg> Menu</span></button>
```

### Issue 10 — WCAG 4.1.2 · Moderate · 🟡 Medium
**Component:** Button component  
**Element selector:** `button.showhidebutton`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader cannot identify or operate this control  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main`

_Disclosure button is missing aria-controls. Screen readers cannot find the controlled panel._

**Before:**
```html
<button class="showhidebutton" data-target=".making-web-accessible .inner:not(.hidesection)" aria-expanded="true" data-showhidebuttonid="homepage-making-web-accessible" data-showtext="Show information about W3C, WAI, You" data-hidetext="Hide Section">Hide Section</button>
```
**After:**
```html
<button class="showhidebutton" data-target=".making-web-accessible .inner:not(.hidesection)" aria-expanded="true" aria-controls="making-web-accessible" data-showhidebuttonid="homepage-making-web-accessible" data-showtext="Show information about W3C, WAI, You" data-hidetext="Hide Section">Hide Section</button>
```

### Issue 11 — WCAG 2.4.3 · Moderate · 🟠 Medium
**Component:** Page content  
**Element selector:** `[tabindex]`  
**Occurrences:** 1 times across pages  
**User impact:** Focus jumps to unexpected location  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `#main`

_Focus order does not follow visual reading order — focus jumps backwards 6 time(s) during keyboard navigation_

**Before:**
```html
<elem tabindex="..." >...</elem>
```
**After:**
```html
<elem tabindex="5">...</elem>
```

## 📋 Requires developer judgment

These issues **cannot be auto-fixed** because the correct fix depends on
content meaning (alt text, link purpose, reading order). An AI can describe
what needs to change, but a human must decide the actual wording/structure.

- [ ] **WCAG 2.1.2** (critical) × 1 — `iframe` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element_
  - **Fix:** [Manual] WCAG 2.1.2: Review WCAG 2.1.2 and apply the appropriate fix
- [ ] **WCAG 2.1.2** (critical) × 1 — `#IFRAME` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** [Manual] WCAG 2.1.2: Review WCAG 2.1.2 and apply the appropriate fix
- [ ] **WCAG 1.3.1** (serious) × 2 — `body` · Screen readers misread page structure
  - _Page has no <main> landmark — screen reader users cannot jump directly to main content_
  - **Fix:** [Manual] WCAG 1.3.1: Use semantic HTML: <label> for form fields, <th scope> for table headers, <h1>–<
- [ ] **WCAG 2.4.3** (moderate) × 1 — `[tabindex]` · Focus jumps to unexpected location
  - _Focus order does not follow visual reading order — focus jumps backwards 2 time(s) during keyboard navigation_
  - **Fix:** [Manual] WCAG 2.4.3: Reorder DOM elements to match visual reading order. Remove positive tabindex val

---
_Generated by APEX Accessibility Platform · scan `94e3e6fb` · 2026-04-13 18:46 UTC_