# Diagram Schema D: Clean Vector

Programmatic SVG with manual positioning, editable text, and CSS-based theming.
Styled after OpenAI's engineering blog diagrams: monochrome structure, one accent,
precision geometry, no decoration, deterministic output.

---

## Design Tokens

The values below are the defaults and only show each token's role. The actual values come from the user's brand file (`brand-setup.md`). Two modes via `prefers-color-scheme`.

### Light Mode

| Token | Hex | Use |
|---|---|---|
| `--stroke` | `#2c1810` | Node borders, text, icons |
| `--stroke-light` | `#564a42` | Secondary text, legend labels |
| `--accent` | `#b088c0` | Connection arrows (solid) |
| `--accent-dark` | `#8a60a8` | Connection arrows (dashed/secondary) |
| `--bg` | `transparent` | Diagram background (inherits from page) |
| `--node-fill` | `none` | Node interior (empty) |

### Dark Mode

| Token | Hex | Use |
|---|---|---|
| `--stroke` | `#E7DFD4` | Node borders, text, icons |
| `--stroke-light` | `#A39789` | Secondary text, legend labels |
| `--accent` | `#b088c0` | Connection arrows (unchanged) |
| `--accent-dark` | `#8a60a8` | Connection arrows (unchanged) |
| `--bg` | `transparent` | Diagram background |
| `--node-fill` | `none` | Node interior |

Orchid accent is perceptually stable across light and dark. No mode-specific adjustment needed.

---

## Node Anatomy

```
+---+---------------------------+
| I |  LABEL TEXT               |   40px tall, variable width
| C |                           |   rx="3" rounded corners
| O |                           |   1px stroke, no fill
| N |                           |
+---+---------------------------+
 20px        label area
```

- **Outer rect:** `rx="3"`, `stroke-width="1"`, `fill="none"`, `stroke="var(--stroke)"`
- **Icon area:** a 20×20 `<use>` of a sprite icon (`class="icon icon-20"`), positioned 10px from left edge, vertically centered — see Icon Library
- **Label:** `font-family: 'JetBrains Mono', monospace`, `text-transform: uppercase`,
  `font-size: 11px`, `letter-spacing: 0.05em`, positioned 40px from left edge, vertically centered
- **Padding:** 10px left (to icon), 10px right (from label end to rect edge)
- **Width calculation:** 40 (icon area) + text width + 20 (right padding). Minimum 90px.

### Node Sizing

| Node Type | Width | Height |
|---|---|---|
| Short label (1-4 chars) | 90px | 40px |
| Medium label (5-8 chars) | 120px | 40px |
| Long label (9-14 chars) | 160px | 40px |
| Two-line label | 160px | 50px |

---

## Connection Anatomy

### Primary Connection (Solid)

```
<─────────────────>    Bidirectional solid, orchid #b088c0
```

- `stroke: var(--accent)`
- `stroke-width: 1`
- `marker-start` and `marker-end`: arrowheads (5px)
- Used for: primary protocol, main data flow

### Secondary Connection (Dashed)

```
<· · · · · · · · ·>    Bidirectional dashed, orchid-dark #8a60a8
```

- `stroke: var(--accent-dark)`
- `stroke-width: 1`
- `stroke-dasharray: 4 3`
- `marker-start` and `marker-end`: arrowheads (5px)
- Used for: secondary protocol, async communication, inference calls

### Unidirectional Variants

Same styling but with arrow marker on one end only.

### Arrow Markers

Defined in `<defs>` as `<marker>` elements. Small chevron style (not filled triangle):

```svg
<marker id="arrow-solid" viewBox="0 0 6 6" refX="5" refY="3"
        markerWidth="6" markerHeight="6" orient="auto-start-reverse">
  <path d="M0,0 L6,3 L0,6" fill="none" stroke="var(--accent)" stroke-width="1"/>
</marker>
```

---

## Legend

Positioned top-left, below the title. Compact key for connection types.

```
<──>  Protocol Name
<··>  Protocol Name
```

- Arrow sample: 30px wide, centered vertically with label
- Label: `font-size: 12px`, `fill: var(--stroke-light)`, mixed case
- Spacing between legend entries: 20px vertical
- Total legend height: (entry count x 20px) + 10px padding

---

## Title

Top-left. Descriptive sentence stating what the diagram shows.

- `font-family: 'JetBrains Mono', 'SF Mono', monospace`
- `font-size: 18px`
- `font-weight: 700`
- `letter-spacing: -0.4px` (tight tracking)
- `fill: var(--stroke)`
- Max width: 60% of viewBox width, so the title clears a top-right brand mark if
  you use one. On a 620 canvas, stop before ~x=480. If the title is
  long, split it (main heading + subheading, Schema D.1 §2) or shrink the font.
