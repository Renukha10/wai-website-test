# APEX Accessibility Report

| | |
|---|---|
| **Generated** | 2026-04-05 13:26 UTC |
| **Scan ID** | `cde5d83f-be22-41fc-aec5-709bf404da49` |
| **Total violations** | 795 (43 critical, 499 serious) |
| **Auto-patched in this PR** | 1 |
| **Fixable (before/after below)** | 531 |
| **Require manual judgment** | 171 |

## ✅ Auto-patched in this PR

| WCAG | Severity | File | Description |
|------|----------|------|-------------|
| 2.4.7 | serious | `collections/_tips/css/tips.css:1062` | 1 interactive element(s) have no visible focus indicator: #openmenu |

## 🔧 Fix guide — apply these changes in your source

> These violations have deterministic fixes. Copy the **After** block into your template source.

### Fix 1 — WCAG 2.4.7 (serious)
**Element:** `#openmenu`  
**Issue:** 1 interactive element(s) have no visible focus indicator: #openmenu  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 2 — WCAG 2.4.7 (serious)
**Element:** `iframe`  
**Issue:** 3 interactive element(s) have no visible focus indicator when reached via keyboard Tab: iframe  
**How:** Add visible focus ring with CSS :focus-visible

**Before:**
```html
:focus { outline: none; }  /* removes focus ring */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
  border-radius: 2px;
}
```

### Fix 3 — WCAG 2.4.7 (serious)
**Element:** `#openmenu`  
**Issue:** 1 interactive element(s) have no visible focus indicator: #openmenu  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 4 — WCAG 2.4.7 (serious)
**Element:** `iframe`  
**Issue:** 3 interactive element(s) have no visible focus indicator when reached via keyboard Tab: iframe  
**How:** Add visible focus ring with CSS :focus-visible

**Before:**
```html
:focus { outline: none; }  /* removes focus ring */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
  border-radius: 2px;
}
```

### Fix 5 — WCAG 2.4.4 (serious)
**Element:** `a`  
**Issue:** 2 links share the accessible name "wai@w3.org" but go to different destinations (mailto:wai@w3.org, mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20e-mail%20list.). Screen reader users navigating by links cannot distinguish them.  
**How:** Make each "wai@w3.org" link uniquely descriptive with aria-label

**Before:**
```html
<a href="mailto:wai@w3.org">wai@w3.org</a>
```
**After:**
```html
<a href="mailto:wai@w3.org" aria-label="wai@w3.org — [specific context here]">...
```

### Fix 6 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, .page-link, a`  
**Issue:** 19 interactive element(s) have no visible focus indicator: #openmenu, .page-link, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 7 — WCAG 2.4.4 (serious)
**Element:** `a`  
**Issue:** 2 links share the accessible name "wai@w3.org" but go to different destinations (mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20e-mail%20list., mailto:wai@w3.org?subject=%5BWAI%20site%20accessibility%5D%20). Screen reader users navigating by links cannot distinguish them.  
**How:** Make each "wai@w3.org" link uniquely descriptive with aria-label

**Before:**
```html
<a href="mailto:wai@w3.org?subject=%5BWAI%20site%20accessibility%5D%20">wai@w3.org</a>
```
**After:**
```html
<a href="mailto:wai@w3.org?subject=%5BWAI%20site%20accessibility%5D%20" aria-label="wai@w3.org — [specific context here]">...
```

### Fix 8 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, a`  
**Issue:** 19 interactive element(s) have no visible focus indicator: #openmenu, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 9 — WCAG 2.4.7 (serious)
**Element:** `a`  
**Issue:** 18 interactive element(s) have no visible focus indicator when reached via keyboard Tab: a  
**How:** Add visible focus ring with CSS :focus-visible

**Before:**
```html
:focus { outline: none; }  /* removes focus ring */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
  border-radius: 2px;
}
```

