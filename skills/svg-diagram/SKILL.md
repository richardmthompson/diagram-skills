---
name: svg-diagram
description: |
  Generate clean, hand-positioned SVG diagrams with editable text and CSS light/dark
  theming (Diagram Schema D) in the user's brand colours (asked for once, from their
  branding collateral, then reused), Lucide line icons, and a graph grammar for agent flows,
  pipelines and business loops. USE WHEN 'svg diagram', 'clean diagram', 'vector diagram',
  'draw an architecture diagram', 'loop diagram', 'flow diagram', 'schema d diagram',
  'agent graph diagram', 'pipeline diagram'.
---

# SVG Diagram Generator

Generate self-contained SVG diagrams with editable `<text>` elements, precise manual
positioning, and embedded CSS for light/dark mode. One file, no build step, no render pipeline.

**Style reference:** the diagrams in OpenAI's engineering post "Delivering Low-Latency Voice AI at Scale": monochrome structure, one accent colour, generous whitespace.

## Step 0: Brand (every run)

Diagrams are always drawn in the user's brand colours. Before anything else, follow `references/brand-setup.md`:

- **Brand file found** (`.claude/diagram-brand.md` in the project, else `~/.claude/diagram-brand.md`): read it and use its `svg-diagram` tokens in place of every default colour below.
- **No brand file:** stop and ask the user for a sample of their branding collateral with their brand colours on it (style guide, logo, website screenshot or address). Extract the colours, confirm them, write the brand file, then draw.

Never draw in the default palette without a brand file.

---

## When to Use This vs the C4 Skill

| Situation | Use |
|---|---|
| Formal software architecture at a C4 zoom level (context, container, component) | `c4-diagram` |
| A flow, loop, pipeline or agent graph | **`svg-diagram`** (this) |
| A business process or operating loop | **`svg-diagram`**, Schema D.2 |
| A diagram for a blog post, proposal or slide | **`svg-diagram`** |

**This skill is for:** diagrams where you need precise control over positioning without
Mermaid's automatic layout.

---

## Visual Grammar (Schema D)

Full specification: `references/schema-d.md`
Working template: `references/template.svg`
Icon sprite and catalog: `references/icons.svg`
Graph example (Schema D.2): `references/example-icon-graph.svg`

**Sets (Schema D.1):** when producing more than one diagram displayed together, apply the set conventions in `references/schema-d.md`: a normalized 1100-unit viewBox width, a split title (24px heavy mono heading + 11px tracked-out uppercase subheading) and faint role tints (green = person, purple = external system; your own systems stay unfilled).

### Quick Reference

**Palette roles.** The values below are the defaults, shown only to explain each role. Every diagram takes its actual colours from the brand file (Step 0).

| Element | Light | Dark |
|---|---|---|
| Stroke/text | Ink `#2c1810` | Foreground `#E7DFD4` |
| Node fill | None (transparent) | None (transparent) |
| Connection accent | Orchid `#b088c0` | Orchid `#b088c0` |
| Background | Transparent | Transparent |

**Nodes:** Rounded rectangles (`rx="3"`), 1px stroke, no fill. Icon left, ALL-CAPS label right. Graph diagrams add stacked, circle, diamond and bare-icon nodes (Schema D.2).

**Icons:** Lucide outline icons from `references/icons.svg`, placed with `<use>`; 1.5px visible stroke.

**Connections:** Accent-coloured arrows. Solid = primary relationship. Dashed = secondary/async.

**Legend:** Top-left, below title. Explains connection types.

**Brand mark (optional):** your own monochrome logo in the top-right corner, in `var(--stroke)`, anchored to the canvas edge. See `references/schema-d.md` §3.

**Typography:** `font-family: 'JetBrains Mono', monospace` throughout. Title is heavy and tightly tracked; subtitle is tracked-out uppercase in dimmed ink; node labels are ALL-CAPS mono.

---

## Workflow

### 1. Parse the Request

Identify from the user's description:
- **Nodes**: What entities appear (name, type/icon hint)
- **Connections**: What connects to what (relationship type, label)
- **Layout direction**: LR (horizontal flow), TB (vertical flow) or a loop
- **Connection types**: How many distinct relationship types (max 3)

