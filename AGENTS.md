# AGENTS.md

This repository is an Astro project. Every coding agent working here must follow these rules.

## Required Reading

1. Read `/Users/raymart/Herd/scchotel/Uncodixfy.md` before making any layout, component, or styling decision.
2. Treat `Uncodixfy.md` as the source of truth for UI direction. If a design idea conflicts with it, do not implement that idea.
3. Use the Astro docs MCP already configured in `/Users/raymart/Herd/scchotel/.vscode/mcp.json` when Astro behavior or best practice is unclear. Do not guess on framework details that can be verified.

## Astro Rules

- Prefer `.astro` components by default.
- Add client-side JavaScript only when there is a real interaction requirement.
- Hydrate the smallest possible island. Avoid `client:*` directives unless interactivity is necessary.
- Keep data fetching and transformation in Astro frontmatter or server-side modules when possible.
- Use typed props and explicit interfaces for component contracts.
- Prefer semantic HTML and accessible markup first, then styling.
- Favor Astro's built-in patterns over framework carryovers. Do not recreate SPA habits without a reason.
- Use optimized local assets and Astro image handling when working with images.
- Keep components small, composable, and file-based. Avoid giant page files with mixed concerns.

## Styling Rules

- daisyUI is the first choice for UI primitives and tokens.
- Use Tailwind utilities to compose layout and spacing around daisyUI components.
- Use pure Tailwind or custom CSS only when daisyUI cannot express the design cleanly or creates a constraint.
- Reuse theme tokens instead of ad hoc colors, spacing, or radii.
- Keep radii restrained, shadows subtle, and hierarchy clear.

## UI Direction

- Do not generate default AI-looking UI.
- Avoid hero-dashboard hybrids, eyebrow labels, floating glass panels, oversized rounding, fake metrics, decorative copy, and overdesigned empty states.
- Prefer calm, functional layouts with clear information hierarchy.
- Reuse project colors first. If none exist, choose a restrained palette instead of inventing flashy combinations.
- No headline ornamentation, no gratuitous badges, no pill-heavy components, and no decorative gradients unless the product explicitly calls for them.

## Delivery Rules

- After meaningful changes, run `npm run check` and `npm run build`.
- Do not leave partial styling systems behind. New UI should clearly follow the Astro + daisyUI + Uncodixfy contract.
- When adding guidance for another tool, keep this file as the shared source of truth and reference it instead of duplicating long instructions.