### Fix 10 — WCAG 2.4.4 (serious)
**Element:** `a`  
**Issue:** 3 links share the accessible name "wai@w3.org" but go to different destinations (mailto:wai@w3.org, mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20e-mail%20list., mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20email%20list.). Screen reader users navigating by links cannot distinguish them.  
**How:** Make each "wai@w3.org" link uniquely descriptive with aria-label

**Before:**
```html
<a href="mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20email%20
```
**After:**
```html
<a href="mailto:wai@w3.org?body=%5Binclude%20a%20relevant%20email%20Subject%5D%0A%0A%5Bput%20comment%20here...%5D%0A%0AI%20give%20permission%20to%20share%20this%20to%20a%20publicly-archived%20email%20list." aria-label="wai@w3.org — [specific context here]">...
```

### Fix 11 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, a`  
**Issue:** 19 interactive element(s) have no visible focus indicator: #openmenu, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 12 — WCAG 2.4.7 (serious)
**Element:** `a`  
**Issue:** 13 interactive element(s) have no visible focus indicator when reached via keyboard Tab: a  
**How:** Add visible focus ring with CSS :focus-visible

**Before:**
```html
:focus { outline: none; }  /* removes focus ring */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
  border-radius: 2px;
}
```

### Fix 13 — WCAG 2.4.4 (serious)
**Element:** `a.page-link`  
**Issue:** 2 links share the accessible name "aria" but go to different destinations (/wai-website/about/groups/ariawg/, /WAI/ARIA/). Screen reader users navigating by links cannot distinguish them.  
**How:** Make each "aria" link uniquely descriptive with aria-label

**Before:**
```html
<a lang="en" href="/wai-website/about/groups/ariawg/" class="page-link"><span>ARIA</span></a>
```
**After:**
```html
<a href="/wai-website/about/groups/ariawg/" aria-label="aria — [specific context here]">...
```

