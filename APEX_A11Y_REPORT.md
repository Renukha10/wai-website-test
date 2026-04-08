# ♿ APEX Accessibility Report

| | |
|---|---|
| **Generated** | 2026-04-08 22:10 UTC |
| **Scan ID** | `14b3c62c-b665-41ad-9dfe-d22b66cda631` |
| **Total occurrences** | 1910 across all pages |
| **Unique root causes** | 193 distinct issues |
| **Critical** | 117 occurrences |
| **Serious** | 1208 occurrences |
| **Auto-patched in this PR** | 77 file(s) |
| **Need developer review** | 15 unique issues |

> **Note on counts:** A single root cause (e.g. missing focus indicator) can appear
> hundreds of times across pages. This report groups by root cause so you fix the
> component once and all occurrences are resolved.

## 🎯 Top root causes to fix first

Fix these components first — each fix resolves dozens of page-level occurrences.

| Priority | Component | Root Cause | Occurrences | Effort | Impact |
|----------|-----------|------------|-------------|--------|--------|
| 1 | Page content | Shift+Tab did not move focus away from element — possib | 49× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 2 | Page content | Possible keyboard trap: focus stuck on 'Needs Translati | 15× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 3 | Media player (AblePlayer) | Possible keyboard trap: focus stuck on '#ableMediaId_0_ | 13× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 4 | Page content | Shift+Tab did not move focus away from element — possib | 8× | 🔴 High | Keyboard users are trapped — cannot escape |
| 5 | Page content | Possible keyboard trap: focus stuck on 'Components of W | 8× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 6 | Page content | Shift+Tab did not move focus away from element — possib | 7× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 7 | Page content | Shift+Tab did not move focus away from element — possib | 4× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 8 | Page content | Possible keyboard trap: focus stuck on 'Secciones relac | 4× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 9 | Page content | Shift+Tab did not move focus away from element — possib | 2× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 10 | Page content | Possible keyboard trap: focus stuck on '4' — Tab key no | 2× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 11 | Page content | Possible keyboard trap: focus stuck on 'iframe' — Tab k | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 12 | Page content | Possible keyboard trap: focus stuck on 'iframe' — Tab k | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 13 | Page content | Possible keyboard trap: focus stuck on 'Tutorial de tab | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 14 | Page content | Possible keyboard trap: focus stuck on 'Tutoriel : tabl | 1× | 🟠 Medium | Keyboard users are trapped — cannot escape |
| 15 | Media player (AblePlayer) | aria-labelledby="transcription" references an ID that d | 1× | 🟡 Medium | Screen reader cannot identify or operate this control |

## ✅ Auto-patched in this PR

The following source files were **directly modified** by APEX.
Review the diff before merging.