- Multi-line: wrap at ~45 characters, `line-height: 1.4`

Heavy weight and negative tracking make the title read like a wordmark. Any
subtitle is its tracked-out uppercase complement — see Schema D.1 below.

---

## Layout Grid

### Horizontal Flow (LR)

```
[Title + Legend]

[Node A] ───> [Node B] ───> [Node C]
                              │
                              ▼
                           [Node D]
```

- Primary flow runs left-to-right
- Secondary connections run vertically
- Node spacing: 60-80px horizontal, 50-60px vertical

### Vertical Flow (TB)

```
[Title + Legend]

         [Node A]
            │
            ▼
         [Node B]
        ╱        ╲
    [Node C]  [Node D]
```

- Primary flow runs top-to-bottom
- Branching runs horizontally
- Same spacing rules

### Spacing Constants

| Measurement | Value |
|---|---|
| Canvas padding (all sides) | 40px |
| Title area height | 60px (title + legend + gap) |
| Node horizontal gap | 70px (center to center = node width + 70) |
| Node vertical gap | 55px |
| Arrow gap from node edge | 10px |
| Legend-to-diagram gap | 30px |

---

## Icon Library

The icon set is `references/icons.svg`: 87 outline icons on a 24-unit grid, stored as `<symbol id="i-NAME">` elements. Open the file in a browser to see the catalog. 86 icons come from Lucide (lucide.dev); `i-hub` is a custom icon drawn on the same grid. The symbols carry geometry only, so the diagram's `.icon` class supplies colour and stroke and they theme with the rest of the diagram.

### Using an icon

1. Copy the `<symbol>` elements the diagram needs from `icons.svg` into the diagram's `<defs>`, preceded by the one-line licence comment below. Copy only the symbols the diagram uses; the diagram stays a single self-contained file.
2. Place each icon with `<use>`, sized by `width`/`height`, with the matching size class:

```svg
<!-- Icons: Lucide (lucide.dev), ISC License, (c) Lucide Icons and Contributors. Source: references/icons.svg -->
<use href="#i-shield-check" x="666" y="258" width="28" height="28" class="icon icon-28"/>
```

### Stroke weight

A symbol's stroke scales with its rendered size, so each size has a class that holds the visible stroke at 1.5px. That sits half a pixel heavier than the 1px node outlines, which is what lets the icon read as the node's identity.

```css
.icon { fill: none; stroke: var(--stroke); stroke-linecap: round; stroke-linejoin: round; }
.icon-20 { stroke-width: 1.8; }    /* inline node, left of the label */
.icon-24 { stroke-width: 1.5; }    /* concept strip, compact stacked node */
.icon-28 { stroke-width: 1.29; }   /* stacked node, circle node */
.icon-32 { stroke-width: 1.125; }  /* bare-icon node */
```

For any other size, `stroke-width = 36 / size`.

### Concept map

Pick by meaning, and use one icon per concept across a diagram set.

| Concept | Icon |
|---|---|
| Person, client, approver | `user` (one), `users` (team), `user-plus` (enrolment, registration), `hand` (human handoff) |
| Agent, model | `bot`, `brain` |
| Request, message, chat | `message-square-text`, `message-circle-more` (feedback), `mail` |
| Server, API, backend | `server`, `webhook`, `plug` (integration) |
| Compute | `cpu` |
| Storage, state | `database`, `hard-drive`, `layers` |
| Browser, app, UI | `app-window` |
| Code, build | `code-xml`, `square-terminal`, `braces` (schema) |
| Document, draft, artifact | `file-text`, `files` (set of sources), `file-pen-line` (generate), `package` |
| Research, search, inspect | `file-search`, `search`, `text-search`, `scan-eye`, `eye` (review) |
| Scope, plan, goal | `target`, `hub` (scope/fan-out), `network` (decompose), `split` |
| Routing, decision | `signpost`, `route`, `waypoints`, `git-branch`, `arrow-left-right` |
| Verify, approve, audit | `shield-check`, `clipboard-check`, `list-checks`, `badge-check` (confirmed), `scale` (judge, reconcile) |
| Agreement, placement | `handshake` |
| Missing information | `file-question-mark` |
| Repair, configure | `wrench`, `settings` |
| Filter, dedupe | `funnel` |
| Fast path, trigger | `zap`, `bell` |
| Loop, retry | `refresh-cw`, `repeat` |
| Time, budget, limits | `clock`, `timer`, `calendar`, `gauge`, `circle-pause` (paused) |
| Checkpoint, milestone | `flag`, `milestone` |
| Recovery, fallback | `life-buoy` |
| Security, credentials | `lock`, `key-round`, `shield`, `id-card` |
| Ship, publish, send, exit | `rocket`, `upload`, `send`, `door-open` |
| External org, network | `building-2`, `globe`, `cloud` |
| Voice, phone, sound | `mic` (speaking in), `ear` (listening), `volume-2` (speaker, audio out), `audio-lines` (voice audio), `phone` |
| Payment, billing, payroll | `credit-card`, `receipt` (invoice), `banknote` (payroll, payout) |
| Version control | `git-commit-horizontal`, `git-merge`, `git-pull-request` |
| Knowledge base | `book-open` |