### 2. Plan the Layout

Sketch positions on a grid. Node dimensions:
- Standard node: 120w x 40h
- Wide node: 160w x 40h
- Spacing between nodes: 60-80px horizontal, 50-60px vertical
- Arrow gap from node edge: 10px

Canvas sizing: Calculate from node count and spacing. Add 40px padding on all sides.
Add 60px at top for title + legend area.

### 3. Generate the SVG

Read `references/template.svg` for the structural pattern. Then generate the SVG with:

1. **`<style>` block** with CSS custom properties set from the brand file, and a `prefers-color-scheme` media query for its dark values
2. **`<defs>`** for arrow markers (solid and dashed variants)
3. **Title text** (top-left, descriptive sentence)
4. **Brand mark** (optional, top-right, canvas-anchored)
5. **Legend** (below title, showing connection type key)
6. **Nodes** as `<g>` groups containing `<rect>` + icon + `<text>`
7. **Connections** as `<path>` or `<line>` elements with marker-end

### 4. Icons

Icons come from the sprite at `references/icons.svg`: 87 outline icons stored as `<symbol id="i-NAME">`. Open it in a browser to see the catalog. Pick icons by concept with the map in `references/schema-d.md` § Icon Library. Copy only the symbols the diagram uses into its `<defs>`, together with the one-line licence comment, then place each with `<use href="#i-NAME" ... class="icon icon-NN"/>`. The size class (`icon-20` to `icon-32`) holds the visible stroke at 1.5px whatever the icon's size. Never hand-draw an icon that the sprite already has.

### 4a. Graph diagrams (Schema D.2)

For agent graphs, pipelines, business loops and any flow with branches, joins or loops, use the D.2 grammar in `references/schema-d.md`, with `references/example-icon-graph.svg` as the worked example. Node shape carries role: stacked rect for work, circle for a transform or check, diamond for a decision, bare icon for an endpoint. Fan-out and fan-in use rounded elbows, a choice gets a router junction dot, and edges out of a decision carry labels. A concept strip across the foot holds shared state that no arrow carries.

### 5. Output

Write the SVG to a working folder first (for example `~/Downloads/[descriptive-name].svg`), never straight into a project's published assets.

Tell the user:
- Where the file was saved
- How to preview (open in a browser, or Preview.app on a Mac)
- How to embed it (`<img src="name.svg">`, or inline the SVG to keep the text selectable)

### 6. Validate

Open the SVG in a browser and take a screenshot (Playwright, Claude in Chrome, or by hand). Check it in light mode and dark mode.

Check: colours match the brand file, nodes readable, arrows connecting correctly, spacing balanced, light/dark both work, the title clears the brand mark.

---

## Rules

1. **All text as `<text>` elements**, never as `<path>`. Text must remain editable and searchable.
2. **One accent color for connections:** the brand accent from the brand file. No rainbow.
3. **Monochrome structure.** Nodes, labels, title in ink/foreground. Color only on connections.
4. **No fills on nodes.** Bordered rectangles, no background color. The emptiness is the aesthetic. (Exception: Schema D.1 role tints — see `references/schema-d.md`.)
5. **ALL CAPS for node labels.** Mixed case for title and legend text.
6. **Generous whitespace.** When in doubt, add more space between elements.
7. **Maximum 3 connection types.** If you need more, the diagram is too complex. Split it.
8. **Every connection gets a legend entry.** No unexplained arrow styles.
9. **viewBox, not fixed width/height.** SVGs must scale responsively.
10. **Single file, no external dependencies.** No linked fonts, no external CSS, no images. Icon symbols are copied into the diagram's own `<defs>`; never reference `icons.svg` from a diagram.

## DO NOT

- Use Mermaid or any auto-layout engine. Hand-position everything.
- Use AI image generation. This produces deterministic vector output.
- Add gradients, shadows, rounded corners > 3px, or decorative elements.
- Copy any logo or branding from the style reference.
- Output directly into a project's published assets. Draft in a working folder first.
