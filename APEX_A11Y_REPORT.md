# ♿ APEX Accessibility Report

| | |
|---|---|
| **Generated** | 2026-04-05 15:53 UTC |
| **Scan ID** | `e51d0d56-2b6f-407f-8d4a-23fe22350177` |
| **Total occurrences** | 795 across all pages |
| **Unique root causes** | 116 distinct issues |
| **Critical** | 43 occurrences |
| **Serious** | 499 occurrences |
| **Auto-patched in this PR** | 3 file(s) |
| **Need developer review** | 17 unique issues |

> **Note on counts:** A single root cause (e.g. missing focus indicator) can appear
> hundreds of times across pages. This report groups by root cause so you fix the
> component once and all occurrences are resolved.

## 🎯 Top root causes to fix first

Fix these components first — each fix resolves dozens of page-level occurrences.

| Priority | Component | Root Cause | Occurrences | Effort | Impact |
|----------|-----------|------------|-------------|--------|--------|
| 1 | Page content | Shift+Tab did not move focus away from element — possib | 12× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 2 | Page content | Shift+Tab did not move focus away from element — possib | 12× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 3 | Page content | Possible keyboard trap: focus stuck on 'Designers' — Ta | 4× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 4 | Media player (AblePlayer) | Possible keyboard trap: focus stuck on '#ableMediaId_0_ | 3× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 5 | Page content | Possible keyboard trap: focus stuck on 'iframe' — Tab k | 2× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 6 | Page content | Shift+Tab did not move focus away from element — possib | 2× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 7 | Page content | Possible keyboard trap: focus stuck on 'Components of W | 2× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 8 | Page content | Possible keyboard trap: focus stuck on 'कोंकणी (Konkani | 2× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 9 | Page content | Shift+Tab did not move focus away from element — possib | 2× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 10 | Page content | Shift+Tab did not move focus away from element — possib | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 11 | Media player (AblePlayer) | Possible keyboard trap: focus stuck on '#ableMediaId_0_ | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 12 | Navigation component | 1 interactive element(s) have no visible focus indicato | 50× | 🟢 Low | Keyboard users cannot see which element is focused |
| 13 | Page content | Page has no H1 heading — screen reader users cannot ide | 50× | 🟠 Medium | Screen readers misread page structure |
| 14 | Page content | Page has no <main> landmark — screen reader users canno | 50× | 🟠 Medium | Screen readers misread page structure |
| 15 | Page content | Link 'Skip to Content' is distinguished from surroundin | 50× | 🟢 Low | Affects assistive technology users |

## ✅ Auto-patched in this PR

The following source files were **directly modified** by APEX.
Review the diff before merging.

| WCAG | Severity | Source File | Line | Fix Type | Description |
|------|----------|-------------|------|----------|-------------|
| 2.4.7 | serious | `collections/_tips/css/tips.css` | 1062 | 🟢 Low | 1 interactive element(s) have no visible focus indicato |
| 2.4.4 | serious | `pages/about/projects/wai-coop/symposium2_day1_transcript.html` | 14 | 🟡 Medium | 2 links share the accessible name "wai projects" but go |
| 2.4.4 | serious | `pages/about/projects/wai-coop/paper107.html` | 120 | 🟡 Medium | 3 links share the accessible name "wcag 3 draft" but go |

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
**Occurrences:** 50 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main` · `index` _+47 more pages_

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

### Issue 3 — WCAG 1.3.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `body`  
**Occurrences:** 50 times across pages  
**User impact:** Screen readers misread page structure  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main` · `index` _+47 more pages_

_Page has no <main> landmark — screen reader users cannot jump directly to main content_

**Before:**
```html
<div id='content'>... </div>
```
**After:**
```html
<main id="main">... </main>
```

### Issue 4 — WCAG 2.5.8 · Serious · 🟢 Low
**Component:** Language selector  
**Element selector:** `.langlist > li:nth-child(2) > a[href="/wai-website/fundamentals/es"][lang="es"][dir="auto"]`  
**Occurrences:** 41 times across pages  
**User impact:** Touch users cannot tap — target too small  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `ar` · `cs` _+38 more pages_

_Target has insufficient size (48px by 23px, should be at least 24px by 24px)_

