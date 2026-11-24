# Web Accessibility Audit

An audit of web content, run on 2026-11-24. Read the executive summary for the verdict, the priorities section for what to do first, and the findings tables for detail.

## Metadata

What was audited, with what, and under which settings.

| Field | Value |
|---|---|
| Date | 2026-11-24 |
| Scope | 8 items |
| Skills run | alt-text-headings, aria-specialist, contrast-master, keyboard-navigator |
| Tooling | node v26.13.1, a11y-mcp-server 7.1.0 |
| Scan configuration | defaults, no config file found |
| Checks counted | 31 |

Audited:

- `Clientes/Estação da Magia/ASSETS.md`
- `Clientes/Estação da Magia/BRIEFING.md`
- `Clientes/Estação da Magia/PENDENTE.md`
- `Clientes/Estação da Magia/assets/logo-original.jpg`
- `Proposed page color palette`
- `Proposed page specification`
- `Proposed static landing page`
- `Proposed static landing page specification`

## Executive summary

Fail. Critical or serious findings must be fixed before this ships.

The headline numbers for this run.

| Measure | Value |
|---|---|
| Score | 55 out of 100 |
| Grade | F |
| Findings | 15 |
| Blocking (critical plus serious) | 13 |
| Verdict | Fail |

## Severity breakdown

Counts by severity, highest impact first.

| Severity | Count | What it means |
|---|---:|---|
| critical | 0 | Blocks a person from completing the task |
| serious | 13 | Major barrier with a difficult workaround |
| moderate | 2 | Real friction, workaround exists |
| minor | 0 | Noticeable but rarely blocking |

## Findings

15 findings, ordered by severity then by rule.

### Serious (13)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `A11Y-HDG-001` | 1.3.1 A | index.html main heading outline | A single page-specific H1 and non-skipping heading structure are required. | Use one h1 for the buffet and Sorocaba, followed by h2 section headings and h3 only for nested subsections. |
| `A11Y-IMG-001` | 1.1.1 A | index.html header logo | The meaningful business logo could be inaccessible or announced with an incorrect name. | Use the supplied logo with alt="Estação da Magia Buffet" and intrinsic width and height; avoid a duplicate aria-label. |
| `A11Y-LANDMARK-001` | 1.3.1 A | index.html body landmarks | Missing semantic page landmarks would reduce screen-reader navigation efficiency. | Use header, nav, main, section and footer elements with a skip link and no redundant landmark roles. |
| `A11Y-LANG-001` | 3.1.1 A | index.html html element | Without a Portuguese locale declaration, assistive technology may pronounce content incorrectly. | Set lang="pt-BR" on the html element. |
| `A11Y-SVG-001` | 1.1.1 A | index.html decorative train-track SVG | A decorative inline SVG could create unwanted screen-reader output. | Set aria-hidden="true" and focusable="false" on decorative SVG; do not assign role="img" or a title. |
| `A11Y-TITLE-001` | 2.4.2 A | index.html head | A missing or generic title would not identify the business and service. | Set a unique title such as “Estação da Magia Buffet - Festas infantis em Sorocaba”. |
| `CONTRAST-001` | 1.4.3 AA | index.html proposed yellow accents | Pale-yellow text fails contrast against white and pale-sky surfaces. | Do not use #F4C84A for text or icons on white or sky; reserve yellow for non-informative ornament or use dark navy text on a yellow surface. |
| `CONTRAST-002` | 1.4.11 AA | index.html proposed yellow graphics | Yellow boundaries or meaningful icons may disappear against light surfaces. | Do not use yellow as the sole boundary or meaningful icon on white or sky; use a contrasting blue or navy. |
| `CONTRAST-003` | 1.4.11 AA | index.html controls and focus styles | The plan does not yet specify a contrast-safe focus treatment across all surfaces. | Use a visible double-ring focus style with contrasting navy and white layers and test it on white, sky, yellow and green surfaces. |
| `FOCUS-ORDER-001` | 2.4.3 A | index.html in-page navigation targets | Fragment navigation can leave keyboard focus unclear if its section targets cannot receive focus. | Give each in-page link an existing target ID and tabindex="-1" where fragment focus is needed; do not use positive tabindex values or sticky headers. |
| `FOCUS-VISIBLE-001` | 2.4.7 AA | index.html interactive elements | Links may become indistinguishable after keyboard focus if reset styles remove the outline. | Apply a visible high-contrast :focus-visible indicator to all links and buttons; never remove outlines without a replacement. |
| `SKIP-001` | 2.4.1 A | index.html skip link and main | The planned skip link may be ineffective unless the main landmark is a keyboard focus target. | Make the skip link the first focusable element, target main#main-content, set tabindex="-1", and reveal it visibly on focus. |
| `SKIP-LINK-TARGET` | 2.4.1 A | index.html#main-content | The skip link will not work reliably unless the main landmark is a valid keyboard focus target. | Link the skip link to main id="main-content" and set tabindex="-1" on that main landmark. |