| WCAG | Severity | Source File | Line | Fix Type | Description |
|------|----------|-------------|------|----------|-------------|
| full-file-ai | — | `pages/teach-advocate/curricula/content-author/structure.md` |  | 🟠 Medium | 4 fixes |
| full-file-ai | — | `pages/test-evaluate/index.fr.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `pages/about/accessibility-statement.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `pages/about/support.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `pages/about/using-wai-material.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `collections/_audiences/index.md` |  | 🟠 Medium | 192 fixes |
| full-file-ai | — | `pages/fundamentals/introduction/video-introduction/index.pl.md` |  | 🟠 Medium | 31 fixes |
| full-file-ai | — | `pages/fundamentals/components/index.fr.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `news/subscribe.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `pages/about/projects/wai-coop/paper103.html` |  | 🟠 Medium | 9 fixes |
| full-file-ai | — | `pages/design-develop/tutorials/forms/grouping.md` |  | 🟠 Medium | 7 fixes |
| full-file-ai | — | `pages/sitemap.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `pages/about/projects/index.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `pages/standards-guidelines/wcag/glance.fr.md` |  | 🟠 Medium | 7 fixes |
| full-file-ai | — | `pages/fundamentals/introduction/video-introduction/index.fr.md` |  | 🟠 Medium | 28 fixes |
| full-file-ai | — | `pages/standards-guidelines/wcag/glance.md` |  | 🟠 Medium | 6 fixes |
| full-file-ai | — | `pages/standards-guidelines/cognitive.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `pages/fundamentals/introduction/video-introduction/index.es.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `collections/_posts/2021-01-21-WCAG3.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `pages/standards-guidelines/wcag/wcag3-intro.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `pages/about/update.md` |  | 🟠 Medium | 3 fixes |
| full-file-ai | — | `pages/fundamentals/introduction/index.cs.md` |  | 🟠 Medium | 3 fixes |
| full-file-ai | — | `pages/fundamentals/introduction/index.de.md` |  | 🟠 Medium | 5 fixes |
| full-file-ai | — | `pages/fundamentals/introduction/index.es.md` |  | 🟠 Medium | 11 fixes |
| full-file-ai | — | `pages/fundamentals/introduction/index.fr.md` |  | 🟠 Medium | 7 fixes |
| full-file-ai | — | `collections/_perspective-videos/index.cs.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `pages/fundamentals/index.fr.md` |  | 🟠 Medium | 5 fixes |
| full-file-ai | — | `pages/about/groups/ig.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `pages/design-develop/media-guide/player.fr.md` |  | 🟠 Medium | 9 fixes |
| full-file-ai | — | `index.md` |  | 🟠 Medium | 90 fixes |
| full-file-ai | — | `pages/fundamentals/introduction/index.md` |  | 🟠 Medium | 8 fixes |
| full-file-ai | — | `pages/teach-advocate/index.fr.md` |  | 🟠 Medium | 3 fixes |
| full-file-ai | — | `pages/customize-design.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `collections/_posts/2026-03-03-wcag3.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `pages/about/translating/reviewing.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `pages/standards-guidelines/index.cs.md` |  | 🟠 Medium | 3 fixes |
| full-file-ai | — | `pages/design-develop/tutorials/forms/notifications.md` |  | 🟠 Medium | 25 fixes |
| full-file-ai | — | `pages/standards-guidelines/linking.md` |  | 🟠 Medium | 1 fixes |
| full-file-ai | — | `pages/standards-guidelines/wai-aria.md` |  | 🟠 Medium | 2 fixes |
| full-file-ai | — | `pages/teach-advocate/curricula/developer/images.md` |  | 🟠 Medium | 6 fixes |

## 🔧 Developer fix queue

> **AI-assisted** means APEX can suggest the exact code change, but a developer
> must review the suggestion before applying — the AI cannot verify semantic
> correctness (e.g. whether an `aria-label` text is meaningful).
>
> **Developer review required** means the fix needs human judgment —
> it is NOT that AI cannot suggest anything, but that the fix depends on
> content decisions (alt text meaning, reading order, link purpose).

### Issue 1 — WCAG 2.1.2 · Critical · 🔴 High
**Component:** Page content  
**Element selector:** `#A`  
**Occurrences:** 8 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `index` · `index` _+5 more pages_

_Shift+Tab did not move focus away from element — possible keyboard trap_

**Before:**
```html
#A
```
### Issue 2 — WCAG 2.1.2 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `#IFRAME`  
**Occurrences:** 2 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `#main`

_Shift+Tab did not move focus away from element — possible keyboard trap_

**Before:**
```html
#IFRAME
```
**After:**
```html
<iframe id="IFRAME" tabindex="0" onkeydown="if(event.shiftKey && event.key==='Tab') { this.previousElementSibling?.focus(); }"></iframe>
```

### Issue 3 — WCAG 2.1.2 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `iframe`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `#main`

_Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element_

**Before:**
```html
<iframe></iframe>
```
**After:**
```html
<iframe title="Embedded content" tabindex="0"></iframe>
```

### Issue 4 — WCAG 2.1.2 · Critical · 🟠 Medium
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 1 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `fr`

