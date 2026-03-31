# slidev-theme-glow-triangle

A dark Slidev theme built around the guisso.dev visual identity. The theme features animated wireframe triangles, a monospace-heavy typographic system, and a set of components designed for technical security talks.

## How it was built

The theme is a standard Slidev theme package. The visual direction follows the guisso.dev style guide: dark background near black (`#020204`), a single green accent (`#00ff7f`), two typefaces (Didact Gothic for display and JetBrains Mono for code), and triangles as the primary decorative motif.

### Wireframe triangles

Triangles are rendered as SVG polygons in `global-bottom.vue`, which Slidev mounts behind every slide. Each triangle has a fixed position and size, but its rotation is driven by a seeded pseudo-random number generator (a `mulberry32` function seeded by a hash of the current slide index). On each slide change the rotation values update and a CSS `transition: transform 0.9s` animates them smoothly into their new positions. This gives every slide a unique but stable triangle arrangement without continuous animation.

### Layouts

| Layout | Purpose |
|--------|---------|
| `cover` | Title slide with Oferta do Dia display font, avatar badge, and full-screen triangles |
| `default` | Content slides with a footer bar (logo, triangle separator, talk title, page count) |
| `section` | Centered section divider with eyebrow text support via `h4` |
| `center` | Utility layout for centered content such as diagrams |
| `two-cols` | Two-column layout for side-by-side comparisons |

### Components

| Component | Description |
|-----------|-------------|
| `LogoWordmark` | Inline SVG wordmark matching the guisso.dev site |
| `TalkAvatarBadge` | Two overlapping circle images (cartoon avatar foreground, photo background) |
| `OWASPChip` | Three-part split badge: OWASP icon, vulnerability code (A01:2021), and name. Color-coded by severity |
| `Breakdown` | Visual breakdown of a concept into labeled segments with per-segment color, label, and sub-text |
| `FeatureCardProject` | Project card with name, tagline, description, tags, status badge, and optional link |
| `TextSample` | Framed content block with an optional label, used to highlight quotes or styled text samples |
| `Callout` | Inline callout box with a type (info, warning, danger) |
| `Chip` | Small inline label chip |
| `GlowBox` | Box with a colored glow border effect |

### Styles

All global tokens live in `styles/index.css`. The file sets CSS custom properties for colors, fonts, and spacing, imports Google Fonts (Didact Gothic, JetBrains Mono), and provides base typography resets. Shiki code block overrides and component base classes (`owasp-code-chip`, etc.) are also defined here.

## Development

```bash
npm install
npm run dev
```

This opens `slides.md` in the Slidev dev server with hot reload. The `slides.md` file doubles as a live demo of every layout and component.

## Requirements

- Node 18+
- Slidev >= 51.0.0