### Fix 14 — WCAG 2.4.4 (serious)
**Element:** `#markdown-toc-support-wai-financially`  
**Issue:** 2 links share the accessible name "support wai financially" but go to different destinations (/wai-website/about/support/, #support-wai-financially). Screen reader users navigating by links cannot distinguish them.  
**How:** Make each "support wai financially" link uniquely descriptive with aria-label

**Before:**
```html
<a href="#support-wai-financially" id="markdown-toc-support-wai-financially">Support WAI Financially</a>
```
**After:**
```html
<a href="#support-wai-financially" aria-label="support wai financially — [specific context here]">...
```

### Fix 15 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, a`  
**Issue:** 19 interactive element(s) have no visible focus indicator: #openmenu, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 16 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, a`  
**Issue:** 19 interactive element(s) have no visible focus indicator: #openmenu, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 17 — WCAG 2.4.7 (serious)
**Element:** `a`  
**Issue:** 18 interactive element(s) have no visible focus indicator when reached via keyboard Tab: a  
**How:** Add visible focus ring with CSS :focus-visible

**Before:**
```html
:focus { outline: none; }  /* removes focus ring */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
  border-radius: 2px;
}
```

### Fix 18 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, a`  
**Issue:** 19 interactive element(s) have no visible focus indicator: #openmenu, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 19 — WCAG 2.4.4 (serious)
**Element:** `a`  
**Issue:** 2 links share the accessible name "liability" but go to different destinations (https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer, https://www.w3.org/policies/#disclaimers). Screen reader users navigating by links cannot distinguish them.  
**How:** Make each "liability" link uniquely descriptive with aria-label

**Before:**
```html
<a href="https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer">liability</a>
```
**After:**
```html
<a href="https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer" aria-label="liability — [specific context here]">...
```

### Fix 20 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, a`  
**Issue:** 19 interactive element(s) have no visible focus indicator: #openmenu, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 21 — WCAG 2.4.4 (serious)
**Element:** `a.page-link`  
**Issue:** 2 links share the accessible name "structure" but go to different destinations (/wai-website/tutorials/carousels/structure/, /wai-website/tutorials/menus/structure/). Screen reader users navigating by links cannot distinguish them.  
**How:** Make each "structure" link uniquely descriptive with aria-label

**Before:**
```html
<a lang="en" href="/wai-website/tutorials/menus/structure/" class="page-link"><span>Structure</span></a>
```
**After:**
```html
<a href="/wai-website/tutorials/menus/structure/" aria-label="structure — [specific context here]">...
```

### Fix 22 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, .page-link, a`  
**Issue:** 14 interactive element(s) have no visible focus indicator: #openmenu, .page-link, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 23 — WCAG 2.4.7 (serious)
**Element:** `a`  
**Issue:** 13 interactive element(s) have no visible focus indicator when reached via keyboard Tab: a  
**How:** Add visible focus ring with CSS :focus-visible

**Before:**
```html
:focus { outline: none; }  /* removes focus ring */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
  border-radius: 2px;
}
```

### Fix 24 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(2) > a[href="/wai-website/design-develop/es"][lang="es"][dir="auto"]`  
**Issue:** Target has insufficient size (48px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/design-develop/es" dir="auto" translate="no" lang="es">español</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 25 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(3) > a[href="/wai-website/design-develop/fr"][lang="fr"][dir="auto"]`  
**Issue:** Target has insufficient size (50.3px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/design-develop/fr" dir="auto" translate="no" lang="fr">français</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 26 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, .page-link, a`  
**Issue:** 15 interactive element(s) have no visible focus indicator: #openmenu, .page-link, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 27 — WCAG 2.4.7 (serious)
**Element:** `a`  
**Issue:** 18 interactive element(s) have no visible focus indicator when reached via keyboard Tab: a  
**How:** Add visible focus ring with CSS :focus-visible

**Before:**
```html
:focus { outline: none; }  /* removes focus ring */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
  border-radius: 2px;
}
```

### Fix 28 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(2) > a[href="/wai-website/fundamentals/es"][lang="es"][dir="auto"]`  
**Issue:** Target has insufficient size (48px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/es" dir="auto" translate="no" lang="es">español</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 29 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(3) > a[href="/wai-website/fundamentals/fr"][lang="fr"][dir="auto"]`  
**Issue:** Target has insufficient size (50.3px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/fr" dir="auto" translate="no" lang="fr">français</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 30 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(4) > a[href="/wai-website/fundamentals/pl"][lang="pl"][dir="auto"]`  
**Issue:** Target has insufficient size (35.6px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/pl" dir="auto" translate="no" lang="pl">polski</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 31 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, a`  
**Issue:** 6 interactive element(s) have no visible focus indicator: #openmenu, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 32 — WCAG 2.5.8 (serious)
**Element:** `.languagelistul > li:nth-child(10) > a[lang="pl"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size because it is partially obscured (smallest space is 35.6px by 22.5px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/pl" lang="pl" dir="auto" translate="no">polski</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 33 — WCAG 2.5.8 (serious)
**Element:** `.languagelistul > li:nth-child(11) > a[lang="pt-BR"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size because it is partially obscured (smallest space is 120.3px by 22.5px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/pt-BR" lang="pt-BR" dir="auto" translate="no">Português do Brasil</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 34 — WCAG 2.5.8 (serious)
**Element:** `.languagelistul > li:nth-child(12) > a[lang="ru"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size because it is partially obscured (smallest space is 80.4px by 23.6px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/ru" lang="ru" dir="auto" translate="no">русский язык</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 35 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(3) > a[lang="cs"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (43.7px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/cs" dir="auto" translate="no" lang="cs">čeština</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 36 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(4) > a[lang="de"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (50px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/de" dir="auto" translate="no" lang="de">Deutsch</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 37 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(5) > a[lang="el"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (52.6px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/el" dir="auto" translate="no" lang="el">Ελληνικά</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 38 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(6) > a[lang="es"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (48px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/es" dir="auto" translate="no" lang="es">español</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 39 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(7) > a[lang="fr"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (50.3px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/fr" dir="auto" translate="no" lang="fr">français</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 40 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(8) > a[lang="id"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (108px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/id" dir="auto" translate="no" lang="id">Bahasa Indonesia</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 41 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(9) > a[lang="ko"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (33.8px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/ko" dir="auto" translate="no" lang="ko">한국어</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 42 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(10) > a[lang="pl"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (35.6px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/pl" dir="auto" translate="no" lang="pl">polski</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 43 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(11) > a[lang="pt-BR"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (120.3px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/pt-BR" dir="auto" translate="no" lang="pt-BR">Português do Brasil</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 44 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(12) > a[lang="ru"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (80.4px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/ru" dir="auto" translate="no" lang="ru">русский язык</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 45 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(13) > a[lang="zh-hans"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (53px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/zh-hans" dir="auto" translate="no" lang="zh-hans">简体中文</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 46 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, a`  
**Issue:** 6 interactive element(s) have no visible focus indicator: #openmenu, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 47 — WCAG 2.5.8 (serious)
**Element:** `.languagelistul > li:nth-child(2) > a[lang="ar"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size because it is partially obscured (smallest space is 30.6px by 20.4px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/ar" lang="ar" dir="auto" translate="no">العربية</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 48 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(4) > a[lang="de"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (50px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/de" dir="auto" translate="no" lang="de">Deutsch</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 49 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(5) > a[lang="el"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (52.6px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/el" dir="auto" translate="no" lang="el">Ελληνικά</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 50 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(6) > a[lang="es"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (48px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/es" dir="auto" translate="no" lang="es">español</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 51 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(7) > a[lang="fr"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (50.3px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/fr" dir="auto" translate="no" lang="fr">français</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 52 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(9) > a[lang="ko"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (33.8px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/ko" dir="auto" translate="no" lang="ko">한국어</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 53 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(10) > a[lang="pl"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (35.6px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/pl" dir="auto" translate="no" lang="pl">polski</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 54 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(11) > a[lang="pt-BR"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (121.3px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/pt-BR" dir="auto" translate="no" lang="pt-BR">Português do Brasil</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 55 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(12) > a[lang="ru"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (80.9px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/ru" dir="auto" translate="no" lang="ru">русский язык</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 56 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(13) > a[lang="zh-hans"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (53px by 23px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-intro/zh-hans" dir="auto" translate="no" lang="zh-hans">简体中文</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 57 — WCAG 2.4.7 (serious)
**Element:** `#openmenu, a`  
**Issue:** 10 interactive element(s) have no visible focus indicator: #openmenu, a  
**How:** Add visible focus indicator via CSS

**Before:**
```html
:focus { outline: none; }  /* or no focus style at all */
```
**After:**
```html
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

### Fix 58 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(3) > a[lang="cs"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (43.7px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-principles/cs" dir="auto" translate="no" lang="cs">čeština</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 59 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(4) > a[lang="es"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (48px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-principles/es" dir="auto" translate="no" lang="es">español</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

### Fix 60 — WCAG 2.5.8 (serious)
**Element:** `.langlist > li:nth-child(5) > a[lang="fr"][dir="auto"][translate="no"]`  
**Issue:** Target has insufficient size (50.3px by 22px, should be at least 24px by 24px)  
**How:** Increase touch/click target to minimum 24×24px

**Before:**
```html
<a style="text-transform: capitalize;" href="/wai-website/fundamentals/accessibility-principles/fr" dir="auto" translate="no" lang="fr">français</a>
```
**After:**
```html
min-width: 24px;
min-height: 24px;
padding: 8px;  /* increases hit area without changing visual size */
```

## 📋 Manual fix checklist

These violations require human judgment (alt text meaning, link purpose, reading order, etc.)

- [ ] **WCAG 2.1.2** (critical): `iframe` — Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element
  - *Fix:* Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next ele
- [ ] **WCAG 2.1.2** (critical): `#IFRAME` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `iframe` — Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next element
  - *Fix:* Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'iframe' — Tab key not moving to next ele
- [ ] **WCAG 2.1.2** (critical): `#IFRAME` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `.page-link` — Possible keyboard trap: focus stuck on 'Components of Web Accessibility' — Tab key not moving to nex
  - *Fix:* Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'Components of Web Accessibility' — Tab k
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#SUMMARY` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `.page-link` — Possible keyboard trap: focus stuck on 'Perspectives Videos' — Tab key not moving to next element
  - *Fix:* Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on 'Perspectives Videos' — Tab key not movin
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Fix WCAG 2.1.2: Shift+Tab did not move focus away from element — possible keyboard trap
- [ ] **WCAG 2.1.2** (critical): `#ableMediaId_0_youtube` — Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not moving to next element
  - *Fix:* Fix WCAG 2.1.2: Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not mo
- [ ] **WCAG 2.1.2** (critical): `.page-link` — Possible keyboard trap: focus stuck on 'Designers' — Tab key not moving to next element
  - *Fix:* Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `.page-link` — Possible keyboard trap: focus stuck on 'Designers' — Tab key not moving to next element
  - *Fix:* Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `.page-link` — Possible keyboard trap: focus stuck on 'Authoring Tools – ATAG' — Tab key not moving to next element
  - *Fix:* Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `.page-link` — Possible keyboard trap: focus stuck on 'Authoring Tools – ATAG' — Tab key not moving to next element
  - *Fix:* Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#ableMediaId_0_youtube` — Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not moving to next element
  - *Fix:* Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical): `summary` — Possible keyboard trap: focus stuck on 'कोंकणी (Konkani)' — Tab key not moving to next element
  - *Fix:* Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical): `#SUMMARY` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `summary` — Possible keyboard trap: focus stuck on 'कोंकणी (Konkani)' — Tab key not moving to next element
  - *Fix:* Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical): `#SUMMARY` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#A` — Shift+Tab did not move focus away from element — possible keyboard trap
  - *Fix:* Ensure Shift+Tab navigates backwards through all interactive elements
- [ ] **WCAG 2.1.2** (critical): `#ableMediaId_0_youtube` — Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not moving to next element
  - *Fix:* Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 2.1.2** (critical): `#ableMediaId_0_youtube` — Possible keyboard trap: focus stuck on '#ableMediaId_0_youtube' — Tab key not moving to next element
  - *Fix:* Remove keyboard trap — Tab must always be able to move away
- [ ] **WCAG 1.4.1** (serious): `a` — Link 'Skip to Content' is distinguished from surrounding text by color alone — no underline, no font
  - *Fix:* Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-decoration: underline; }
- [ ] **WCAG 1.4.1** (serious): `a` — Link 'Skip to Content' is distinguished from surrounding text by color alone — no underline, no font
  - *Fix:* Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-decoration: underline; }
- [ ] **WCAG 1.4.1** (serious): `a` — Link 'Skip to Content' is distinguished from surrounding text by color alone — no underline, no font
  - *Fix:* Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-decoration: underline; }
- [ ] **WCAG 1.4.1** (serious): `a.page-link` — Link 'What We're Working On' is distinguished from surrounding text by color alone — no underline, n
  - *Fix:* Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-decoration: underline; }
- [ ] **WCAG 1.4.1** (serious): `a` — Link 'Skip to Content' is distinguished from surrounding text by color alone — no underline, no font
  - *Fix:* Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-decoration: underline; }
- [ ] **WCAG 1.4.1** (serious): `a.page-link` — Link 'What We're Working On' is distinguished from surrounding text by color alone — no underline, n
  - *Fix:* Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-decoration: underline; }
- [ ] **WCAG 1.4.1** (serious): `a` — Link 'Skip to Content' is distinguished from surrounding text by color alone — no underline, no font
  - *Fix:* Add a non-color visual cue: underline is the standard. At minimum add a bottom border on :hover/:focus. CSS: a { text-decoration: underline; }

*Generated by APEX Accessibility Platform — scan `cde5d83f`*