_Possible keyboard trap: focus stuck on 'Tutoriel : tableaux (en anglais)' — Tab key not moving to next element_

**Before:**
```html
<a>Tutoriel : tableaux (en anglais)</a>
```
**After:**
```html
<a href="#" tabindex="0">Tutoriel : tableaux (en anglais)</a>
```

### Issue 5 — WCAG 4.1.2 · Critical · 🟡 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `table`  
**Occurrences:** 1 times across pages  
**User impact:** Screen reader cannot identify or operate this control  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `fr`

_aria-labelledby="transcription" references an ID that does not exist in the DOM. This element will have no accessible name._

**Before:**
```html
<table aria-labelledby="transcription">
  <tbody>
    <tr>
      <th>Audio</th>
      <th>Visuel</th>
    </tr>
    <tr>
      <td>Évaluer l’accessibilité Web&nbsp;: vue d’ensemble des ressources</td>
      <td>Évaluer l’accessibilité Web&nbsp;: vue d’ensemble des ressources.</td>
    </tr>
    <tr>
```
**After:**
```html
<table aria-label="Describe this element">
  <tbody>
    <tr>
      <th>Audio</th>
      <th>Visuel</th>
    </tr>
    <tr>
      <td>Évaluer l’accessibilité Web&nbsp;: vue d’ensemble des ressources</td>
      <td>Évaluer l’accessibilité Web&nbsp;: vue d’ensemble des ressources.</td>
    </tr>
    <
```

### Issue 6 — WCAG 2.4.7 · Serious · 🟢 Low
**Component:** Navigation component  
**Element selector:** `#openmenu`  
**Occurrences:** 100 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main` · `index` _+97 more pages_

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

### Issue 9 — WCAG 1.4.1 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `a`  
**Occurrences:** 100 times across pages  
**User impact:** Affects assistive technology users  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main` · `index` _+97 more pages_

_Link 'Skip to Content' is distinguished from surrounding text by color alone — no underline, no font-weight difference. Users with color blindness may not recognise it as a link._

**Before:**
```css
a { color: rgb(0, 51, 102); text-decoration: none; }
```
**After:**
```css
a { color: rgb(0, 51, 102); text-decoration: underline; }
/* or at minimum: */
a:hover, a:focus { text-decoration: underline; }
```

### Issue 10 — WCAG 1.4.1 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 89 times across pages  
**User impact:** Affects assistive technology users  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `index` _+86 more pages_

_Link 'What We're Working On' is distinguished from surrounding text by color alone — no underline, no font-weight difference. Users with color blindness may not recognise it as a link._

**Before:**
```css
a { color: rgb(255, 255, 255); text-decoration: none; }
```
**After:**
```css
a { color: rgb(255, 255, 255); text-decoration: underline; }
/* or at minimum: */
a:hover, a:focus { text-decoration: underline; }
```

### Issue 11 — WCAG 2.4.7 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `iframe`  
**Occurrences:** 53 times across pages  
**User impact:** Keyboard users cannot see which element is focused  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `#main` · `index` _+50 more pages_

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

### Issue 12 — WCAG 2.1.2 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `div[role="dialog"].able-transcript-area`  
**Occurrences:** 21 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `cs` _+18 more pages_

_Dialog has no identifiable close button. Users should be able to dismiss dialogs with Escape or a labelled close button._

**Before:**
```html
<div class="able-transcript-area" role="dialog" aria-label="Transcript" style="display: none;"><div class="able-window-toolbar able-white-controls able-draggable"><div role="alert" class="able-alert" style="display: none; top: 972.25px;"></div><button type="button" tabindex="0" aria-label="Window op
```
### Issue 13 — WCAG 1.1.1 · Serious · 🟠 Medium
**Component:** Page content  
**Element selector:** `svg`  
**Occurrences:** 18 times across pages  
**User impact:** Screen reader users get no image description  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `es` _+15 more pages_

