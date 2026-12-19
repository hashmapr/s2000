# S2000 (2003)

A single-page site for the 2003 Honda S2000, built as a frontend practice site. One self-contained `index.html` — no build step, no dependencies beyond Google Fonts.

**Live:** https://hashmapr.github.io/s2000/

## What's in it

- **Hero + instrument cluster** — a live digital tachometer: 45 segments, VTEC and fuel-cut lamps, and a big rpm readout. Hold the button (or Space / Enter) to rev it: VTEC at 6,000 rpm, limiter bounce at 9,000, settle back to idle on release. A one-time self-test sweep plays on load.
- **The engine** — F20C copy plus an SVG power and torque chart (240 hp at 8,300 rpm, 153 lb-ft at 7,500 rpm) with the VTEC switch and redline zone marked.
- **The chassis** — top-down drivetrain schematic: front-mid F20C, six-speed, driveshaft, Torsen LSD, X-bone frame.
- **By the numbers** — a red full-bleed spec sheet.
- **Paint codes** — six of the seven 2003 colours as swatches.

## Built with

- `frontend-design` (Anthropic) for direction: palette from the 2003 Honda paint sheet, Archivo variable (expanded black italic display), one memorable interactive element.
- `web-design-guidelines` (Vercel) applied as a review pass: contrast, focus-visible rings, keyboard operability, reduced-motion handling, ARIA status announcements, labelled SVG graphics, semantic headings and skip link.
- `vercel-react-best-practices` principles where they apply without React: single requestAnimationFrame loop, transform/font-variant stability, tabular numerals.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

Unofficial practice site, not affiliated with Honda. Figures are Honda's US-market 2003 ratings and period road-test results.