### Adding an icon

Download it from `https://cdn.jsdelivr.net/npm/lucide-static@latest/icons/NAME.svg`, strip the outer `<svg>` and every paint attribute (`stroke`, `fill`, `stroke-width`), wrap the remaining elements in `<symbol id="i-NAME" viewBox="0 0 24 24">`, and add it to `icons.svg` in alphabetical order with a catalog cell. Draw a custom icon only when Lucide has nothing for the concept, and draw it on the same 24-unit grid with 2px-equivalent spacing between strokes.

### Licence

Lucide is ISC-licensed (Feather-derived icons are MIT). The full notice lives in the header of `icons.svg`; each diagram carries the one-line comment shown above.

---

## SVG Structure

```svg
<svg viewBox="0 0 {W} {H}" fill="none" xmlns="http://www.w3.org/2000/svg">
  <style>
    :root { /* light mode tokens */ }
    @media (prefers-color-scheme: dark) { :root { /* dark tokens */ } }
    /* element styles using var() references, including .icon and .icon-NN */
  </style>
  <defs>
    <!-- arrow markers -->
    <!-- licence comment + the <symbol> elements this diagram uses -->
  </defs>
  <!-- title -->
  <!-- legend -->
  <!-- nodes (as <g> groups, icons as <use>) -->
  <!-- connections (as <line> or <path>) -->
</svg>
```

No `width`/`height` attributes on `<svg>` — only `viewBox`. This makes the diagram
scale responsively when embedded. Keep `fill="none"` on the root so connector paths never fill.

---

## Anti-Patterns

| Don't | Why |
|---|---|
| Fill nodes with color | Schema D is monochrome structure. Color = connections only. |
| Use more than 3 line styles | Diagram becomes a puzzle. Simplify. |
| Outline text as paths | Kills editability and searchability. |
| Add drop shadows or gradients | Foreign to the aesthetic. |
| Auto-layout with Mermaid | Defeats the purpose. Position by hand. |
| Crowd nodes together | Whitespace is the primary design tool. |

---

## Branded Set Conventions (Schema D.1 — June 2026)

Use these whenever producing a SET of diagrams (more than one displayed
together), such as the diagrams in a client proposal or a blog post.

### 1. Normalized canvas width

All diagrams in a set use the SAME viewBox width: **1100 units** (height varies
freely). Diagrams in a set display at equal CSS width, so unequal viewBox widths
render text/nodes at visibly different sizes — the most common consistency bug.
Layout narrow content left-aligned; right-side whitespace is fine (the logo
fills the corner).

### 2. Split title: main heading + subheading

One 16px title line is too quiet. Use two lines:

```svg
<text x="40" y="44" class="title">AI Voice Receptionist</text>
<text x="40" y="66" class="subtitle">The live audio loop and its tool calls</text>
```

```css
.title { font-family: 'JetBrains Mono', 'SF Mono', monospace; font-size: 24px; font-weight: 700; letter-spacing: -0.5px; fill: var(--stroke); }
.subtitle { font-family: 'JetBrains Mono', 'SF Mono', monospace; font-size: 11px; font-weight: 500; letter-spacing: 0.8px; text-transform: uppercase; fill: var(--stroke-light); }
```

This is a logo lockup applied to the diagram header: a heavy, tightly-tracked
monospace wordmark (the main heading) sitting above a smaller, tracked-out
uppercase tagline (the subheading) in dimmed ink.

Main heading = the THING (type of agent/system, 2-4 words). Subheading = the
one-sentence claim. Legend moves down to y=92/112; wrap all nodes+connections
in `<g transform="translate(0, 36)">` and add 36 to the viewBox height.

### 3. Brand mark, top right (optional)

A small monochrome logo in the top-right corner ties a set of diagrams to its
owner. Draw it stroke-only or fill-only in `var(--stroke)` so it follows the
theme, and keep it about 24px tall with a short wordmark beside it:

```svg
<g transform="translate(1016, 36)"><!-- your logo paths, ~24px tall, centred on 0,0 --></g>
<text x="1032" y="41" class="logo-text">YOUR.MARK</text>
```

```css
.logo-text { font-family: 'JetBrains Mono', monospace; font-size: 13px; font-weight: 700; letter-spacing: -0.3px; fill: var(--stroke); }
```