_Inline <svg> has no accessible name and is not marked as decorative. Add role="img" and aria-label, or add a <title> element inside the SVG, or add aria-hidden="true" if purely decorative._

**Before:**
```html
<svg width="100%" height="100%" viewBox="0 0 100 100" preserveAspectRatio="none"><line x1="100" y1="0" x2="0" y2="100" vector-effect="non-scaling-stroke"></line><line x1="33" y1="100" x2="100" y2="33"
```
**After:**
```html
<svg role="img" aria-label="Description of graphic" width="100%" height="100%" viewBox="0 0 100 100" preserveAspectRatio="none"><line x1="100" y1="0" x2="0" y2="100" vector-effect="non-scaling-stroke"></line><line x1="33" y1="100" x2="100" y2="33"
```

### Issue 14 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-volume`  
**Occurrences:** 16 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `cs` _+13 more pages_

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

### Issue 15 — WCAG 2.1.2 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `div[role="dialog"].able-resize-form.able-modal-dialog`  
**Occurrences:** 12 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `es` · `fr` · `fr` _+9 more pages_

_Dialog has no identifiable close button. Users should be able to dismiss dialogs with Escape or a labelled close button._

**Before:**
```html
<div class="able-resize-form able-modal-dialog" aria-labelledby="modalTitle-815859366" aria-hidden="true" role="dialog" aria-modal="true" style="width: 20em;"><button class="modalCloseButton" title="Cerrar cuadro de diálogo" aria-label="Cerrar cuadro de diálogo">X</button><h1 id="modalTitle-81585936
```
### Issue 16 — WCAG 2.1.2 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `div[role="dialog"].able-prefs-form.able-prefs-form-captions`  
**Occurrences:** 12 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `es` · `fr` · `fr` _+9 more pages_

_Dialog has no identifiable close button. Users should be able to dismiss dialogs with Escape or a labelled close button._

**Before:**
```html
<div class="able-prefs-form able-prefs-form-captions able-modal-dialog" aria-labelledby="modalTitle-708646626" aria-hidden="true" role="dialog" aria-modal="true" style="width: 32em;"><button class="modalCloseButton" title="Cerrar cuadro de diálogo" aria-label="Cerrar cuadro de diálogo">X</button><h1
```
### Issue 17 — WCAG 2.1.2 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `div[role="dialog"].able-prefs-form.able-prefs-form-descriptions`  
**Occurrences:** 12 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `es` · `fr` · `fr` _+9 more pages_

_Dialog has no identifiable close button. Users should be able to dismiss dialogs with Escape or a labelled close button._

**Before:**
```html
<div class="able-prefs-form able-prefs-form-descriptions able-modal-dialog" aria-labelledby="modalTitle-364303160" aria-hidden="true" role="dialog" aria-modal="true" style="width: 32em;"><button class="modalCloseButton" title="Cerrar cuadro de diálogo" aria-label="Cerrar cuadro de diálogo">X</button
```
### Issue 18 — WCAG 2.1.2 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `div[role="dialog"].able-prefs-form.able-prefs-form-keyboard`  
**Occurrences:** 12 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `es` · `fr` · `fr` _+9 more pages_

_Dialog has no identifiable close button. Users should be able to dismiss dialogs with Escape or a labelled close button._

**Before:**
```html
<div class="able-prefs-form able-prefs-form-keyboard able-modal-dialog" aria-labelledby="modalTitle-255411799" aria-hidden="true" role="dialog" aria-modal="true" style="width: 32em;"><button class="modalCloseButton" title="Cerrar cuadro de diálogo" aria-label="Cerrar cuadro de diálogo">X</button><h1
```
### Issue 19 — WCAG 2.1.2 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `div[role="dialog"].able-prefs-form.able-prefs-form-transcript`  
**Occurrences:** 12 times across pages  
**User impact:** Keyboard users are trapped — cannot escape  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `es` · `fr` · `fr` _+9 more pages_

_Dialog has no identifiable close button. Users should be able to dismiss dialogs with Escape or a labelled close button._

