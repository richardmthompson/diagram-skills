---
name: c4-diagram
description: Generate C4 architecture diagrams (Structurizr DSL or Mermaid) in the user's brand colours (neo-brutalist style). On first use it asks for branding collateral and saves the brand. MUST INVOKE before creating or editing ANY mermaid diagram showing system architecture, containers, components, or deployment topology — even if the user never says "C4". USE WHEN 'c4 diagram', 'architecture diagram', 'container diagram', 'system context', 'deployment diagram', 'mermaid architecture'.
---

# C4 Diagram Generator

## Purpose

Make every C4 diagram the same way, so the recurring failures stop: asterisks rendering literally, white-on-white nodes, missing legends, colours that mean different things in different diagrams. The methodology behind it is `references/c4-guidelines.md`.

**Editing an existing diagram counts, and small edits count most.** Load the guidelines before touching any architecture Mermaid, however minor the change looks. Working from memory is how a `<-->` bidirectional arrow slips into a container diagram, which the rules forbid outright: they require two separate unidirectional arrows, each labelled independently.

**Client-facing versus internal diagrams.** Proposal diagrams shown to a client stay technology-neutral (name components by responsibility), while the C4 rules require technology on every container. Keep the client-facing diagram neutral and carry the technology on an internal twin of the same diagram.

## Step 0: Brand (every run)

Diagrams are always drawn in the user's brand colours. Before anything else, follow `references/brand-setup.md`:

- **Brand file found** (`.claude/diagram-brand.md` in the project, else `~/.claude/diagram-brand.md`): read it and use its `c4-diagram` roles in place of every hex value in this file. The palette tables below say which role each colour plays; the brand file says what the colour is.
- **No brand file:** stop and ask the user for a sample of their branding collateral with their brand colours on it (style guide, logo, website screenshot or address). Extract the colours, confirm them, write the brand file, then draw.

Never draw in the default palette without a brand file.

---

## Canonical References

| Document | What It Governs |
|----------|-----------------|
| `references/c4-guidelines.md` | C4 methodology, element rules, relationship rules, review checklist |
| `references/brand-setup.md` | First-run brand capture and the brand file every diagram uses |
| Structurizr MCP (`https://mcp.structurizr.com/mcp`) | DSL validation and export to Mermaid (Path A) |

---

## Two Authoring Paths

### Path A: Structurizr DSL (Formal Architecture Docs)

**When:** Design docs, living architecture documentation, anything that will be maintained.

Structurizr DSL is the authoring format. Mermaid is the rendering format. The pipeline:

```
Author DSL → validate via Structurizr MCP → export-mermaid → embed or render
```

MCP tools: `mcp__structurizr__validate`, `mcp__structurizr__parse`, `mcp__structurizr__inspect`, `mcp__structurizr__export-mermaid`

The validate/inspect step catches missing descriptions, unlabelled relationships, and wrong element types before they reach the diagram. This is the quality gate.

### Path B: Direct Mermaid (ADRs, Quick Sketches)

**When:** ADR-embedded diagrams, one-off explanatory diagrams, rapid iteration.

Write Mermaid directly using the templates and rules below. Skip Structurizr when the overhead outweighs the benefit, but still apply the element rules and review checklist manually.

**Both paths produce Mermaid.** The difference is whether validation happens automatically (Path A) or manually (Path B).

---

## Rendering Contexts

Diagrams render in several places with different configurations. Know which context you're targeting.

### Context 1: Website (React Component)

A Mermaid React component on the site handles all theming. Diagram definitions in TypeScript files contain **raw Mermaid chart strings with NO init block**. The component applies:

- Font: `JetBrains Mono, monospace` (14px)
- Theme: `base` with the palette's colour variables
- Flowchart: `htmlLabels: true`, `curve: basis`, `padding: 20`, `nodeSpacing: 50`, `rankSpacing: 80`
- Dark mode: Full alternate palette via MutationObserver on `<html>` class

**For website diagrams:** Define chart in TypeScript, omit init block, supply `diagramLegend` array alongside the chart.

```typescript
// In the site's diagram definitions file
{
  diagramChart: `graph LR
  linkStyle default fill:#ffffff
  subgraph system ["System Name"]
    style system fill:#f0fdf4,stroke:#000000,stroke-width:3px
    NODE["Name\\n[Type]\\nDescription"]
    style NODE fill:#62f6b5,stroke:#000000,color:#000000,stroke-width:3px
  end`,
  diagramLegend: [
    { color: '#62f6b5', label: 'Container' },
    { color: '#ffdd03', label: 'Database', rounded: true },
    { color: '#9977ff', label: 'External System' },
  ],
}
```