### Moderate (2)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `CONTRAST-004` | 2.4.7 AA | index.html :focus-visible styles | A single focus color may not remain visible across every palette surface. | Use a double-ring focus indicator with a white halo and navy outer ring; confirm visibility on CTA and light surfaces. |
| `CONTRAST-005` | 1.4.1 A | index.html links and status | Blue may become the only way to distinguish links or states. | Underline body links and never communicate status with color alone; pair any state with text or an icon. |

## Remediation priorities

Then the 13 remaining blocking findings, in this order:

1. `A11Y-HDG-001` at index.html main heading outline. Use one h1 for the buffet and Sorocaba, followed by h2 section headings and h3 only for nested subsections.
2. `A11Y-IMG-001` at index.html header logo. Use the supplied logo with alt="Estação da Magia Buffet" and intrinsic width and height; avoid a duplicate aria-label.
3. `A11Y-LANDMARK-001` at index.html body landmarks. Use header, nav, main, section and footer elements with a skip link and no redundant landmark roles.
4. `A11Y-LANG-001` at index.html html element. Set lang="pt-BR" on the html element.
5. `A11Y-SVG-001` at index.html decorative train-track SVG. Set aria-hidden="true" and focusable="false" on decorative SVG; do not assign role="img" or a title.
6. `A11Y-TITLE-001` at index.html head. Set a unique title such as “Estação da Magia Buffet - Festas infantis em Sorocaba”.
7. `CONTRAST-001` at index.html proposed yellow accents. Do not use #F4C84A for text or icons on white or sky; reserve yellow for non-informative ornament or use dark navy text on a yellow surface.
8. `CONTRAST-002` at index.html proposed yellow graphics. Do not use yellow as the sole boundary or meaningful icon on white or sky; use a contrasting blue or navy.
9. `CONTRAST-003` at index.html controls and focus styles. Use a visible double-ring focus style with contrasting navy and white layers and test it on white, sky, yellow and green surfaces.
10. `FOCUS-ORDER-001` at index.html in-page navigation targets. Give each in-page link an existing target ID and tabindex="-1" where fragment focus is needed; do not use positive tabindex values or sticky headers.
11. `FOCUS-VISIBLE-001` at index.html interactive elements. Apply a visible high-contrast :focus-visible indicator to all links and buttons; never remove outlines without a replacement.
12. `SKIP-001` at index.html skip link and main. Make the skip link the first focusable element, target main#main-content, set tabindex="-1", and reveal it visibly on focus.
13. `SKIP-LINK-TARGET` at index.html#main-content. Link the skip link to main id="main-content" and set tabindex="-1" on that main landmark.

The remaining 2 moderate and minor findings can follow in normal work.

## What passed

16 checks ran and found nothing.

