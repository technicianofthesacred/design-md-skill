---
name: design-md
description: Author, extract, lint, and export Google DESIGN.md design-token spec files. Use when the user asks for a DESIGN.md file, a design-system spec for agents, extracting tokens from a codebase with an existing style, or WCAG contrast validation of a palette.
version: 1.0.0
author: Adrian Rasmussen
license: MIT
platforms: [linux, macos, windows]
---

# DESIGN.md Skill

DESIGN.md is Google's open spec (Apache-2.0, `google-labs-code/design.md`) for
describing a visual identity to coding agents. One file combines:

- **YAML front matter** — machine-readable design tokens (normative values)
- **Markdown body** — human-readable rationale in canonical sections

Tokens give exact values. Prose tells agents *why* those values exist and how
to apply them. The CLI (`npx @google/design.md`) lints structure + WCAG
contrast, diffs versions, and exports to Tailwind or W3C DTCG JSON.

## Decision: extract vs author

- **Existing codebase with a style** (CSS vars, Tailwind config, theme files)
  → **extract** real tokens from source files, don't invent them. Read the
  `:root` block / config first.
- **From scratch or a pasted style guide** → **author** from the brand brief.

## Workflow: extract from an existing codebase

1. Find the token source of truth:
   - CSS custom properties: the `:root` block (grep `--var:` definitions)
   - Tailwind: `tailwind.config.*` theme section
   - Or global stylesheet / theme / component files
2. Map tokens to the spec shape: `colors`, `typography`, `rounded`, `spacing`.
   Preserve the codebase's actual names/values — don't rename or "improve".
3. Capture component recipes from actual usage (buttons, cards, inputs):
   `backgroundColor`, `textColor`, `rounded`, `padding` — using `{path.to.token}`
   references, never literal hex.
4. Write `DESIGN.md` at the project root.
5. Lint it (see below); fix broken refs and WCAG failures.
6. If the project uses Tailwind, also write the export
   (`tailwind.theme.json` or `theme.css`).

## Workflow: authoring a new DESIGN.md

1. Ask (or infer) the brand tone, accent color, typography direction.
2. Write `DESIGN.md` with `name:` and `colors:` always; other sections
   optional but encouraged. Starter template: `templates/starter.md`.
3. Use token references (`{colors.primary}`) in `components:` — keep the
   palette single-source.
4. Lint it; fix any broken references or WCAG failures before returning.

## Canonical section order (body)

1. Overview (alias: Brand & Style)
2. Colors
3. Typography
4. Layout (alias: Layout & Spacing)
5. Elevation & Depth (alias: Elevation)
6. Shapes
7. Components
8. Do's and Don'ts

The linter warns on out-of-order sections and duplicate headings — fix both.

## Token types

| Type | Format | Example |
|------|--------|---------|
| Color | any CSS color | `"#1A1C1E"`, `"oklch(62% 0.18 250)"` |
| Dimension | number + unit | `48px`, `"-0.02em"` |
| Token reference | `{path.to.token}` | `{colors.primary}` |
| Typography | object: `fontFamily`, `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing` | see template |

Component property whitelist: `backgroundColor`, `textColor`, `typography`,
`rounded`, `padding`, `size`, `height`, `width`. Variants (hover, active,
pressed) are **separate sibling entries** (`button-primary-hover`), never nested.

## Lint / diff / export

```bash
# Validate structure + token references + WCAG contrast
npx -y @google/design.md lint DESIGN.md

# Compare two versions, fail on regression (exit 1 = regression)
npx -y @google/design.md diff DESIGN.md DESIGN-v2.md

# Export to Tailwind v3 theme JSON
npx -y @google/design.md export --format json-tailwind DESIGN.md > tailwind.theme.json

# Export to Tailwind v4 CSS @theme block
npx -y @google/design.md export --format css-tailwind DESIGN.md > theme.css

# Export to W3C DTCG JSON
npx -y @google/design.md export --format dtcg DESIGN.md > tokens.json
```

`lint` exits 1 on errors (warnings alone exit 0). `export` exits 0 even with
lint findings — run `lint` separately to gate. Output is JSON; parse it to
report findings structurally.

On Windows, the `design.md` bin name can collide with the `.md` file
association (silent no-op or the file opens in an editor). Use the dot-free
alias: `npx -y -p @google/design.md designmd lint DESIGN.md`. **Better on any
machine you use offline: install globally once** — `npm install -g
@google/design.md` — then call `designmd` directly with no network at all
(verified 2026-08-09: npx itself hangs on Windows WSL hosts under contention;
the global bin works instantly and fully offline).

## Pitfalls

- **Hex colors must be quoted strings** — YAML chokes on `#` otherwise.
- **Negative dimensions need quotes too** — `letterSpacing: "-0.02em"`.
- **Don't nest component variants** — `button-primary.hover` is wrong.
- **Token references resolve by dotted path** — `{colors.primary}` works,
  `{primary}` does not.
- **Typography sub-property typos are silently dropped** — double-check
  `fontFamily`/`fontSize`/`fontWeight`/`lineHeight`/`letterSpacing` spellings.
- **Section order matters** even though the linter only warns.
- **`version: alpha`** is the current spec version (CLI 0.3.x) — watch for
  breaking changes.
- Report WCAG contrast findings explicitly — they're the most load-bearing
  reason to use the CLI.

## Spec source of truth

- Repo: https://github.com/google-labs-code/design.md (Apache-2.0)
- CLI: `@google/design.md` on npm
- Origin: Google Labs' Stitch design tool; spec open-sourced 2026-04-21