### Context 2: Markdown-Embedded (ADRs, Design Docs)

**Used in:** ADR files, DESIGN.md, any markdown document.

The init block IS required here because no React component handles theming. Use the Outfit font (body copy font, matches surrounding prose).

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#ffffff',
    'primaryBorderColor': '#000000',
    'primaryTextColor': '#000000',
    'lineColor': '#000000',
    'fontSize': '13px',
    'fontFamily': 'Outfit, sans-serif',
    'edgeLabelBackground': '#ffffff'
  },
  'flowchart': {
    'nodeSpacing': 25,
    'rankSpacing': 60,
    'curve': 'basis',
    'padding': 14
  }
}}%%
```

**Legend in markdown context:** Add a text caption below the diagram listing colors and their meanings. Or use the Mermaid `%%` comment + a markdown table immediately after the code fence.

### Context 3: Viewport Viewer (Interactive Exploration)

**When to use:** diagrams too large for static rendering, or when the reader needs to zoom and pan. Keep `.mmd` files as raw Mermaid with NO init block and open them in any zoom/pan viewer that applies the theme variables above (a small Vite + React page with `react-zoom-pan-pinch` does the job).

### Context 4: Standalone HTML Inside a Project's Docs

**When to use:** project-internal documentation that wants zoom and pan but must not be published, such as an architecture pack for one piece of work or an internal design walkthrough.

Copy the small viewer libraries (for example `panzoom.min.js`) into the project's own docs folder and reference them relatively. Keep internal documentation out of any folder your site publishes: documentation is not public unless it was deliberately made public.

**Load Mermaid locally, never from a CDN.** Use a single-file UMD build referenced as `<script src="./mermaid.min.js">`, so the page renders offline with no third-party dependency. The `mermaid.esm.min.mjs` sitting in the repo is only a chunk-loader stub that imports `./chunks/…`; it is not self-contained and will not work standalone. Gitignore the roughly 3 MB `mermaid.min.js` rather than committing it, and leave a re-fetch `curl` command in the `.gitignore` comment beside it. The tradeoff: a fresh clone will not render until that file is fetched again.

**The anti-pattern this replaces** is a one-off `<script src="cdn-mermaid">` page that duplicates the theming, and, separately, dropping internal documentation into a published folder. Inline Mermaid in markdown is also out for large diagrams: it renders too cramped to read.

---

## Color Palette

### The Principle

Color encodes **role in this diagram**, not element type. The same element type (Person, Container) can have different colors in different diagram types based on what the diagram is highlighting.

- **Mint** = primary focus of this diagram (what you're drawing attention to)
- **Yellow** = supporting infrastructure, data stores, systems you control
- **Purple** = external / third-party systems
- **White** = neutral, de-emphasized, secondary actors
- **Gray** = deprecated, redirects, least important

### Per-Level Color Mapping

| Element | L1 Context | L2 Container | L3 Component | Deployment |
|---------|-----------|--------------|--------------|------------|
| Person (primary) | Mint `#62f6b5` | White `#ffffff` | — | Mint `#62f6b5` |
| Your system | Yellow `#ffdd03` | — | — | — |
| Your containers | — | Mint `#62f6b5` | — | Matches host color |
| Your components | — | — | Mint `#62f6b5` | — |
| Data stores (DB, vector) | — | Yellow `#ffdd03` | Yellow `#ffdd03` | Yellow `#ffdd03` |
| Infrastructure (VPS, proxy) | — | — | — | Yellow `#ffdd03` |
| Web properties (Vercel) | — | — | — | Mint `#62f6b5` |
| External systems | Purple `#9977ff` | Purple `#9977ff` | Purple `#9977ff` | Purple `#9977ff` |
| Neutral grouping (DNS) | Gray `#f5f5f5` | — | — | Gray `#f5f5f5` |

**Why Person changes:** In L1, persons ARE the primary actors — they get mint. In L2, the zoom shifts to containers — persons fade to white so containers stand out.

### Node Colors (Full Strength)

| Role | Hex | Text | Stroke |
|------|-----|------|--------|
| Primary focus | `#62f6b5` | `#000000` | `#000000` |
| Infrastructure / data | `#ffdd03` | `#000000` | `#000000` |
| External service | `#9977ff` | `#ffffff` | `#000000` |
| Neutral / de-emphasized | `#ffffff` | `#000000` | `#000000` |
| Deprecated / redirect | `#f5f5f5` | `#888888` | `#000000` |

