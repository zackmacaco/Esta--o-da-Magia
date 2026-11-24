# Web Accessibility Audit

An audit of web content, run on 2026-11-24. Read the executive summary for the verdict, the priorities section for what to do first, and the findings tables for detail.

## Metadata

What was audited, with what, and under which settings.

| Field | Value |
|---|---|
| Date | 2026-11-24 |
| Scope | 4 items |
| Skills run | static-html-checks |
| Tooling | node v26.13.1, a11y-mcp-server 7.1.0 |
| Scan configuration | defaults, no config file found |
| Checks counted | 10 |

Audited:

- `Clientes/Estação da Magia/assets/og-image.svg`
- `Clientes/Estação da Magia/favicon.svg`
- `Clientes/Estação da Magia/index.html`
- `Local PNG and ICO assets`

## Executive summary

Pass. No critical or serious findings.

The headline numbers for this run.

| Measure | Value |
|---|---|
| Score | 100 out of 100 |
| Grade | A |
| Findings | 0 |
| Blocking (critical plus serious) | 0 |
| Verdict | Pass |

## Severity breakdown

Counts by severity, highest impact first.

| Severity | Count | What it means |
|---|---:|---|
| critical | 0 | Blocks a person from completing the task |
| serious | 0 | Major barrier with a difficult workaround |
| moderate | 0 | Real friction, workaround exists |
| minor | 0 | Noticeable but rarely blocking |

## Findings

No findings. Every check listed under "What passed" ran and came back clean.

## Remediation priorities

Nothing to remediate.

## What passed

8 checks ran and found nothing.

- All images have alt attributes and explicit intrinsic dimensions.
- Contrast checks passed for primary and secondary text, CTA states, the blue section, dark contact/footer surfaces, and navy text on yellow.
- HTML parsing confirmed one H1, ordered headings, unique IDs, valid fragment targets, and local paths for images and links.
- Heading-structure checker found no skipped levels or multiple H1s.
- JSON-LD and manifest parsed; local icon and SVG files exist and have expected formats and dimensions.
- Link-text checker found no empty or ambiguous links.
- Skip link and section targets accept programmatic focus; keyboard-focus styles are present; reduced motion is included.
- WhatsApp, phone, Maps, and Instagram destinations match the supplied briefing; no unconfirmed prices, schedule, or testimonials appear.

## Needs a human

Items a skill could not decide, or could not check automatically.

- **static-html-checks**: No local server or browser was started as requested. Rendered viewport, visual reflow, browser console, live link activation, keyboard-only runtime, and screen-reader behavior were not tested.
- **static-html-checks**: This is a static source review, not a full WCAG conformance audit; manual assistive-technology testing remains necessary before publication.

## Next steps

1. Keep the current checks in continuous integration so this does not regress.
2. Re-audit when the interface changes materially, or quarterly.
3. Confirm the automated result with a manual screen reader and keyboard pass.

Automated checks find a minority of accessibility barriers. A passing score is a floor, not a guarantee.

## Findings data

The merged findings, embedded so the next run can compute a delta without parsing this document.

```json a11y-findings
{
  "skills": [
    "static-html-checks"
  ],
  "scope": [
    "Clientes/Estação da Magia/assets/og-image.svg",
    "Clientes/Estação da Magia/favicon.svg",
    "Clientes/Estação da Magia/index.html",
    "Local PNG and ICO assets"
  ],
  "findings": [],
  "passed": [
    "All images have alt attributes and explicit intrinsic dimensions.",
    "Contrast checks passed for primary and secondary text, CTA states, the blue section, dark contact/footer surfaces, and navy text on yellow.",
    "HTML parsing confirmed one H1, ordered headings, unique IDs, valid fragment targets, and local paths for images and links.",
    "Heading-structure checker found no skipped levels or multiple H1s.",
    "JSON-LD and manifest parsed; local icon and SVG files exist and have expected formats and dimensions.",
    "Link-text checker found no empty or ambiguous links.",
    "Skip link and section targets accept programmatic focus; keyboard-focus styles are present; reduced motion is included.",
    "WhatsApp, phone, Maps, and Instagram destinations match the supplied briefing; no unconfirmed prices, schedule, or testimonials appear."
  ],
  "notes": [
    {
      "skill": "static-html-checks",
      "note": "No local server or browser was started as requested. Rendered viewport, visual reflow, browser console, live link activation, keyboard-only runtime, and screen-reader behavior were not tested."
    },
    {
      "skill": "static-html-checks",
      "note": "This is a static source review, not a full WCAG conformance audit; manual assistive-technology testing remains necessary before publication."
    }
  ],
  "counts": {
    "critical": 0,
    "serious": 0,
    "moderate": 0,
    "minor": 0
  },
  "components": [],
  "score": 100,
  "grade": "A",
  "penalty": 0,
  "checks": 10,
  "generated": "2026-11-24",
  "template": "web"
}
```
