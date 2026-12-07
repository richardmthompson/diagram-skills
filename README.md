# Diagram Skills for Claude Code

Two Claude Code skills and one subagent for drawing diagrams that people can actually read. They come out of VOX, the agent system I run my work through, where they draw every architecture diagram, proposal diagram and agent flow.

- **`svg-diagram`** draws hand-positioned SVG: flows, loops, pipelines, agent graphs. Quiet, monochrome, one accent colour, light and dark mode in one file.
- **`c4-diagram`** draws software architecture with the C4 model (context, container, component, deployment, sequence) as themed Mermaid, optionally validated through Structurizr.
- **`c4-diagram-agent`** is a subagent that runs the C4 skill in its own context and hands back only the finished diagram and its legend.

## Which one to use

```
What are you drawing?
│
├─ How a piece of SOFTWARE is built ──────────► c4-diagram
│    (systems, containers, components,           L1 context first,
│     where it's deployed, who calls whom)       then L2 containers
│
└─ How something FLOWS ───────────────────────► svg-diagram
     (a business loop, a sales process,          Schema D.2 for anything
      an agent pipeline, a decision path)        with branches or loops
```

Rule of thumb: if the boxes are pieces of software and the arrows carry data, it is C4. If the boxes are steps and the arrows carry work, it is SVG.

## Install

```bash
git clone https://github.com/richardmthompson/diagram-skills.git
cd diagram-skills

# Skills, available in every project
mkdir -p ~/.claude/skills ~/.claude/agents
cp -R skills/svg-diagram skills/c4-diagram ~/.claude/skills/
cp agents/c4-diagram-agent.md ~/.claude/agents/
```

To keep them in one project only, copy into that project's `.claude/skills/` and `.claude/agents/` instead.

The C4 skill's validation path uses the Structurizr MCP server. It is optional; without it the skill writes Mermaid directly and runs its checklist by hand.

```bash
claude mcp add structurizr -- npx mcp-remote https://mcp.structurizr.com/mcp
```

Restart Claude Code. Both skills trigger on their own when you ask for a diagram; you can also name them ("use svg-diagram").

## First run: your brand

The first time either skill runs, it stops and asks for a sample of your branding collateral: a style guide, your logo, a screenshot of your website, or just its address. It pulls out your brand colours, shows them to you to confirm, checks they are readable, and saves them to `~/.claude/diagram-brand.md`. From then on every diagram, from both skills, is drawn in those colours.

- To brand one project differently (a client's diagrams in the client's colours), choose "client" when asked; the file goes in that project's `.claude/` folder and wins there.
- To change your brand, edit the file. To start over, delete it and the next diagram asks again.

## How VOX uses them

### 1. Mapping a business process (svg-diagram)

The first diagram worth drawing for any business is its main loop: the stations work passes through, from finding a customer to delivering and back again.

```
Draw my agency's client loop as an svg-diagram (Schema D.2):
find leads → qualify → pitch → onboard → deliver → report results → back to find leads.
Mark "qualify" as a decision (fit / no fit). Put the tools we use in the concept strip.
```

Then have Claude interview you about it, and stop it when it drifts into detail. The map is for the big rocks; the detail comes later, one box at a time. A loop like this doubles as a diagnostic: give each box three questions, and weak answers show where the business hurts.

### 2. Client proposals (svg-diagram, Schema D.1)

When several diagrams sit together in a proposal, VOX applies the set rules so they look like one family:

- every diagram is the same width (1100 units), so text is the same size on the page
- a two-line title: the THING in heavy type, the one-sentence claim underneath
- a faint green tint for people, faint purple for outside systems; what we build stays unfilled

Client-facing diagrams name parts by what they do, not by technology. The technical version lives in an internal C4 twin.

### 3. Design documents (c4-diagram via the subagent)

When VOX writes a system's design document, the main session never loads the C4 rules itself. It writes a short brief and hands it to `c4-diagram-agent`:

```
C4 Level: L2
Rendering context: markdown-embedded
Elements:
  - Customer [Person]: books appointments by phone
  - Voice Agent [Container: Python / Pipecat]: runs the call
  - Bookings DB [Container: PostgreSQL]: stores appointments
  - Calendar [Software System, external]: Google Calendar
Relationships:
  - Customer → Voice Agent: speaks to, phone audio
  - Voice Agent → Bookings DB: writes bookings, SQL
  - Voice Agent → Calendar: checks availability, HTTPS
System name: Booking Line
```

The agent writes Structurizr DSL, validates it, exports Mermaid, applies the palette, runs the review checklist, and returns two blocks: the diagram and its legend. The design document embeds them as they are. VOX always draws L1 (context) first, then L2 (containers), and skips L2 when the system is a single container.

### 4. Explaining a change (either skill)

Every change that touches several modules gets a walkthrough document for the person reviewing it, and that walkthrough opens with one diagram of all the pieces touched and how they connect. `svg-diagram` when the point is the flow, `c4-diagram` when the point is the structure.

### 5. Blog posts and talks

`c4-diagram` for architecture posts, `svg-diagram` for anything explaining a process or an agent design. Agent graphs use Schema D.2: node shape tells the reader what kind of step it is before they read the label.

```
stacked box = a unit of work      circle  = a check every item passes
diamond     = a decision          bare icon = where work enters or leaves
```

## Habits that make the difference

- **Draft outside the project.** Diagrams go to `~/Downloads/` (or any scratch folder) first and only move into a site or document once they look right.
- **Look before you use it.** Open the SVG in a browser and check it in light and dark mode. A diagram that builds is not a diagram that reads.
- **Every arrow is labelled and every style is in the legend.** "Sends bookings to", never "uses".
- **No two-way arrows in C4.** Two arrows, one each way, each saying what it carries.
- **Small edits load the rules too.** Most broken diagrams come from a quick fix made from memory.
- **Three connection styles at most.** If you need more, the diagram is two diagrams.

## What's in the repo

```
skills/
  svg-diagram/
    SKILL.md                     the workflow and rules
    references/brand-setup.md    first-run brand capture (same file in both skills)
    references/schema-d.md       full visual grammar (D, D.1 sets, D.2 graphs)
    references/template.svg      starting point for a simple diagram
    references/example-icon-graph.svg   worked agent-graph example
    references/icons.svg         87 Lucide line icons (open in a browser to browse)
  c4-diagram/
    SKILL.md                     colour roles, templates, checklist, rendering contexts
    references/brand-setup.md    first-run brand capture
    references/c4-guidelines.md  the C4 method this skill enforces
agents/
  c4-diagram-agent.md            subagent that runs the C4 skill in isolation
```

## Make it yours

Colours come from your brand file (see First run), so there is nothing to edit in the skills themselves. The hex values in the skill files only document which role each colour plays. If you supplied a logo, `svg-diagram` can place it in the optional top-right slot.

## Credits

- Icons: [Lucide](https://lucide.dev), ISC licence (Feather-derived icons MIT). Notice in `icons.svg`.
- The C4 model: Simon Brown, [c4model.com](https://c4model.com).
- Schema D style after the diagrams in OpenAI's engineering post on low-latency voice AI.
- Schema D.2 graph grammar adapted from the "Graph Engineering" diagram set by @0xwhrrari.

## Licence

MIT, see `LICENSE`. Icons keep their own Lucide (ISC) and Feather (MIT) notices.
