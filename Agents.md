# Agent Guidelines — ACT Prep Repository

## Documentation & UI Color Palette

All documentation, HTML study guides, reports, and visual artifacts created in this repository **must** use the following official color palette:

```html
<!-- Coolors Palette Widget -->
      <script src="https://coolors.co/palette-widget/widget.js"></script>
      <script data-id="04836239895210589">new CoolorsPaletteWidget("04836239895210589", ["273c2c","626868","939196","d3c1d2","ffe2fe"]); </script>
```

### Palette Tokens

| Role | Hex | Name | Usage |
| :--- | :--- | :--- | :--- |
| **Primary Dark** | `#273c2c` | Dark Muted Seafoam | Primary text on light surfaces, headings, hero/header backgrounds, table headers, primary badges |
| **Secondary Dark** | `#626868` | Dark Gray | Secondary body text, subtitles, supporting UI elements, medium-priority badges |
| **Neutral Border** | `#939196` | Gray | Subtle borders, dividers, muted icons, metadata |
| **Accent Surface** | `#d3c1d2` | Light Muted Mauve | Callout backgrounds, subtle badges, table alternating/highlight accents |
| **Light Canvas** | `#ffe2fe` | Very Light Muted Mauve | Page canvas tint, highlight surfaces, light text on `#273c2c` dark surfaces |

### CSS Custom Properties

Use these variables in any HTML/CSS documentation:

```css
:root {
  --color-primary: #273c2c;
  --color-secondary: #626868;
  --color-muted: #939196;
  --color-accent: #d3c1d2;
  --color-canvas: #ffe2fe;
  --color-surface: #ffffff;
}
```

### Accessibility & Contrast Rules

- **On `#ffffff` or `#ffe2fe`:** Use `#273c2c` for primary text and `#626868` for secondary text (all pairs pass WCAG AA 4.5:1+).
- **On `#d3c1d2`:** Use `#273c2c` for text (6.97:1). Do not use white text on `#d3c1d2`.
- **On `#273c2c`:** Use `#ffffff` or `#ffe2fe` for text (9.93:1+).
- **On `#626868`:** Use `#ffffff` for text (5.68:1).
- **Borders & Dividers:** Use `#939196` on `#ffffff` (3.12:1 UI contrast).

---

## Repository Folder Structure (4-Week Study Plan)

Weekly study materials are organized into labeled subfolders:

- `week-1-foundation-essential-skills-modeling/` — Integrating Essential Skills + Modeling (Days 1–5)
- `week-2-core-mechanics-algebra-stats/` — Algebra + Statistics & Probability (Days 1–5)
- `week-3-higher-math-functions-number-quantity/` — Functions + Number & Quantity + Geometry Maintenance (Days 1–5)
- `week-4-full-timed-integration/` — Full Timed Practice Tests & Error Log Review

Each week folder should contain:
- `week-<n>-practice-packet.html` & `week-<n>-practice-packet.pdf`
- `week-<n>-answer-key.html` & `week-<n>-answer-key.pdf`

---

## PDF Generation Guidelines

HTML files are the source of truth and are rendered to PDF using headless **Google Chrome** so CSS custom properties, Flexbox/Grid, math fractions, and the official Coolors palette render with exact fidelity:

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$CHROME" --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="/absolute/path/output.pdf" \
  "file:///absolute/path/input.html"
```

### Required Print CSS Rules

- **Preserve background colors:** Always set `-webkit-print-color-adjust: exact; print-color-adjust: exact;` on `body`; otherwise Chrome strips `#273c2c`, `#d3c1d2`, and `#ffe2fe` fills when exporting to PDF.
- **Page setup:** Use `@page { size: letter; margin: 0.55in 0.6in 0.6in; }` and pass `--no-pdf-header-footer` to suppress browser URL/timestamp margins.
- **Clean page breaks:** Apply `break-inside: avoid;` to `.question-card`, `.solution-card`, `.ref-box`, and `.quick-grid`, and `break-after: avoid;` to section headers.
- **Print-friendly canvas:** Keep `body` background `#ffffff` in PDFs and use `#ffe2fe` for formula boxes, trap callouts, and subtle choice/grid tints.

