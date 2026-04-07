# ♿ APEX Accessibility Report

| | |
|---|---|
| **Generated** | 2026-04-07 04:14 UTC |
| **Scan ID** | `92c84ba7-c1bf-4d94-9f7e-823347cb8ce2` |
| **Total occurrences** | 12 across all pages |
| **Unique root causes** | 12 distinct issues |
| **Critical** | 2 occurrences |
| **Serious** | 5 occurrences |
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
| 3 | Navigation component | 1 interactive element(s) have no visible focus indicato | 1× | 🟢 Low | Keyboard users cannot see which element is focused |
| 4 | Page content | 3 interactive element(s) have no visible focus indicato | 1× | 🟢 Low | Keyboard users cannot see which element is focused |
| 5 | Page content | Page has no H1 heading — screen reader users cannot ide | 1× | 🟠 Medium | Screen readers misread page structure |
| 6 | Page content | Page has no <main> landmark — screen reader users canno | 1× | 🟠 Medium | Screen readers misread page structure |
| 7 | Page content | Link 'Skip to Content' is distinguished from surroundin | 1× | 🟢 Low | Affects assistive technology users |
| 8 | Page content | Focus order does not follow visual reading order — focu | 1× | 🟠 Medium | Focus jumps to unexpected location |
| 9 | Page content | <span> styled as a heading (font-size:36px, font-weight | 1× | 🟠 Medium | Affects assistive technology users |
| 10 | Page content | Element uses overflow:hidden and may not reflow correct | 1× | 🟢 Low | Content broken on mobile / narrow viewport |
| 11 | Navigation component | Disclosure button is missing aria-controls. Screen read | 1× | 🟡 Medium | Screen reader cannot identify or operate this control |
| 12 | Button component | Disclosure button is missing aria-controls. Screen read | 1× | 🟡 Medium | Screen reader cannot identify or operate this control |

## ✅ Auto-patched in this PR

The following source files were **directly modified** by APEX.
Review the diff before merging.

| WCAG | Severity | Source File | Line | Fix Type | Description |
|------|----------|-------------|------|----------|-------------|
| 2.4.7 | serious | `collections/_tips/css/tips.css` | 1062 | 🟢 Low | 1 interactive element(s) have no visible focus indicato |
| 2.4.6 | moderate | `index.md` | 23 | 🟠 Medium | <span> styled as a heading (font-size:36px, font-weight |
| 4.1.2 | moderate | `index.md` | 42 | 🟡 Medium | Disclosure button is missing aria-controls. Screen read |

## 🔧 Developer fix queue

> **AI-assisted** means APEX can suggest the exact code change, but a developer
> must review the suggestion before applying — the AI cannot verify semantic
> correctness (e.g. whether an `aria-label` text is meaningful).
>
> **Developer review required** means the fix needs human judgment —
> it is NOT that AI cannot suggest anything, but that the fix depends on
> content decisions (alt text meaning, reading order, link purpose).

### Issue 1 — WCAG 2.4.7 · Serious · 🟢 Low
**Component:** Navigation component  
**Element selector:** `#openmenu`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_1 interactive element(s) have no visible focus indicator: #openmenu_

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

### Issue 2 — WCAG 2.4.7 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `iframe`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_3 interactive element(s) have no visible focus indicator when reached via keyboard Tab: iframe_

**Before:**
```css
:focus { outline: none; }  /* removes focus ring */
```
**After:**
```css
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
  border-radius: 2px;
}
```

### Issue 5 — WCAG 2.4.6 · Moderate · 🟠 Medium
**Component:** Page content  
**Element selector:** `span.title`  
**Occurrences:** 1 times across pages  
**User impact:** Affects assistive technology users  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_<span> styled as a heading (font-size:36px, font-weight:700) but is not a semantic heading element. Screen readers will not announce 'Making the Web Accessible' as a heading._

**Before:**
```html
<span class="title">Making the Web Accessible</span>
```
**After:**
```html
<h2 class="title">Making the Web Accessible</h2>
```

### Issue 7 — WCAG 4.1.2 · Moderate · 🟡 Medium
**Component:** Navigation component  
**Element selector:** `#openmenu`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader cannot identify or operate this control  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_Disclosure button is missing aria-controls. Screen readers cannot find the controlled panel._

**Before:**
```html
<button class="button button-menu" aria-haspopup="true" aria-expanded="false" aria-controls="making-web-accessible" aria-controls="menu" id="openmenu"><span><svg focusable="false" aria-hidden="true" class="icon-menu "><use xlink:href="/wai-website/assets/images/icons.svg#icon-menu"></use></svg> Menu</span></button>
```
**After:**
```html
<button class="button button-menu" aria-haspopup="true" aria-expanded="false" aria-controls="menu" id="openmenu"><span><svg focusable="false" aria-hidden="true" class="icon-menu "><use xlink:href="/wai-website/assets/images/icons.svg#icon-menu"></use></svg> Menu</span></button>
```

### Issue 8 — WCAG 4.1.2 · Moderate · 🟡 Medium
**Component:** Button component  
**Element selector:** `button.showhidebutton`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader cannot identify or operate this control  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_Disclosure button is missing aria-controls. Screen readers cannot find the controlled panel._

**Before:**
```html
<button class="showhidebutton" data-target=".making-web-accessible .inner:not(.hidesection)" aria-expanded="true" data-showhidebuttonid="homepage-making-web-accessible" data-showtext="Show information about W3C, WAI, You" data-hidetext="Hide Section">Hide Section</button>
```
**After:**
```html
<button class="showhidebutton" data-target=".making-web-accessible .inner:not(.hidesection)" aria-expanded="true" aria-controls="making-web-accessible" data-showhidebuttonid="homepage-making-web-accessible" data-showtext="Show information about W3C, WAI, You" data-hidetext="Hide Section">Hide Section</button>
```

## 📋 Requires developer judgment

These issues **cannot be auto-fixed** because the correct fix depends on
content meaning (alt text, link purpose, reading order). An AI can describe
what needs to change, but a human must decide the actual wording/structure.

- [ ] **WCAG 2.1.2** (critical) × 1 — `iframe` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element_
  - **Fix:** Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next ele
- [ ] **WCAG 2.1.2** (critical) × 1 — `#IFRAME` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 1.4.1** (serious) × 1 — `a` · Affects assistive technology users
  - _Link 'Skip to Content' is distinguished from surrounding text by color alone — no underline, no font-weight difference. _
  - **Fix:** Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-de
- [ ] **WCAG 2.4.3** (moderate) × 1 — `[tabindex]` · Focus jumps to unexpected location
  - _Focus order does not follow visual reading order — focus jumps backwards 4 time(s) during keyboard navigation_
  - **Fix:** Ensure focus order follows logical reading sequence

---
_Generated by APEX Accessibility Platform · scan `92c84ba7` · 2026-04-07 04:14 UTC_