### Subgraph Colors (Tinted Backgrounds)

Lighter tints so inner nodes remain visible:

| Role | Hex |
|------|-----|
| Your primary system boundary | `#e8faf0` (mint tint) or `#f0fdf4` (light green) |
| Your infrastructure boundary | `#fff8e0` (yellow tint) |
| External service boundary | `#f0ebff` (purple tint) |
| Neutral grouping | `#f5f5f5` (gray) |
| System boundary (L3 outer) | `#f8f8f8` (near-white) |

### Color Routing Rule

DNS records, load balancers, and routing nodes inherit the color of the system they resolve to. A DNS record pointing to Vercel gets mint fill. A DNS record pointing to a VPS gets yellow fill. This visually traces the traffic path through color alone.

---

## Element Rules (Mandatory)

Every node must have four components (from C4 guidelines section 3):

1. **Name** — Short, memorable, consistent across all diagrams
2. **Type** — Explicitly stated in brackets: `[Person]`, `[Software System]`, `[Container: FastAPI / Python]`, `[Component: LangGraph]`
3. **Technology** — Required for Containers and Components. Omit for Persons and Software Systems at L1.
4. **Description** — One or two sentences on responsibility. Not implementation detail.

### Node Label Format

```
NODE["Name
─────────────────────
Type / Technology
Responsibility line 1
Responsibility line 2"]
```

The `─────` character (U+2500 BOX DRAWINGS LIGHT HORIZONTAL, ~21 chars wide) creates visual separation. Use this for markdown-embedded diagrams.

For website diagrams (TypeScript), use `\\n[Type]\\nDescription` format (the component handles rendering):

```
NODE["Name\\n[Container: FastAPI / Python]\\nSession management and\\nconversation orchestration"]
```

---

## Relationship Rules

1. **No bidirectional arrows.** Never use `<-->`. For genuinely bidirectional connections (WebSocket, WebRTC, pub/sub), draw **two separate unidirectional arrows** with independent labels describing what flows in each direction. Each arrow tells its own story.
    ```
    # WRONG — hides what flows in each direction
    A <-->|"WebSocket"| B

    # WRONG — single arrow that claims to go both ways
    A -->|"Sends and receives data via WebSocket"| B

    # RIGHT — two arrows, each independently labelled
    A -->|"Sends commands via WebSocket"| B
    B -->|"Sends events via WebSocket"| A
    ```
2. **Every line labelled.** "Sends customer events to" not "Uses".
3. **Protocol specified** for inter-container relationships: `"JSON/HTTPS"`, `"WebSocket"`, `"WebRTC audio"`.
4. **Sentence test:** Read each line aloud. "The Voice Runtime sends transcripts to the API Application via HTTP." If it works as a sentence, the relationship works.
5. **Consistent approach per diagram.** Either dependency arrows ("calls", "reads from") or data flow arrows ("sends X to"). Pick one.

### Data Flow Accuracy

Show actual communication paths. Static frontend files don't "call" backend modules — the browser loads them, then makes separate requests. Inside a VPS, Caddy is the routing layer:

```
# RIGHT — shows the actual routing
CADDY -->|"/"| STATIC
CADDY -->|"/api/*"| LLM_MOD

# WRONG — implies direct frontend-to-backend communication
STATIC --> LLM_MOD
```

---

## Formatting Rules

### Never Use Markdown in Node Labels

```
# WRONG — renders asterisks literally in Mermaid
NODE["**Bold Title**<br/>Description"]

# RIGHT — plain text with separator
NODE["Title
─────────────────────
Description"]
```

### Subgraph Titles in UPPERCASE

```
subgraph VPS ["CLOUD VPS · FRANKFURT"]
```

### Explicit Style Statements

Always apply styles per node and per subgraph. The init block sets defaults but colors require explicit `style` directives:

```
style SUBGRAPH fill:#fff8e0,stroke:#000000,stroke-width:2px,color:#000000
style NODE fill:#ffdd03,stroke:#000000,stroke-width:2px,color:#000000
```

### Stroke Widths

| Width | Use |
|-------|-----|
| `3px` | Primary actors, key systems, focal containers |
| `2px` | Standard nodes and subgraphs |
| `1px` | De-emphasized elements |

### Title

Every diagram gets a title stating type and scope. Format: "Container diagram for Sales Bot Voice Agent" — type first, then subject.