- #17395F on #F2F9FF is 11.06:1.
- #17395F on #F4C84A is 7.39:1.
- #176B4A with white text is 6.48:1.
- #1B72C9 on #FFFFFF is 4.89:1.
- #49627A on #FFFFFF is 6.34:1.
- Decorative inline SVG can be hidden from assistive technology.
- Native header, nav, main, section and footer semantics require no redundant landmark ARIA.
- Native links and buttons require no redundant role attributes.
- No confirmed photographs, complex charts or infographics require alternatives.
- No custom menu, popover, dialog, carousel, form or scripted widget is planned.
- No form fields are planned.
- No keyboard trap or custom shortcut is required.
- No menu toggle, dialog, carousel or dynamic content is planned.
- The logo can be identified with concise business-name alt text.
- The planned content supports a logical outline without artificial numbering.
- WhatsApp and Instagram can use native links.

## Needs a human

Items a skill could not decide, or could not check automatically.

- **alt-text-headings**: Screen-reader flow and final heading text require verification after implementation.
- **aria-specialist**: Use one h1, ordered h2 section headings and valid IDs for in-page links.
- **aria-specialist**: Runtime verification remains necessary after implementation.
- **contrast-master**: The contrast checks apply to proposed colors only; final rendered values and control states need verification.
- **keyboard-navigator**: After implementation, manually test Tab, Shift+Tab, Enter, the skip link, fragment navigation and focus visibility.
- **keyboard-navigator**: Keep external links in the same tab unless opening behavior is clearly identified.

## Next steps

1. Fix the 13 blocking findings above, starting with any repeated component.
2. Re-run this audit and check the delta section for regressions.
3. Wire the scan into continuous integration so the next regression is caught before review.

Automated checks find a minority of accessibility barriers. A passing score is a floor, not a guarantee.

## Findings data

The merged findings, embedded so the next run can compute a delta without parsing this document.