**Before:**
```css
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/es" dir="auto" translate="no" lang="es">español</a>
```
**After:**
```css
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Issue 5 — WCAG 2.5.8 · Serious · 🟢 Low
**Component:** Language selector  
**Element selector:** `.langlist > li:nth-child(2) > a[lang="ar"][dir="auto"][translate="no"]`  
**Occurrences:** 38 times across pages  
**User impact:** Touch users cannot tap — target too small  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `ar` · `cs` _+35 more pages_

_Target has insufficient size (30.6px by 22px, should be at least 24px by 24px)_

**Before:**
```css
<a style="text-transform: capitalize;" href="/wai-website/standards-guidelines/ar" dir="auto" translate="no" lang="ar">العربية</a>
```
**After:**
```css
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Issue 6 — WCAG 2.5.8 · Serious · 🟢 Low
**Component:** Language selector  
**Element selector:** `.languagelistul > li:nth-child(5) > a[lang="el"][dir="auto"][translate="no"]`  
**Occurrences:** 32 times across pages  
**User impact:** Touch users cannot tap — target too small  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `ar` · `cs` _+29 more pages_

_Target has insufficient size because it is partially obscured (smallest space is 52.6px by 22.5px, should be at least 24px by 24px)_

**Before:**
```css
<a style="text-transform: capitalize;" href="/wai-website/videos/standards-and-benefits/el" lang="el" dir="auto" translate="no">Ελληνικά</a>
```
**After:**
```css
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Issue 7 — WCAG 2.4.7 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `iframe`  
**Occurrences:** 28 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main` · `index` _+25 more pages_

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

### Issue 8 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `#ableMediaId_0-prefs-menu`  
**Occurrences:** 6 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+3 more pages_

_Menu '#ableMediaId_0-prefs-menu': ArrowDown did not move focus to the next menuitem. ARIA menus must support arrow-key navigation — Tab should not be used to navigate between items._

**Before:**
```html
<ul id="ableMediaId_0-prefs-menu" class="able-popup" role="menu" style="display: none;"><li role="menuitem" tabindex="-1">Captions</li><li role="menuitem" tabindex="-1">Descriptions</li><li role="menu
```
**After:**
```html
<ul id="ableMediaId_0-prefs-menu" class="able-popup" role="menu" style="display: none;"><li role="menuitem" tabindex="-1">Captions</li><li role="menuitem" tabindex="-1">Descriptions</li><li role="menu
<!-- Or add: onkeydown="if(e.key==='Enter'||e.key===' ') handler()" tabindex="0" -->
```

### Issue 9 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `#ableMediaId_0-captions-menu`  
**Occurrences:** 6 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+3 more pages_

_Menu '#ableMediaId_0-captions-menu': ArrowDown did not move focus to the next menuitem. ARIA menus must support arrow-key navigation — Tab should not be used to navigate between items._

**Before:**
```html
<ul id="ableMediaId_0-captions-menu" class="able-popup able-popup-captions" role="menu" style="display: none;"><li role="menuitemradio" tabindex="-1" lang="id" aria-checked="false">Bahasa Indonesia</l
```
**After:**
```html
<ul id="ableMediaId_0-captions-menu" class="able-popup able-popup-captions" role="menu" style="display: none;"><li role="menuitemradio" tabindex="-1" lang="id" aria-checked="false">Bahasa Indonesia</l
<!-- Or add: onkeydown="if(e.key==='Enter'||e.key===' ') handler()" tabindex="0" -->
```

### Issue 10 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Navigation component  
**Element selector:** `#ableMediaId_0-transcript-window-menu`  
**Occurrences:** 6 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+3 more pages_

_Menu '#ableMediaId_0-transcript-window-menu': ArrowDown did not move focus to the next menuitem. ARIA menus must support arrow-key navigation — Tab should not be used to navigate between items._

**Before:**
```html
<ul id="ableMediaId_0-transcript-window-menu" class="able-popup" role="menu" style="display: none;"><li role="menuitem" tabindex="-1" data-choice="move">Move</li><li role="menuitem" tabindex="-1" data
```
**After:**
```html
<ul id="ableMediaId_0-transcript-window-menu" class="able-popup" role="menu" style="display: none;"><li role="menuitem" tabindex="-1" data-choice="move">Move</li><li role="menuitem" tabindex="-1" data
<!-- Or add: onkeydown="if(e.key==='Enter'||e.key===' ') handler()" tabindex="0" -->
```