For website diagrams, the `title` and `level` fields in the TypeScript definition serve this purpose. For markdown-embedded diagrams, use a caption line above or below the code fence.

---

## Legend (Mandatory)

Every diagram must include a legend. Format depends on rendering context.

### Website Context

Supply a `diagramLegend` array alongside the chart definition:

```typescript
diagramLegend: [
  { color: '#62f6b5', label: 'Container' },
  { color: '#ffdd03', label: 'Database', rounded: true },
  { color: '#9977ff', label: 'External System' },
  { color: '#ffffff', label: 'Person' },
]
```

The `rounded` flag indicates database cylinder styling.

### Markdown Context

Add a legend table immediately after the Mermaid code fence:

```markdown
| Colour | Meaning |
|--------|---------|
| 🟢 Mint (`#62f6b5`) | Your containers |
| 🟡 Yellow (`#ffdd03`) | Data stores |
| 🟣 Purple (`#9977ff`) | External systems |
| ⚪ White (`#ffffff`) | Persons |
```

Or embed as a Mermaid caption line:

```
_C4 Container Diagram: Sales Bot Voice Agent. Mint = containers, Yellow = data stores, Purple = external services._
```

---

## Diagram Type Templates

### L1: System Context

```
flowchart LR
  linkStyle default fill:#ffffff

  subgraph diagram ["System Landscape View"]
    style diagram fill:transparent,stroke:none

    PERSON["Name\n[Person]\nRole description"]
    style PERSON fill:#62f6b5,stroke:#000000,color:#000000,stroke-width:3px

    SYSTEM["Your System\n[Software System]\nWhat it does"]
    style SYSTEM fill:#ffdd03,stroke:#000000,color:#000000,stroke-width:3px

    EXT("External System\n[Software System]\nWhat it provides")
    style EXT fill:#9977ff,stroke:#000000,color:#000000,stroke-width:3px
  end

  PERSON -.->|"Sends commands\nand queries"| SYSTEM
  SYSTEM -.->|"Reads/writes data\n[REST / HTTPS]"| EXT
```

Persons at L1 get mint (primary actors). Your system gets yellow. External systems get purple. Dashed lines for cross-system boundaries.

### L2: Container

```
flowchart LR
  linkStyle default fill:#ffffff

  subgraph diagram ["System Name"]
    style diagram fill:#ffffff,stroke:#000000,stroke-width:3px

    PERSON["Name\n[Person]\nRole"]
    style PERSON fill:#ffffff,stroke:#000000,color:#000000,stroke-width:3px

    subgraph system ["System Name [Software System]"]
      style system fill:#f0fdf4,stroke:#000000,stroke-width:3px

      APP["Application\n[Container: Stack]\nResponsibility"]
      style APP fill:#62f6b5,stroke:#000000,color:#000000,stroke-width:3px

      DB[("Database\n[Container: PostgreSQL]\nStores X")]
      style DB fill:#ffdd03,stroke:#000000,color:#000000,stroke-width:3px
    end

    EXT["External\n[Software System]\nProvides Y"]
    style EXT fill:#9977ff,stroke:#000000,color:#ffffff,stroke-width:3px
  end

  PERSON -->|"Browser"| APP
  APP -->|"SQL"| DB
  APP -->|"HTTPS"| EXT
```

Persons fade to white. Containers get mint. Data stores get yellow.

### L3: Component

```
flowchart TB
  linkStyle default fill:#ffffff

  subgraph system ["System Name"]
    style system fill:#f8f8f8,stroke:#000000,stroke-width:3px

    subgraph container ["Container Name [Stack]"]
      style container fill:#f0fdf4,stroke:#000000,stroke-width:4px

      COMP["Component\n[Component: Technology]\nResponsibility"]
      style COMP fill:#62f6b5,stroke:#000000,color:#000000,stroke-width:3px
    end

    SIBLING["Sibling Container\n[Container: Stack]\nConnected via"]
    style SIBLING fill:#62f6b5,stroke:#000000,color:#000000,stroke-width:3px
  end

  EXT["External\n[Software System]\nProvides Y"]
  style EXT fill:#9977ff,stroke:#000000,color:#ffffff,stroke-width:3px
```

Outer system boundary gets near-white `#f8f8f8`. The zoomed-in container gets a 4px border and light green fill `#f0fdf4` to distinguish it from sibling containers.

### Deployment

