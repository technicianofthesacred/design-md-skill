# design-md skill

**Author, extract, lint, and export [Google DESIGN.md](https://github.com/google-labs-code/design.md) design-token spec files** — the open format for describing a visual identity to coding agents.

One DESIGN.md file combines machine-readable design tokens (YAML front matter) with human-readable rationale (markdown body). Agents read it to match your project's style consistently: exact colors, typography, spacing, radii, and component recipes.

## What it does

- **Extract** — reverse-engineer a spec from a codebase that already has a style (CSS custom properties, Tailwind config, theme files). Real tokens, not invented ones.
- **Author** — write a new spec from a brand brief using the starter template.
- **Lint** — validate structure, token references, and WCAG contrast via `npx @google/design.md lint`.
- **Export** — to Tailwind v3/v4 or W3C DTCG JSON.

## Install

### Claude Code (recommended — auto-updates via marketplace)

```
/plugin marketplace add technicianofthesacred/design-md-skill
/plugin install design-md
```

### Any Agent Skills host (Codex, Cursor, Copilot, Gemini CLI, 50+ hosts)

```bash
npx skills add technicianofthesacred/design-md-skill -g
```

### Manual

```bash
# Claude Code
git clone https://github.com/technicianofthesacred/design-md-skill
cp -r design-md-skill/skills/design-md ~/.claude/skills/
```

## Usage

Just ask your agent:

- *"Create a DESIGN.md for this project"*
- *"Extract my design tokens into a spec"*
- *"Lint this DESIGN.md and fix the WCAG failures"*

The skill auto-triggers on its description. In Claude Code you can also use `/designmd`.

## Contents

```
skills/design-md/
├── SKILL.md              # the workflow
└── templates/starter.md  # starter spec template
```

## License

MIT — the skill itself. Generated DESIGN.md files carry whatever license your project uses.

## Credits

- Spec & CLI: [Google Labs](https://github.com/google-labs-code/design.md) (Apache-2.0), created for their Stitch design tool, open-sourced 2026-04-21.
- This skill was extracted and hardened from real-world use on a production dashboard's CSS token system.
