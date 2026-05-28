# scchotel

Astro project configured for:

- Astro-first implementation patterns
- daisyUI-first component styling with Tailwind support
- mandatory UI guidance from `Uncodixfy.md`
- shared AI-agent instructions through `AGENTS.md`

## Commands

- `npm run dev` starts the local Astro dev server
- `npm run dev:host` starts the dev server on the local network
- `npm run check` runs Astro type and template checks
- `npm run build` builds the site into `dist/`
- `npm run preview` serves the production build locally

## Agent Files

- `/Users/raymart/Herd/scchotel/AGENTS.md` is the main repository instruction file
- `/Users/raymart/Herd/scchotel/CLAUDE.md` mirrors the core rules for Claude-style agents
- `/Users/raymart/Herd/scchotel/.cursor/rules/astro-uncodixfy.mdc` applies Cursor rules inside source files
- `/Users/raymart/Herd/scchotel/.github/copilot-instructions.md` guides GitHub Copilot
- `/Users/raymart/Herd/scchotel/Uncodixfy.md` is required reading before UI work

## Project Conventions

- Prefer `.astro` components and minimal hydration
- Use daisyUI components and tokens before reaching for custom styling
- Use Tailwind utilities to support layout, spacing, and edge cases
- If daisyUI becomes a constraint, use Tailwind directly instead of forcing the component
- Verify Astro-specific decisions with the Astro docs MCP configured in `.vscode/mcp.json`