```json a11y-findings
{
  "skills": [
    "alt-text-headings",
    "aria-specialist",
    "contrast-master",
    "keyboard-navigator"
  ],
  "scope": [
    "Clientes/Estação da Magia/ASSETS.md",
    "Clientes/Estação da Magia/BRIEFING.md",
    "Clientes/Estação da Magia/PENDENTE.md",
    "Clientes/Estação da Magia/assets/logo-original.jpg",
    "Proposed page color palette",
    "Proposed page specification",
    "Proposed static landing page",
    "Proposed static landing page specification"
  ],
  "findings": [
    {
      "rule": "A11Y-HDG-001",
      "wcag": "1.3.1 A",
      "severity": "serious",
      "location": "index.html main heading outline",
      "summary": "A single page-specific H1 and non-skipping heading structure are required.",
      "fix": "Use one h1 for the buffet and Sorocaba, followed by h2 section headings and h3 only for nested subsections.",
      "evidence": "The page is not yet implemented.",
      "foundBy": [
        "alt-text-headings"
      ]
    },
    {
      "rule": "A11Y-IMG-001",
      "wcag": "1.1.1 A",
      "severity": "serious",
      "location": "index.html header logo",
      "summary": "The meaningful business logo could be inaccessible or announced with an incorrect name.",
      "fix": "Use the supplied logo with alt=\"Estação da Magia Buffet\" and intrinsic width and height; avoid a duplicate aria-label.",
      "evidence": "The image contains the business name and visual brand elements.",
      "foundBy": [
        "alt-text-headings",
        "aria-specialist"
      ],
      "alsoReportedAs": [
        "IMAGE-TEXT-ALTERNATIVE"
      ]
    },
    {
      "rule": "A11Y-LANDMARK-001",
      "wcag": "1.3.1 A",
      "severity": "serious",
      "location": "index.html body landmarks",
      "summary": "Missing semantic page landmarks would reduce screen-reader navigation efficiency.",
      "fix": "Use header, nav, main, section and footer elements with a skip link and no redundant landmark roles.",
      "evidence": "The target index.html does not exist yet.",
      "foundBy": [
        "alt-text-headings"
      ]
    },
    {
      "rule": "A11Y-LANG-001",
      "wcag": "3.1.1 A",
      "severity": "serious",
      "location": "index.html html element",
      "summary": "Without a Portuguese locale declaration, assistive technology may pronounce content incorrectly.",
      "fix": "Set lang=\"pt-BR\" on the html element.",
      "evidence": "The briefing specifies Brazilian Portuguese.",
      "foundBy": [
        "alt-text-headings"
      ]
    },
    {
      "rule": "A11Y-SVG-001",
      "wcag": "1.1.1 A",
      "severity": "serious",
      "location": "index.html decorative train-track SVG",
      "summary": "A decorative inline SVG could create unwanted screen-reader output.",
      "fix": "Set aria-hidden=\"true\" and focusable=\"false\" on decorative SVG; do not assign role=\"img\" or a title.",
      "evidence": "The planned train-track illustration is ornament only.",
      "foundBy": [
        "alt-text-headings"
      ]
    },
    {
      "rule": "A11Y-TITLE-001",
      "wcag": "2.4.2 A",
      "severity": "serious",
      "location": "index.html head",
      "summary": "A missing or generic title would not identify the business and service.",
      "fix": "Set a unique title such as “Estação da Magia Buffet - Festas infantis em Sorocaba”.",
      "evidence": "The target index.html does not exist yet.",
      "foundBy": [
        "alt-text-headings"
      ]
    },
    {
      "rule": "CONTRAST-001",
      "wcag": "1.4.3 AA",
      "severity": "serious",
      "location": "index.html proposed yellow accents",
      "summary": "Pale-yellow text fails contrast against white and pale-sky surfaces.",
      "fix": "Do not use #F4C84A for text or icons on white or sky; reserve yellow for non-informative ornament or use dark navy text on a yellow surface.",
      "evidence": "Ratios are 1.59:1 on white and 1.50:1 on sky.",
      "foundBy": [
        "contrast-master"
      ]
    },
    {
      "rule": "CONTRAST-002",
      "wcag": "1.4.11 AA",
      "severity": "serious",
      "location": "index.html proposed yellow graphics",
      "summary": "Yellow boundaries or meaningful icons may disappear against light surfaces.",
      "fix": "Do not use yellow as the sole boundary or meaningful icon on white or sky; use a contrasting blue or navy.",
      "evidence": "Yellow/surface ratios are below 3:1.",
      "foundBy": [
        "contrast-master"
      ]
    },
    {
      "rule": "CONTRAST-003",
      "wcag": "1.4.11 AA",
      "severity": "serious",
      "location": "index.html controls and focus styles",
      "summary": "The plan does not yet specify a contrast-safe focus treatment across all surfaces.",
      "fix": "Use a visible double-ring focus style with contrasting navy and white layers and test it on white, sky, yellow and green surfaces.",
      "evidence": "Navy/green is 1.81:1, while white/green is 6.48:1.",
      "foundBy": [
        "contrast-master"
      ]
    },
    {
      "rule": "FOCUS-ORDER-001",
      "wcag": "2.4.3 A",
      "severity": "serious",
      "location": "index.html in-page navigation targets",
      "summary": "Fragment navigation can leave keyboard focus unclear if its section targets cannot receive focus.",
      "fix": "Give each in-page link an existing target ID and tabindex=\"-1\" where fragment focus is needed; do not use positive tabindex values or sticky headers.",
      "evidence": "The proposed page uses in-page anchor navigation.",
      "foundBy": [
        "keyboard-navigator"
      ]
    },
    {
      "rule": "FOCUS-VISIBLE-001",
      "wcag": "2.4.7 AA",
      "severity": "serious",
      "location": "index.html interactive elements",
      "summary": "Links may become indistinguishable after keyboard focus if reset styles remove the outline.",
      "fix": "Apply a visible high-contrast :focus-visible indicator to all links and buttons; never remove outlines without a replacement.",
      "evidence": "The implementation is not yet present.",
      "foundBy": [
        "keyboard-navigator"
      ]
    },
    {
      "rule": "SKIP-001",
      "wcag": "2.4.1 A",
      "severity": "serious",
      "location": "index.html skip link and main",
      "summary": "The planned skip link may be ineffective unless the main landmark is a keyboard focus target.",
      "fix": "Make the skip link the first focusable element, target main#main-content, set tabindex=\"-1\", and reveal it visibly on focus.",
      "evidence": "The target markup is not yet present.",
      "foundBy": [
        "keyboard-navigator"
      ]
    },
    {
      "rule": "SKIP-LINK-TARGET",
      "wcag": "2.4.1 A",
      "severity": "serious",
      "location": "index.html#main-content",
      "summary": "The skip link will not work reliably unless the main landmark is a valid keyboard focus target.",
      "fix": "Link the skip link to main id=\"main-content\" and set tabindex=\"-1\" on that main landmark.",
      "evidence": "The skip link was proposed without a confirmed target implementation.",
      "foundBy": [
        "aria-specialist"
      ]
    },
    {
      "rule": "CONTRAST-004",
      "wcag": "2.4.7 AA",
      "severity": "moderate",
      "location": "index.html :focus-visible styles",
      "summary": "A single focus color may not remain visible across every palette surface.",
      "fix": "Use a double-ring focus indicator with a white halo and navy outer ring; confirm visibility on CTA and light surfaces.",
      "evidence": "Navy/green is 1.81:1 and white/green is 6.48:1.",
      "foundBy": [
        "contrast-master"
      ]
    },
    {
      "rule": "CONTRAST-005",
      "wcag": "1.4.1 A",
      "severity": "moderate",
      "location": "index.html links and status",
      "summary": "Blue may become the only way to distinguish links or states.",
      "fix": "Underline body links and never communicate status with color alone; pair any state with text or an icon.",
      "evidence": "No non-color state treatment was specified.",
      "foundBy": [
        "contrast-master"
      ]
    }
  ],
  "passed": [
    "#17395F on #F2F9FF is 11.06:1.",
    "#17395F on #F4C84A is 7.39:1.",
    "#176B4A with white text is 6.48:1.",
    "#1B72C9 on #FFFFFF is 4.89:1.",
    "#49627A on #FFFFFF is 6.34:1.",
    "Decorative inline SVG can be hidden from assistive technology.",
    "Native header, nav, main, section and footer semantics require no redundant landmark ARIA.",
    "Native links and buttons require no redundant role attributes.",
    "No confirmed photographs, complex charts or infographics require alternatives.",
    "No custom menu, popover, dialog, carousel, form or scripted widget is planned.",
    "No form fields are planned.",
    "No keyboard trap or custom shortcut is required.",
    "No menu toggle, dialog, carousel or dynamic content is planned.",
    "The logo can be identified with concise business-name alt text.",
    "The planned content supports a logical outline without artificial numbering.",
    "WhatsApp and Instagram can use native links."
  ],
  "notes": [
    {
      "skill": "alt-text-headings",
      "note": "Screen-reader flow and final heading text require verification after implementation."
    },
    {
      "skill": "aria-specialist",
      "note": "Use one h1, ordered h2 section headings and valid IDs for in-page links."
    },
    {
      "skill": "aria-specialist",
      "note": "Runtime verification remains necessary after implementation."
    },
    {
      "skill": "contrast-master",
      "note": "The contrast checks apply to proposed colors only; final rendered values and control states need verification."
    },
    {
      "skill": "keyboard-navigator",
      "note": "After implementation, manually test Tab, Shift+Tab, Enter, the skip link, fragment navigation and focus visibility."
    },
    {
      "skill": "keyboard-navigator",
      "note": "Keep external links in the same tab unless opening behavior is clearly identified."
    }
  ],
  "counts": {
    "critical": 0,
    "serious": 13,
    "moderate": 2,
    "minor": 0
  },
  "components": [],
  "score": 55,
  "grade": "F",
  "penalty": 69,
  "checks": 31,
  "generated": "2026-11-24",
  "template": "web"
}
```