**Before:**
```html
<div class="able-prefs-form able-prefs-form-transcript able-modal-dialog" aria-labelledby="modalTitle-281731046" aria-hidden="true" role="dialog" aria-modal="true" style="width: 32em;"><button class="modalCloseButton" title="Cerrar cuadro de diálogo" aria-label="Cerrar cuadro de diálogo">X</button><
```
### Issue 20 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-play`  
**Occurrences:** 11 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `cs` · `es` _+8 more pages_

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

### Issue 21 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-restart`  
**Occurrences:** 9 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `cs` _+6 more pages_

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

### Issue 22 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-rewind`  
**Occurrences:** 9 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `cs` _+6 more pages_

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

### Issue 23 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-forward`  
**Occurrences:** 9 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `index` · `cs` _+6 more pages_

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

### Issue 24 — WCAG 1.4.3 · Serious · 🟢 Low
**Component:** Page content  
**Element selector:** `h3`  
**Occurrences:** 9 times across pages  
**User impact:** Text unreadable for low-vision users  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `index` · `es` · `fr` _+6 more pages_

_Color contrast ratio 2.67:1 is below the 3:1 minimum for large text. Text: 'Media player'_

**Before:**
```css
color: #767676; /* fails 4.5:1 on white */
```
**After:**
```css
color: #595959;  /* 7.0:1 on white — adjust to match your palette */
/* Verify: https://webaim.org/resources/contrastchecker/ */
```

### Issue 25 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-play`  
**Occurrences:** 7 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `fr` · `fr` · `fr` _+4 more pages_

_Custom button 'Lecture' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Lecture" class="able-button-handler-play"><svg focusable="false" aria-hidden="true" viewBox="0 0 16 20"><path d="M0 18.393v-16.429q0-0.29 0.184-0.402t0.441
```
**After:**
```html
<button type="button" onclick="handler()">Lecture</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 26 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-restart`  
**Occurrences:** 7 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `fr` · `fr` · `fr` _+4 more pages_

_Custom button 'Redémarrer' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Redémarrer" class="able-button-handler-restart"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M18 8h-6l2.243-2.243c-1.133-1.133-2.6
```
**After:**
```html
<button type="button" onclick="handler()">Redémarrer</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 27 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-rewind`  
**Occurrences:** 7 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `fr` · `fr` · `fr` _+4 more pages_

_Custom button 'Reculer' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Reculer" class="able-button-handler-rewind"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M11.25 3.125v6.25l6.25-6.25v13.75l-6.25-6
```
**After:**
```html
<button type="button" onclick="handler()">Reculer</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 28 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-forward`  
**Occurrences:** 7 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `fr` · `fr` · `fr` _+4 more pages_

_Custom button 'Avancer' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Avancer" class="able-button-handler-forward"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M10 16.875v-6.25l-6.25 6.25v-13.75l6.25
```
**After:**
```html
<button type="button" onclick="handler()">Avancer</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 29 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 6 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `fr` · `es` · `fr` _+3 more pages_

_2 links share the accessible name "images" but go to different destinations (/wai-website/curricula/content-author-modules/images/, /wai-website/curricula/developer-modules/images/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="/wai-website/curricula/developer-modules/images/" class="page-link"><span>Images</span></a>
```
**After:**
```html
<a href="/wai-website/curricula/developer-modules/images/" aria-label="images — [specific context here]">...
```

### Issue 30 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 6 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `fr` · `fr` · `fr` _+3 more pages_

