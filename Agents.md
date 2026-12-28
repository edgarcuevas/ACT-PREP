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