```
flowchart TB
  subgraph DNS ["DNS PROVIDER"]
    DNS_A["domain.com\n─────────────────────\nA → IP address"]
  end

  subgraph HOST ["HOSTING PROVIDER"]
    WEB["Website\n─────────────────────\nStatic export\nContent description"]
  end

  subgraph VPS ["VPS · LOCATION"]
    PROXY["Reverse Proxy\n─────────────────────\nRouting + TLS"]
    API["API Server\n─────────────────────\nStack / Language"]
    PROXY -->|"/api/*"| API
  end

  subgraph EXT ["EXTERNAL SERVICE"]
    SVC["Service Name\n─────────────────────\nWhat it provides"]
  end

  DNS_A -->|"resolves to"| WEB
  USER["User"] -->|"HTTPS"| DNS_A

  style DNS fill:#f5f5f5,stroke:#000000,stroke-width:2px,color:#000000
  style HOST fill:#e8faf0,stroke:#000000,stroke-width:2px,color:#000000
  style VPS fill:#fff8e0,stroke:#000000,stroke-width:3px,color:#000000
  style EXT fill:#f0ebff,stroke:#000000,stroke-width:2px,color:#000000
  style USER fill:#62f6b5,stroke:#000000,stroke-width:3px,color:#000000
```

Deployment diagrams use the `─────` separator pattern (no `[Type]` brackets — infrastructure is self-evident). Color follows the routing rule: DNS records match their target's color.

### Dynamic (Sequence)

C4 dynamic diagrams show runtime behaviour for a specific flow. Use Mermaid `sequenceDiagram` with `autonumber` for numbered interactions.

**Color hierarchy — same principle as flowcharts:**
- **Participant group boxes** (`box` directive) = very subtle tints (0.08 opacity). These are the equivalent of subgraphs.
- **Actor boxes** (the small rectangles) = vibrant full-strength colours. These are the equivalent of nodes.
- **Phase backgrounds** (`rect` directive) = subtle tints (0.10-0.12 opacity). Visual grouping for lifecycle phases.

**Mermaid limitation:** Sequence diagram actor boxes cannot be coloured via `themeVariables` or CSS — Mermaid's internal SVG `<style>` overrides both. Actor boxes have a `name` attribute matching the participant alias. Use post-render JavaScript with `style.setProperty('fill', colour, 'important')` to colour them.

**Font sizing limitation:** `fontSize` in themeVariables and sequence-specific font configs (`actorFontSize`, `messageFontSize`) are unreliable in Mermaid v11 sequence diagrams. Use post-render JS to scale text elements.

**Template (standalone HTML):**

```html
<script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
<script>
mermaid.initialize({ startOnLoad: false, theme: 'base', securityLevel: 'loose',
  themeVariables: { /* the theme variables from Context 2 */ }
});

// Colour map: participant alias → vibrant fill
var actorFills = {
  'A': '#62f6b5',  // mint — your code / primary
  'B': '#ffdd03',  // yellow — infrastructure
  'C': '#f97316',  // orange — browser/user
  'D': '#9977ff',  // purple — external service
};

mermaid.run().then(function() {
  // Colour actor boxes by name attribute
  var rects = document.querySelectorAll('rect.actor');
  for (var i = 0; i < rects.length; i++) {
    var n = rects[i].getAttribute('name');
    if (n && actorFills[n]) {
      rects[i].style.setProperty('fill', actorFills[n], 'important');
      rects[i].style.setProperty('stroke', '#000000', 'important');
      rects[i].style.setProperty('stroke-width', '2px', 'important');
    }
  }

  // Scale text in sequence diagram SVG (second SVG if page has multiple diagrams)
  var svgs = document.querySelectorAll('.mermaid svg');
  var seqSvg = svgs[svgs.length > 1 ? 1 : 0];
  var texts = seqSvg.querySelectorAll('text');
  for (var j = 0; j < texts.length; j++) {
    var sz = parseFloat(getComputedStyle(texts[j]).fontSize) || 12;
    texts[j].style.setProperty('font-size', Math.max(sz * 1.4, 15) + 'px', 'important');
  }
});
</script>
```

**Mermaid sequence markup with coloured groups:**

```
sequenceDiagram
    autonumber

    box rgba(255, 221, 3, 0.08) INFRASTRUCTURE
        participant A as Server
        participant B as Handler
    end

    box rgba(98, 246, 181, 0.08) YOUR CODE
        participant C as bot()
        participant D as Pipeline
    end

    rect rgba(255, 221, 3, 0.12)
        Note over A,B: PHASE 1: STARTUP
        A->>B: Initialize
    end

    rect rgba(98, 246, 181, 0.12)
        Note over C,D: PHASE 2: EXECUTION
        C->>D: Run pipeline
    end
```