_2 links share the accessible name "en bref" but go to different destinations (/wai-website/standards-guidelines/atag/glance/fr, /wai-website/standards-guidelines/wcag/glance/fr). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="fr" href="/wai-website/standards-guidelines/wcag/glance/fr" class="page-link"><span>En bref</span></a>
```
**After:**
```html
<a href="/wai-website/standards-guidelines/wcag/glance/fr" aria-label="en bref — [specific context here]">...
```

### Issue 31 — WCAG 2.4.4 · Serious · 🟡 Medium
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

### Issue 32 — WCAG 1.4.1 · Serious · 🟢 Low
**Component:** Media player (AblePlayer)  
**Element selector:** `a.video-link`  
**Occurrences:** 6 times across pages  
**User impact:** Affects assistive technology users  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `ar` · `cs` · `de` _+3 more pages_

_Link 'مقدمة فيديو إلى ولوجية الويب ومعايير W3C' is distinguished from surrounding text by color alone — no underline, no font-weight difference. Users with color blindness may not recognise it as a link._

**Before:**
```css
a { color: rgb(0, 42, 86); text-decoration: none; }
```
**After:**
```css
a { color: rgb(0, 42, 86); text-decoration: underline; }
/* or at minimum: */
a:hover, a:focus { text-decoration: underline; }
```

### Issue 33 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 5 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `es` · `fr` _+2 more pages_

_2 links share the accessible name "structure" but go to different destinations (/wai-website/tutorials/carousels/structure/, /wai-website/tutorials/menus/structure/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="/wai-website/tutorials/menus/structure/" class="page-link"><span>Structure</span></a>
```
**After:**
```html
<a href="/wai-website/tutorials/menus/structure/" aria-label="structure — [specific context here]">...
```

### Issue 34 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-restart`  
**Occurrences:** 3 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `es` · `es` · `es`

_Custom button 'Reiniciar' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Reiniciar" class="able-button-handler-restart"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M18 8h-6l2.243-2.243c-1.133-1.133-2.64
```
**After:**
```html
<button type="button" onclick="handler()">Reiniciar</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 35 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-rewind`  
**Occurrences:** 3 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `es` · `es` · `es`

_Custom button 'Rebobinar' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Rebobinar" class="able-button-handler-rewind"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M11.25 3.125v6.25l6.25-6.25v13.75l-6.25
```
**After:**
```html
<button type="button" onclick="handler()">Rebobinar</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 36 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-forward`  
**Occurrences:** 3 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `es` · `es` · `es`

_Custom button 'Adelantar' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Adelantar" class="able-button-handler-forward"><svg focusable="false" aria-hidden="true" viewBox="0 0 20 20"><path d="M10 16.875v-6.25l-6.25 6.25v-13.75l6.2
```
**After:**
```html
<button type="button" onclick="handler()">Adelantar</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 37 — WCAG 2.1.1 · Serious · 🟠 Medium
**Component:** Media player (AblePlayer)  
**Element selector:** `.able-button-handler-volume`  
**Occurrences:** 3 times across pages  
**User impact:** Keyboard-only users cannot reach this element  
**Fix type:** ⚙️ Deterministic fix  
**Pages affected:** `es` · `es` · `es`

_Custom button 'Volumen' uses role='button' but has no keyboard event handler — Enter and Space won't activate it_

**Before:**
```html
<div role="button" tabindex="0" aria-label="Volumen" class="able-button-handler-volume" aria-controls="ableMediaId_0-volume-slider" aria-expanded="false" aria-describedby="ableMediaId_0-volume-help"><
```
**After:**
```html
<button type="button" onclick="handler()">Volumen</button>
<!-- Or keep div but add: -->
<!-- onkeydown="if(e.key==='Enter'||e.key===' ') handler()" -->
```

### Issue 38 — WCAG 2.4.4 · Serious · 🟡 Medium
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

### Issue 39 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `index`

