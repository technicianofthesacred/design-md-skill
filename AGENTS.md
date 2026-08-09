# AGENTS.md

This repo hosts the `design-md` Agent Skill. The skill source of truth lives
at `skills/design-md/SKILL.md`; the starter template at
`skills/design-md/templates/starter.md`.

- The `.claude-plugin/` manifests (marketplace.json + plugin.json) point at
  `./` as the plugin source, so the skill is installable via
  `/plugin marketplace add technicianofthesacred/design-md-skill`.
- Keep SKILL.md platform-agnostic (linux/macos/windows) — no machine-specific
  paths. The Windows dot-free `designmd` CLI alias is documented in the skill
  for a reason.
- Version bumps: update `version` in `skills/design-md/SKILL.md` frontmatter,
  `.claude-plugin/plugin.json`, and `.claude-plugin/marketplace.json` together.
- Validate manifest JSON changes before pushing.