**Key rules:**
1. Always use `autonumber` (C4 dynamic diagrams require numbered interactions)
2. Group boxes at 0.08 opacity — barely visible, just hints at grouping
3. Phase rects at 0.10-0.12 opacity — subtle, don't compete with actor colours
4. Actor colours MUST be applied via post-render JS (see template above)
5. Font scaling MUST be applied via post-render JS (Mermaid v11 ignores config)
6. Use UMD build (`mermaid.min.js`), NOT ESM module — ESM breaks top-level await in standalone HTML
7. Use `mermaid.run().then()`, NOT `startOnLoad: true` — need the callback for post-render colouring

---

## Review Checklist (Mandatory Gate)

Run through before considering any diagram done. Adapted from C4 guidelines section 6.

**General:**
- [ ] Diagram has a title (type + scope)?
- [ ] Diagram has a legend (diagramLegend array or markdown table)?
- [ ] Colors come from the brand file, by role?

**Elements:**
- [ ] Every element has a name?
- [ ] Every element has an explicit type (`[Person]`, `[Container: X]`, `[Component: X]`)?
- [ ] Technology stated for all Containers and Components?
- [ ] Description present (responsibility, not implementation)?
- [ ] All acronyms explained?

**Relationships:**
- [ ] No bidirectional arrows (`<-->`) or "sends and receives" single arrows?
- [ ] Bidirectional connections split into two independent unidirectional arrows?
- [ ] Every line has a label?
- [ ] Labels match arrow direction (read aloud as sentence)?
- [ ] Protocols specified for inter-container lines?
- [ ] Consistent approach (all dependency OR all data flow)?

**Visual:**
- [ ] No `**bold**` markdown in node labels?
- [ ] No white-on-white (every node has explicit fill)?
- [ ] Subgraphs have tinted backgrounds?
- [ ] Stroke widths applied (3px focal, 2px standard, 1px de-emphasized)?

---

## Common Mistakes

1. **Markdown bold in labels** — `**text**` renders as literal asterisks in Mermaid. Use plain text.
2. **White-on-white** — Every subgraph needs a tinted background. Every node needs an explicit fill colour.
3. **Missing init block (markdown context)** — Without it, Mermaid uses default theme with rounded corners and blue fills. Website context: the component handles this, don't add init blocks.
4. **Init block in website context** — Don't add `%%{init}%%` to diagrams defined in TypeScript. The MermaidDiagram component applies theming. An init block would conflict.
5. **HTML in labels without securityLevel:loose** — `<b>`, `<span style>` only work in self-contained HTML files with `securityLevel: 'loose'` and `htmlLabels: true`. In markdown, use plain text only.
6. **Wrong data flow** — Static files don't call backends. Show the actual routing (browser → proxy → backend).
7. **Flat hierarchy** — Use subgraphs to show system boundaries. Flat diagrams lose the C4 "zoom" metaphor.
8. **No legend** — The most common omission. Always include one.
9. **"Uses" as a relationship label** — Zero information. Specify what flows and how.
10. **Mixed abstraction levels** — A Container and a Component as peers on the same diagram. Each diagram is one zoom level.
11. **Sequence actor colours via CSS or themeVariables** — Neither works. Mermaid v11's internal SVG stylesheet overrides both. Only `style.setProperty('fill', colour, 'important')` via post-render JS works. Target actors by `rect.actor` class and `name` attribute.
12. **Sequence font sizes via config** — `actorFontSize`, `messageFontSize`, `noteFontSize` in sequence config are ignored in Mermaid v11. Scale all text elements post-render with JS.
13. **ESM module import for standalone HTML** — `import mermaid from '...esm.min.mjs'` breaks top-level await silently. Use UMD build (`mermaid.min.js`) with `mermaid.run().then()`.
14. **Vibrant group boxes in sequence diagrams** — Group box (`box`) fills at full opacity compete with phase rects and actor boxes. Use 0.08 opacity for groups, full strength for actors only.
15. **Bidirectional arrows or "sends and receives" labels** — `<-->` hides what flows in each direction. A single `-->` with "sends and receives" is equally bad — one arrow claiming to go both ways. For genuinely bidirectional connections (WebSocket, WebRTC, pub/sub), draw two separate unidirectional arrows with independent labels. Each arrow tells its own story: `A -->|"Sends commands via WS"| B` and `B -->|"Sends events via WS"| A`.
