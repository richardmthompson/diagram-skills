# C4 Diagramming Guidelines

Reference for creating architecture diagrams using the C4 model. Sourced from Simon Brown's c4model.com, his conference talks, and our own tooling decisions.

---

## 1. Philosophy

A good architecture diagram argues visually. The structure and labels should explain the concept even if you strip out all colour and decoration. Two self-checks before finishing any diagram:

1. Does the visual structure mirror the concept's behaviour?
2. Could someone learn something concrete from this diagram without anyone explaining it to them?

Think like a developer, not an architect. Diagrams should reflect reality (what we built, what we're building) rather than abstract conceptual layers that make no sense to someone reading the code.

---

## 2. The Four C4 Levels

Each level is a different zoom. Draw them in any order. Do not confuse diagram levels with design process stages.

### Level 1: System Context

Shows your system as a single box, surrounded by the people who use it and the external systems it connects to.

- **Scope:** One software system
- **Elements:** People, software systems (yours + external)
- **No technology details.** This is for everyone, including non-technical audiences.
- **Stability:** Very high. Rarely changes.
- **Recommendation:** Always create one.

### Level 2: Container

Zoom into your system. Shows the major runtime units (applications, databases, queues, file stores) and how they communicate.

- **Scope:** Inside one software system
- **Elements:** Containers (anything that runs or stores data), plus connected people and external systems
- **Technology choices appear here.** Label each container with its stack.
- **Protocols on the lines.** HTTPS, WebSocket, WebRTC, gRPC, AMQP.
- **Do not show deployment topology** (load balancers, clustering, replicas). That belongs on a deployment diagram.
- **Stability:** Relatively high. Changes with major architecture shifts.
- **Recommendation:** Always create one.

### Level 3: Component

Zoom into one container. Shows the internal groupings of functionality.

- **Scope:** Inside one container
- **Elements:** Components (groups of related code behind an interface), plus connected containers and external systems
- **Components are not JARs, DLLs, packages, or namespaces.** Those are organisational constructs. A component is a functional grouping.
- **Stability:** Low. Changes as code evolves.
- **Recommendation:** Optional. Create only if it adds value. Consider generating from code analysis.

### Level 4: Code

Class diagrams, ER diagrams, function maps inside one component.

- **Recommendation:** Do not create manually. Generate from your IDE if needed. Goes stale almost immediately.

---

## 3. Element Rules

Every box on a C4 diagram needs four things:

1. **Name.** Short, memorable, consistent across all diagrams.
2. **Type.** Explicitly stated: Person, Software System, Container, or Component. Never implied by shape alone.
3. **Technology.** Required for Containers and Components. "FastAPI/Python", "React SPA", "PostgreSQL 15".
4. **Description.** One or two sentences on what this element is responsible for. Not implementation detail, just responsibility.

If the name is vague, the description saves it. "Content Data" tells you nothing. "Content Data: stores and retrieves approved knowledge articles for grounded bot responses" tells you everything.

---

## 4. Relationship Rules

Every line on a C4 diagram:

1. **One direction only.** No bidirectional arrows. If the relationship goes both ways, summarise the intent in one arrow. "Makes API calls to" covers request and response.
2. **Labelled.** Every line gets a description matching the arrow direction. "Sends customer events to" not just "Uses".
3. **Protocol specified** for inter-container relationships. "JSON/HTTPS", "WebSocket", "WebRTC audio".
4. **Consistent approach.** Choose either dependency arrows ("calls", "reads from") or data flow arrows ("sends X to"). Stick with one per diagram.

Read each line aloud as a sentence. "The single page app makes API calls to the API application using JSON over HTTPS." If it works as a sentence, the line works.

---

## 5. Notation Rules

### Legend

Every diagram must include a key/legend explaining shapes, colours, line styles, and icons. Embedded in the diagram, not in a separate document. Even if the meaning seems obvious.

### Colour

Colour complements text. It never carries meaning on its own. The diagram must make sense in black and white. Avoid red/green distinctions (colourblindness). Define every colour in the legend.

### Shapes

Shape-independent by default. If you use different shapes (cylinders for databases, stick figures for people), explain them in the legend. Shapes confirm what the text already says.

### Icons

Cloud provider icons, framework logos, etc. are fine as supplementary information. They must appear in the legend. The diagram must still make sense without them.

### Titles

Every diagram gets a title stating the type and scope. Format: "Container diagram for Sales Bot Voice Agent". Type first, then subject.

---

## 6. Review Checklist

Run through these yes/no questions before considering a diagram done. Adapted from c4model.com/diagrams/checklist.

**General:**
- Does the diagram have a title (type + scope)?
- Does the diagram have a key/legend?

**Elements:**
- Does every element have a name?
- Is the type of every element explicit?
- Do you understand what every element does?
- Are technology choices stated where applicable?
- Are all acronyms explained?
- Are shapes, colours, icons, border styles, and sizes explained in the legend?

**Relationships:**
- Does every line have a description?
- Does each description match the arrow direction?
- Are technology choices (protocols) stated where applicable?
- Are line styles, colours, and arrow types explained in the legend?

---

## 7. Common Mistakes

**Boxes without labels.** Named boxes with no description or type. The reader guesses what "Service Layer" means.

**"Uses" as a relationship label.** Adds zero information. Be specific about what flows and how.

**Mixed abstraction levels.** Showing a Container and a Component on the same diagram as peers. Each diagram is one zoom level.

**Hub-and-spoke hiding real relationships.** Everything going into and out of a message bus. Draw the point-to-point relationships and note the messaging mechanism on the line.

**Deployment on container diagrams.** Load balancers, clustering, replicas belong on deployment diagrams, not container diagrams.

**Colour as sole differentiator.** Two elements distinguished only by colour. Add text, shape, or both.

**No legend.** The most common omission. Always include one.

---

## 8. Supplementary Diagram Types

Beyond the core four levels:

**System Landscape:** System Context without a single-system focus. Shows all systems in an organisation or department. Good for orienting someone to the whole estate.

**Dynamic Diagram:** Shows runtime behaviour for a specific feature or user story. Numbered interactions between elements. Use sparingly, only for important or complicated flows.

**Deployment Diagram:** Maps containers to infrastructure (servers, VMs, cloud services, Docker). Create one per environment (production, staging, dev). Cloud provider icons encouraged here.

---

## 9. Tooling

### Structurizr DSL (Primary)

We use Structurizr DSL to define architecture models as text. The Structurizr MCP server validates, parses, and exports diagrams without needing a GUI.

**Capabilities via MCP:**
- Validate DSL syntax
- Parse DSL into a workspace model
- Inspect for rule violations (missing descriptions, technology choices)
- Export to Mermaid or PlantUML

**Rendering pipeline:**
DSL → Structurizr MCP → Mermaid/PlantUML text → render to SVG/PNG

Rendering options:
- Mermaid via Playwright (screenshot rendered diagram in browser)
- PlantUML server (local Java or public server)
- Structurizr playground (paste DSL, export from browser)

**MCP configuration** (in `.mcp.json`):
```json
"structurizr": {
  "command": "npx",
  "args": ["mcp-remote", "https://mcp.structurizr.com/mcp"]
}
```

### Excalidraw (Secondary)

For hand-drawn aesthetic diagrams. Use `/excalidraw-diagram` skill. Generates JSON, renders via excalidraw.com or Obsidian plugin. Good for conceptual diagrams that don't need strict C4 semantics. Includes self-validation loop (render PNG, review, iterate).

### When to Use Which

| Need | Tool |
|------|------|
| C4 architecture diagram with correct semantics | Structurizr DSL → validate → export Mermaid |
| Conceptual sketch, workflow, or non-C4 visual | Excalidraw |
| Inline Mermaid in documentation | Export from Structurizr DSL — don't author Mermaid directly |

**Mermaid is a rendering format, not an authoring format.** Writing Mermaid directly skips validation and allows silently broken diagrams: missing descriptions, unlabelled relationships, wrong element types. The Structurizr DSL → validate → export-mermaid pipeline is the quality gate that catches these before they land in documentation. Even for a quick inline diagram, author in DSL first.

---

## 10. Colour Palette (Neo-Brutalist)

The default palette used by the `c4-diagram` skill:

| Role | Colour | Hex | Usage |
|------|--------|-----|-------|
| Primary accent | Mint green | `#62f6b5` | Highlights, key elements |
| Secondary accent | Yellow | `#ffdd03` | Backgrounds, emphasis |
| Tertiary | Purple | `#9977ff` | Optional differentiation |
| Dark | Black | `#000000` | Borders, text, lines |
| Light | White | `#ffffff` | Backgrounds |
| Muted | Grey | varies | Supporting text, secondary elements |

Keep borders bold (3-4px). Use high contrast. The neo-brutalist aesthetic favours hard edges over gradients.

---

## Sources

- Simon Brown, "Visualising Software Architecture with the C4 Model" (conference talk, transcribed)
- c4model.com (all pages, scraped 2026-03-31)
- c4model.com/tooling (tooling comparison)
- IndyDevDan, "Build Beautiful Diagrams with Claude Code" (Excalidraw skill methodology)

---

**Last Updated:** 2026-03-31