### Issue 11 — WCAG 2.1.2 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `div[role="dialog"].able-transcript-area`  
**Occurrences:** 6 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+3 more pages_

_Dialog has no identifiable close button. Users should be able to dismiss dialogs with Escape or a labelled close button._

**Before:**
```html
<div class="able-transcript-area" role="dialog" aria-label="Transcript" style="display: none;"><div class="able-window-toolbar able-white-controls able-draggable"><div role="alert" class="able-alert" style="display: none; top: 972.25px;"></div><button type="button" tabindex="0" aria-label="Window op
```
### Issue 12 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 6 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `cs` · `ar` · `cs` _+3 more pages_

_2 links share the accessible name "at a glance" but go to different destinations (/wai-website/standards-guidelines/wcag/glance/, /wai-website/standards-guidelines/atag/glance/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="/wai-website/standards-guidelines/wcag/glance/" class="page-link"><span>At a Glance</span></a>
```
**After:**
```html
<a href="/wai-website/standards-guidelines/wcag/glance/" aria-label="at a glance — [specific context here]">...
```

### Issue 13 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-restart`  
**Occurrences:** 5 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+2 more pages_

_Custom button 'Restart' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Restart" class="able-button-handler-restart"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M18 8h-6l2.243-2.243c-1.133-1.133-2.64-1
```
**After:**
```html
<button type="button" onclick="handler()">Restart</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 14 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-rewind`  
**Occurrences:** 5 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+2 more pages_

_Custom button 'Rewind' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Rewind" class="able-button-handler-rewind"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M11.25 3.125v6.25l6.25-6.25v13.75l-6.25-6.
```
**After:**
```html
<button type="button" onclick="handler()">Rewind</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 15 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-forward`  
**Occurrences:** 5 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+2 more pages_

_Custom button 'Forward' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Forward" class="able-button-handler-forward"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M10 16.875v-6.25l-6.25 6.25v-13.75l6.25
```
**After:**
```html
<button type="button" onclick="handler()">Forward</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 16 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-volume`  
**Occurrences:** 5 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+2 more pages_

_Custom button 'Volume' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Volume" class="able-button-handler-volume" aria-controls="ableMediaId_0-volume-slider" aria-expanded="false" aria-describedby="ableMediaId_0-volume-help"><s
```
**After:**
```html
<button type="button" onclick="handler()">Volume</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 17 — WCAG 1.1.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `svg`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+2 more pages_

_Inline <svg> has no accessible name and is not marked as decorative. Add role="img" and aria-label, or add a <title> element inside the SVG, or add aria-hidden="true" if purely decorative._

**Before:**
```html
<svg width="100%" height="100%" viewBox="0 0 100 100" preserveAspectRatio="none"><line x1="100" y1="0" x2="0" y2="100" vector-effect="non-scaling-stroke"></line><line x1="33" y1="100" x2="100" y2="33"
```
**After:**
```html
<svg role="img" aria-label="Description of graphic" width="100%" height="100%" viewBox="0 0 100 100" preserveAspectRatio="none"><line x1="100" y1="0" x2="0" y2="100" vector-effect="non-scaling-stroke"></line><line x1="33" y1="100" x2="100" y2="33"
```

### Issue 18 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-play`  
**Occurrences:** 4 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+1 more pages_

_Custom button 'Play' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Play" class="able-button-handler-play"><svg focusable="false" aria-hidden="true" viewBox="0 0 16 20"><path d="M0 18.393v-16.429q0-0.29 0.184-0.402t0.441 0.0
```
**After:**
```html
<button type="button" onclick="handler()">Play</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 19 — WCAG 2.5.8 · Serious · 🟢 Low
**Component:** Language selector  
**Element selector:** `.langlist > li:nth-child(2) > a[lang="cs"][dir="auto"][translate="no"]`  
**Occurrences:** 4 times across pages  
**User impact:** Touch users cannot tap — target too small  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` _+1 more pages_

_Target has insufficient size (43.7px by 23px, should be at least 24px by 24px)_

**Before:**
```css
<a style="text-transform: capitalize;" href="/wai-website/perspective-videos/cs" dir="auto" translate="no" lang="cs">čeština</a>
```
**After:**
```css
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Issue 20 — WCAG 2.5.8 · Serious · 🟢 Low
**Component:** Language selector  
**Element selector:** `.langlist > li:nth-child(2) > a[href="/wai-website/teach-advocate/es"][lang="es"][dir="auto"]`  
**Occurrences:** 4 times across pages  
**User impact:** Touch users cannot tap — target too small  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` _+1 more pages_

_Target has insufficient size (48px by 23px, should be at least 24px by 24px)_

**Before:**
```css
<a style="text-transform: capitalize;" href="/wai-website/teach-advocate/es" dir="auto" translate="no" lang="es">español</a>
```
**After:**
```css
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Issue 21 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 3 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `cs` · `cs` · `cs`

_2 links share the accessible name "standards/guidelines" but go to different destinations (/wai-website/standards-guidelines/cs, /wai-website/standards-guidelines/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="/wai-website/standards-guidelines/"><span>Standards/<wbr>Guidelines</span></a>
```
**After:**
```html
<a href="/wai-website/standards-guidelines/" aria-label="standards/guidelines — [specific context here]">...
```

### Issue 22 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `index`

_2 links share the accessible name "aria" but go to different destinations (/wai-website/about/groups/ariawg/, /WAI/ARIA/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="/wai-website/about/groups/ariawg/" class="page-link"><span>ARIA</span></a>
```
**After:**
```html
<a href="/wai-website/about/groups/ariawg/" aria-label="aria — [specific context here]">...
```

### Issue 23 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `index`

_2 links share the accessible name "structure" but go to different destinations (/wai-website/tutorials/menus/structure/, /wai-website/tutorials/carousels/structure/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="/wai-website/tutorials/menus/structure/" class="page-link"><span>Structure</span></a>
```
**After:**
```html
<a href="/wai-website/tutorials/menus/structure/" aria-label="structure — [specific context here]">...
```

### Issue 24 — WCAG 2.5.8 · Serious · 🟢 Low
**Component:** Language selector  
**Element selector:** `.langlist > li:nth-child(2) > a[href="/wai-website/design-develop/es"][lang="es"][dir="auto"]`  
**Occurrences:** 2 times across pages  
**User impact:** Touch users cannot tap — target too small  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_Target has insufficient size (48px by 23px, should be at least 24px by 24px)_

**Before:**
```css
<a style="text-transform: capitalize;" href="/wai-website/design-develop/es" dir="auto" translate="no" lang="es">español</a>
```
**After:**
```css
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Issue 25 — WCAG 2.5.8 · Serious · 🟢 Low
**Component:** Language selector  
**Element selector:** `.langlist > li:nth-child(2) > a[href="/wai-website/planning/es"][lang="es"][dir="auto"]`  
**Occurrences:** 2 times across pages  
**User impact:** Touch users cannot tap — target too small  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_Target has insufficient size (48px by 23px, should be at least 24px by 24px)_

**Before:**
```css
<a style="text-transform: capitalize;" href="/wai-website/planning/es" dir="auto" translate="no" lang="es">español</a>
```
**After:**
```css
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Issue 26 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `ar`

_2 links share the accessible name "how to meet wcag 2 (quick reference)" but go to different destinations (https://www.w3.org/WAI/WCAG21/quickref/, https://www.w3.org/WAI/WCAG22/quickref/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="https://www.w3.org/WAI/WCAG21/quickref/" class="page-link"><span>How to Meet WCAG 2 (Quick Reference)</span></a>
```
**After:**
```html
<a href="https://www.w3.org/WAI/WCAG21/quickref/" aria-label="how to meet wcag 2 (quick reference) — [specific context here]">...
```

### Issue 27 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `#status-in-progress-drafts`

_3 links share the accessible name "wcag 3 draft" but go to different destinations (/wai-website/standards-guidelines/wcag/wcag3-intro/, https://www.w3.org/TR/wcag-3.0/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="/wai-website/standards-guidelines/wcag/wcag3-intro/" aria-current="page"><span>WCAG 3 Draft</span></a>
```
**After:**
```html
<a href="/wai-website/standards-guidelines/wcag/wcag3-intro/" aria-label="wcag 3 draft — [specific context here]">...
```

### Issue 28 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `#markdown-toc-model`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `#status-in-progress-drafts`

_2 links share the accessible name "conformance approach" but go to different destinations (#model, https://www.w3.org/TR/wcag-3.0-explainer/#conformance-models). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="#model" id="markdown-toc-model">Conformance approach</a>
```
**After:**
```html
<a href="#model" aria-label="conformance approach — [specific context here]">...
```

### Issue 29 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `#main`

_4 links share the accessible name "carlos muncharaz" but go to different destinations (http://www.muncharaz.eu/, https://www.muncharaz.eu/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="http://www.muncharaz.eu/" rel="nofollow noopener" target="_blank">Carlos Muncharaz <svg focusable="false" aria-label="new tab/window" class="icon-external-link "><use xlink:href="/wai-website
```
**After:**
```html
<a href="http://www.muncharaz.eu/" aria-label="carlos muncharaz — [specific context here]">...
```

### Issue 30 — WCAG 1.4.3 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `h3`  
**Occurrences:** 2 times across pages  
**User impact:** Text unreadable for low-vision users  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index`

_Color contrast ratio 2.67:1 is below the 3:1 minimum for large text. Text: 'Media player'_

**Before:**
```css
<h3 class="able-offscreen">Media player</h3>
```
**After:**
```css
/* Use contrast checker: https://webaim.org/resources/contrastchecker/ */
/* Example fix: */
color: #595959;  /* 7.0:1 on white */
/* Or darken text / lighten background */
```

### Issue 31 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_2 links share the accessible name "wai@w3.org" but go to different destinations (mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20e-mail%20list., mailto:wai@w3.org). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="mailto:wai@w3.org">wai@w3.org</a>
```
**After:**
```html
<a href="mailto:wai@w3.org" aria-label="wai@w3.org — [specific context here]">...
```

### Issue 32 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_2 links share the accessible name "wai@w3.org" but go to different destinations (mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20e-mail%20list., mailto:wai@w3.org?subject=%5BWAI%20site%20accessibility%5D%20). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="mailto:wai@w3.org?subject=%5BWAI%20site%20accessibility%5D%20">wai@w3.org</a>
```
**After:**
```html
<a href="mailto:wai@w3.org?subject=%5BWAI%20site%20accessibility%5D%20" aria-label="wai@w3.org — [specific context here]">...
```

### Issue 33 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_3 links share the accessible name "wai@w3.org" but go to different destinations (mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20e-mail%20list., mailto:wai@w3.org, mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20email%20list.). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20email%20
```
**After:**
```html
<a href="mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20email%20list." aria-label="wai@w3.org — [specific context here]">...
```

### Issue 34 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `#markdown-toc-support-wai-financially`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_2 links share the accessible name "support wai financially" but go to different destinations (#support-wai-financially, /wai-website/about/support/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="#support-wai-financially" id="markdown-toc-support-wai-financially">Support WAI Financially</a>
```
**After:**
```html
<a href="#support-wai-financially" aria-label="support wai financially — [specific context here]">...
```

### Issue 35 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_2 links share the accessible name "liability" but go to different destinations (https://www.w3.org/policies/#disclaimers, https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer">liability</a>
```
**After:**
```html
<a href="https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer" aria-label="liability — [specific context here]">...
```

### Issue 36 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `cs`

_2 links share the accessible name "wai-age" but go to different destinations (https://www.w3.org/WAI/WAI-AGE/, https://www.w3.org/WAI/EO/2008/wai-age-tf). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="https://www.w3.org/WAI/EO/2008/wai-age-tf">WAI-AGE</a>
```
**After:**
```html
<a href="https://www.w3.org/WAI/EO/2008/wai-age-tf" aria-label="wai-age — [specific context here]">...
```

### Issue 37 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_2 links share the accessible name "public-wai-announce-request@w3.org" but go to different destinations (mailto:public-wai-announce-request@w3.org?subject=unsubscribe, mailto:public-wai-announce-request@w3.org?subject=subscribe). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="mailto:public-wai-announce-request@w3.org?subject=subscribe">public-wai-announce-request@w3.org</a>
```
**After:**
```html
<a href="mailto:public-wai-announce-request@w3.org?subject=subscribe" aria-label="public-wai-announce-request@w3.org — [specific context here]">...
```

### Issue 38 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-play`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index`

_Custom button 'Pause' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Pause" class="able-button-handler-play"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M0 18.036v-15.714q0-0.29 0.212-0.502t0.502-0.
```
**After:**
```html
<button type="button" onclick="handler()">Pause</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 39 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_2 links share the accessible name "planning and managing accessibility" but go to different destinations (/wai-website/planning-and-managing/, #planning). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="/wai-website/planning-and-managing/" class="page-link"><span>Planning and Managing Accessibility</span></a>
```
**After:**
```html
<a href="/wai-website/planning-and-managing/" aria-label="planning and managing accessibility — [specific context here]">...
```

### Issue 40 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index`

_3 links share the accessible name "all translations" but go to different destinations (/translations, /wai-website/translations/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a href="/wai-website/translations/">All Translations <svg focusable="false" aria-hidden="true" class="icon-translations "><use xlink:href="/wai-website/assets/images/icons.svg#icon-translations"></us
```
**After:**
```html
<a href="/wai-website/translations/" aria-label="all translations — [specific context here]">...
```

## 📋 Requires developer judgment

These issues **cannot be auto-fixed** because the correct fix depends on
content meaning (alt text, link purpose, reading order). An AI can describe
what needs to change, but a human must decide the actual wording/structure.

- [ ] **WCAG 2.1.2** (critical) × 2 — `iframe` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element_
  - **Fix:** Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next ele
- [ ] **WCAG 2.1.2** (critical) × 2 — `#IFRAME` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical) × 12 — `#A` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical) × 2 — `.page-link` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'Components of Web Accessibility' — Tab key not moving to next element_
  - **Fix:** Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'Components of Web Accessibility' — Tab k
- [ ] **WCAG 2.1.2** (critical) × 1 — `#SUMMARY` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical) × 1 — `#ableMediaId_0_youtube` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not moving to next element_
  - **Fix:** Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not mo
- [ ] **WCAG 2.1.2** (critical) × 4 — `.page-link` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'Designers' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 12 — `#A` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical) × 3 — `#ableMediaId_0_youtube` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 2 — `summary` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'कोंकणी (Konkani)' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 2 — `#SUMMARY` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 1.4.1** (serious) × 50 — `a` · Affects assistive technology users
  - _Link 'Skip to Content' is distinguished from surrounding text by color alone — no underline, no font-weight difference. _
  - **Fix:** Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-de
- [ ] **WCAG 1.4.1** (serious) × 41 — `a.page-link` · Affects assistive technology users
  - _Link 'What We're Working On' is distinguished from surrounding text by color alone — no underline, no font-weight differ_
  - **Fix:** Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-de
- [ ] **WCAG 1.4.1** (serious) × 2 — `a.video-link` · Affects assistive technology users
  - _Link 'مقدمة فيديو إلى ولوجية الويب ومعايير W3C' is distinguished from surrounding text by color alone — no underline, no_
  - **Fix:** Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-de
- [ ] **WCAG 4.1.2** (serious) × 1 — `#main > details > summary` · Screen reader cannot identify or operate this control
  - _Element has focusable descendants_
  - **Fix:** Replace non-semantic element with <button> or add ARIA name
- [ ] **WCAG 2.4.3** (moderate) × 28 — `[tabindex]` · Focus jumps to unexpected location
  - _Focus order does not follow visual reading order — focus jumps backwards 4 time(s) during keyboard navigation_
  - **Fix:** Ensure focus order follows logical reading sequence
- [ ] **WCAG 1.3.2** (moderate) × 6 — `.able-left-controls (left float), .able-left-controls (left float), .able-right-controls (right float)` · Affects assistive technology users
  - _Float-based layout may create a reading order mismatch — DOM order differs from visual order for: .able-left-controls (l_
  - **Fix:** Float-based layout may create a reading order mismatch — DOM order differs from visual order for: .able-left-controls (l

---
_Generated by APEX Accessibility Platform · scan `e51d0d56` · 2026-04-05 15:53 UTC_