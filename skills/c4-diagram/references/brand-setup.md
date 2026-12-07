# Brand Setup

Both diagram skills draw in the user's brand colours, never in a default palette. The colours live in one brand file, shared by `svg-diagram` and `c4-diagram`, and are set up once from the user's own branding collateral.

## Where the brand file lives

Look in this order and use the first one found:

1. `.claude/diagram-brand.md` in the current project (a project-specific brand, such as a client's)
2. `~/.claude/diagram-brand.md` (the user's own brand, used everywhere else)

## Every run

1. Read the brand file before drawing anything.
2. Use its values for every colour in the diagram. The hex values written in `SKILL.md`, `schema-d.md` and the templates only explain which role each colour plays; the brand file replaces all of them.
3. If the file exists but has no section for this skill, derive that section from the brand colours already in the file (steps 3 to 5 below), append it, and carry on. Do not ask for collateral again.

## First run: no brand file found

Stop before drawing. Do not fall back to the default palette.

### 1. Ask for collateral

Ask the user for a sample of their branding collateral with their brand colours on it. Any of these works:

- a brand or style guide (PDF or image)
- their logo file
- a screenshot of their website, a slide, a business card or a social post
- their website address

Ask whether this brand is theirs (save to `~/.claude/`) or a client's for this project only (save to the project's `.claude/`).

Draw nothing until they provide it. Use the default palette only if they explicitly say so, and then still write a brand file recording that choice.

### 2. Extract the colours

- **Style guide or website:** take the exact hex values it states. For a website, read the page and its CSS (custom properties such as `--primary`, button and link colours, heading colours).
- **Image or logo:** if Python with Pillow is available, sample the dominant colours from the file; otherwise read them off the image. Treat hex values read off an image as approximate.
- Note the brand typeface if one is named; diagrams keep a monospace fallback.
- Note a logo file if one was supplied, for the optional brand mark.

### 3. Confirm with the user

Show the palette in one short message: each colour's hex value and the role you plan to give it. Ask the user to confirm or correct it. This is the only question in setup; after it, write the file.

### 4. Map brand colours to diagram roles

| Role | Pick |
|---|---|
| Ink (light mode) | The brand's darkest neutral; near-black if the brand has none |
| Ink (dark mode) | The brand's lightest neutral; near-white if the brand has none |
| Secondary ink | Ink lightened towards the background, about 60–70% strength |
| Accent | The brand's primary colour (the one on its buttons and links) |
| Accent, secondary | A darker or lighter shade of the accent |
| Person tint | A second brand colour at 15–25% opacity |
| External tint | A third brand colour at 12–20% opacity |
| C4 primary focus | The brand's primary colour, full strength |
| C4 infrastructure and data | The brand's second colour, full strength |
| C4 external system | The brand's third colour, full strength |
| C4 neutral and deprecated | White and a light grey |
| C4 boundary tints | Each of the three above, lightened to a pale tint |

A brand with fewer than three colours: build the missing ones as clearly different shades of the colours it has, and say so in step 3.

### 5. Check contrast

- Ink on the page background: at least 7:1 (white page in light mode, about `#1a1a1a` in dark mode).
- Text on every C4 fill: at least 4.5:1. Choose black or white text per fill to meet it.
- Accent on both page backgrounds: at least 3:1, so arrows stay visible.

Adjust shades until each check passes, and record the text colour chosen for each fill.

### 6. Write the brand file

```markdown
# Diagram brand

Source: <what the user supplied>, <date>
Scope: <the user's own brand | client: name>

## Brand colours (as supplied)
- <name>: #xxxxxx
- ...
- Typeface: <name, or none named>
- Logo: <path, or none>

## svg-diagram
| Token | Light | Dark |
|---|---|---|
| --stroke | #xxxxxx | #xxxxxx |
| --stroke-light | #xxxxxx | #xxxxxx |
| --accent | #xxxxxx | #xxxxxx |
| --accent-dark | #xxxxxx | #xxxxxx |
| .tint-person | rgba(...) | |
| .tint-ext | rgba(...) | |

## c4-diagram
| Role | Fill | Text | Boundary tint |
|---|---|---|---|
| Primary focus | #xxxxxx | #000000 | #xxxxxx |
| Infrastructure / data | #xxxxxx | #000000 | #xxxxxx |
| External system | #xxxxxx | #ffffff | #xxxxxx |
| Neutral | #ffffff | #000000 | #f5f5f5 |
| Deprecated | #f5f5f5 | #888888 | |
| Lines and borders | #xxxxxx | | |
```

Tell the user where the file is, that every diagram from now on uses it, and that editing or deleting it changes or resets the brand. Then draw the diagram they asked for.