**Anchoring (any canvas width):** mark centre x = `width − 84`, wordmark x =
`width − 68`, both at y ≈ 30–35. Keep the mark OUTSIDE the content-shift `<g>`:
it is anchored to the canvas, not the diagram. Leave it out entirely if the
diagram has no owner to show.

### 4. Role tints (the "little bit of colour" exception)

Amendment to the no-fills rule: nodes MAY carry a faint role tint. Two roles
only; systems WE build stay unfilled —
that contrast is the point.

```css
.tint-person { fill: rgba(98,246,181,0.22); }   /* people/clients — green */
.tint-ext { fill: rgba(153,119,255,0.16); }     /* external systems — purple */
```

Apply as a second class: `class="node-rect tint-person"`.

### 5. Embedding in themed sites

The `prefers-color-scheme` media query follows the OS, not a site's `.dark`
class toggle. When embedding via `<img>` on a class-toggled site,
strip the dark media query from the deployed copy and place the image on a
fixed light plate (`bg-[#fdf6e3]`, 4px black border). The diagram then reads as
a consistent "paper schematic" in both site themes.

---

## Graph Grammar (Schema D.2)

Schema D.2 adds node shapes and connector devices for agent graphs, pipelines, and any diagram where the reader has to follow branching, joining, and looping flow. It was adapted from the "Graph Engineering" diagram set by @0xwhrrari (August 2026). The worked example is `references/example-icon-graph.svg`; copy its geometry rather than re-deriving it.

What D.2 keeps from Schema D: orchid connectors, warm ink, JetBrains Mono, the D.1 title lockup and the optional brand mark. The source set's black arrows, light geometric sans and kicker-above-title header were not adopted.

### 1. Shape carries role

The reader should be able to tell what kind of step a node is before reading its label. Use at most four shapes in one diagram, and keep each shape's meaning constant across a set.

| Shape | Role | Geometry |
|---|---|---|
| Inline rect | A system or component (the original Schema D node) | 40 tall, 20px icon left of the label |
| Stacked rect | A unit of work, an agent, a lane | 170 × 72, `rx="3"`; label centred at y=26, 28px icon centred below at y=34 |
| Circle | A transform or check that every item passes through | `r="44"`; label at cy−10, 28px icon at cy−2 |
| Diamond | A decision | 100 × 80, label centred inside, outgoing edges labelled |
| Bare icon | An endpoint: the input that enters or the output that leaves | 32px icon, no outline, label centred 22px below the icon |

Bare icons work only at the edges of a flow. A bare icon in the middle of a graph reads as decoration, not a step.

### 2. Lines leave flush and arrive with a gap

A one-way connection starts on the source node's edge and stops 10px short of the target, where the arrowhead sits. A line that floats off its source looks detached from it. Bidirectional connections keep the 10px gap at both ends.

### 3. Rounded elbows for fan-out and fan-in

Orthogonal routing with a 10px quadratic corner (`L300,160 Q300,150 310,150`) instead of a sharp right angle. Fan-out leaves the source as one line, splits at a shared vertical, and enters each branch horizontally. Fan-in mirrors it: each branch exits horizontally, turns onto a shared vertical bus, and one arrow carries the joined result into the next node.

### 4. Router junction

When a fan-out is a choice (one branch runs) rather than parallel work (all branches run), mark the split point with an open orchid circle, `r="3.5"`. Incoming and outgoing lines stop at the circle's edge. Label each branch with its condition.

### 5. Edge labels

Condition labels (YES / NO, PASS / FAIL, LOW / HIGH) are 10px mono, uppercase, tracked 0.08em, in `--stroke-light`. Put them above a horizontal line near its start, or beside a vertical one. Every outgoing edge of a diamond is labelled.

```css
.junction { fill: none; stroke: var(--accent); stroke-width: 1; }
.edge-label { font-family: 'JetBrains Mono', 'SF Mono', monospace; font-size: 10px; letter-spacing: 0.08em; text-transform: uppercase; fill: var(--stroke-light); }
```

### 6. Concept strip

A footer band for things every node can see but no arrow carries: shared state, the system's vocabulary, the stores behind the flow. Two full-width 1px rules 64px apart, an optional heading cell on the left, then equal cells each holding a 24px icon and an uppercase label, separated by short vertical dividers at 50% opacity. The strip sits 30–40px below the lowest connector. It does not replace the connection legend.

```css
.strip-rule { stroke: var(--stroke); stroke-width: 1; }
.strip-div { stroke: var(--stroke); stroke-width: 1; opacity: 0.5; }
```

### 7. Numbered panels

When one diagram compares several small patterns side by side, give each panel a header in the subtitle style with a two-digit index (`01  CHAIN`), and drop a dotted vertical leader from the panel to a one-line mixed-case caption beneath it. Align the headers and the captions on shared baselines across all panels.