_2 links share the accessible name "aria" but go to different destinations (/WAI/ARIA/, /wai-website/about/groups/ariawg/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="/wai-website/about/groups/ariawg/" class="page-link"><span>ARIA</span></a>
```
**After:**
```html
<a href="/wai-website/about/groups/ariawg/" aria-label="aria — [specific context here]">...
```

### Issue 40 — WCAG 2.4.4 · Serious · 🟡 Medium
**Component:** Page content  
**Element selector:** `a.page-link`  
**Occurrences:** 2 times across pages  
**User impact:** Screen reader users cannot tell links apart  
**Fix type:** 🤖 AI can suggest fix — developer must review  
**Pages affected:** `index` · `ar`

_2 links share the accessible name "how to meet wcag 2 (quick reference)" but go to different destinations (https://www.w3.org/WAI/WCAG22/quickref/, https://www.w3.org/WAI/WCAG21/quickref/). Screen reader users navigating by links cannot distinguish them._

**Before:**
```html
<a lang="en" href="https://www.w3.org/WAI/WCAG21/quickref/" class="page-link"><span>How to Meet WCAG 2 (Quick Reference)</span></a>
```
**After:**
```html
<a href="https://www.w3.org/WAI/WCAG21/quickref/" aria-label="how to meet wcag 2 (quick reference) — [specific context here]">...
```

## 📋 Requires developer judgment

These issues **cannot be auto-fixed** because the correct fix depends on
content meaning (alt text, link purpose, reading order). An AI can describe
what needs to change, but a human must decide the actual wording/structure.

- [ ] **WCAG 2.1.2** (critical) × 1 — `iframe` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element_
  - **Fix:** Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next ele
- [ ] **WCAG 2.1.2** (critical) × 4 — `#A` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical) × 2 — `.footnote` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on '4' — Tab key not moving to next element_
  - **Fix:** Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on '4' — Tab key not moving to next element
- [ ] **WCAG 2.1.2** (critical) × 1 — `a` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'Tutorial de tablas (en Inglés)' — Tab key not moving to next element_
  - **Fix:** Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'Tutorial de tablas (en Inglés)' — Tab ke
- [ ] **WCAG 2.1.2** (critical) × 49 — `#A` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical) × 8 — `.page-link` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'Components of Web Accessibility' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 7 — `#SUMMARY` · Keyboard users are trapped — cannot escape
  - _Shift+Tab did not move focus away from element — possible keyboard trap_
  - **Fix:** Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical) × 15 — `a` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'Needs Translation News' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 4 — `summary` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on 'Secciones relacionadas con Preety' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical) × 13 — `#ableMediaId_0_youtube` · Keyboard users are trapped — cannot escape
  - _Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not moving to next element_
  - **Fix:** Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.5.8** (serious) × 321 — `.langlist > li:nth-child(1) > a[href$="business-case/"][dir="auto"][translate="no"]` · Touch users cannot tap — target too small
  - _Target has insufficient size (102px by 23px, should be at least 24px by 24px)_
  - **Fix:** Increase touch/click target to minimum 24×24px
- [ ] **WCAG 2.1.1** (serious) × 62 — `#ableMediaId_0-prefs-menu` · Keyboard-only users cannot reach this element
  - _Menu '#ableMediaId_0-prefs-menu': ArrowDown did not move focus to the next menuitem. ARIA menus must support arrow-key n_
  - **Fix:** Add ArrowDown/ArrowUp keyboard handler for menu navigation
- [ ] **WCAG 4.1.2** (serious) × 1 — `#main > details > summary` · Screen reader cannot identify or operate this control
  - _Element has focusable descendants_
  - **Fix:** Fix WCAG 4.1.2: Element has focusable descendants
- [ ] **WCAG 2.4.3** (moderate) × 61 — `[tabindex]` · Focus jumps to unexpected location
  - _Focus order does not follow visual reading order — focus jumps backwards 4 time(s) during keyboard navigation_
  - **Fix:** Ensure focus order follows logical reading sequence
- [ ] **WCAG 1.3.2** (moderate) × 10 — `.pull (right float), .pull (right float), .pull (right float)` · Affects assistive technology users
  - _Float-based layout may create a reading order mismatch — DOM order differs from visual order for: .pull (right float), ._
  - **Fix:** Float-based layout may create a reading order mismatch — DOM order differs from visual order for: .pull (right float), .

---
_Generated by APEX Accessibility Platform · scan `14b3c62c` · 2026-04-08 22:10 UTC_