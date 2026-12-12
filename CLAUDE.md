# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

**Content-only** repo for *Copilot Workshops*: lesson Markdown plus an Astro + Starlight site that publishes it to <https://github-samples.github.io/copilot-workshops/>.

The demo app learners build (Tailspin Toys) lives in **github-samples/tailspin-toys** — never add app code (SSR endpoints, Drizzle data layer, UI components, Tailwind, Vitest/Playwright tests) here.

Detailed guidance already exists — read it instead of duplicating it:

- `AUTHORING.md` — recipes for adding/editing lessons, images, landing pages, series.
- `.github/copilot-instructions.md` — repo rules (applies to Claude too).
- `.github/instructions/*.instructions.md` — per-file-type conventions (Markdown, accessibility, Astro).
- `.github/skills/*/SKILL.md` — reusable procedures (build/verify, content alignment, localization, Playwright validation).

## Layout

- `docs/` — **edit here.** Plain Markdown, source of truth.
  - `cli/`, `vscode/`, `cloud/`, `app/` — per-harness lessons, `N-name.md`, starting at `0-prerequisites.md`.
  - `es-es/`, `ja-jp/`, `ko-kr/`, `pt-br/`, `zh-cn/` — translations mirroring English paths.
  - `_images/` — shared images (underscore dirs are excluded from routing).
- `website/` — Astro + Starlight publisher (`src/content.config.ts` loads `../docs`).
  - `astro.config.mjs` — base path, locales, **manually maintained sidebar**.

## Commands

```bash
cd website && npm install
npm run dev          # http://localhost:4321/copilot-workshops/
npm run check:all    # astro check + tsgo
npm run build
```

Full verification (what CI runs: check:all, build, offline lychee link check):

```bash
bash .github/skills/build-and-verify-docs/scripts/verify.sh
```

Requires `lychee` on PATH; ask before installing missing tools.

## Key conventions

- Frontmatter `title:` is required; **no body H1**.
- Folder landing pages are `README.md` with a `slug:` matching the folder path (`docs/README.md` → `slug: index`; locales use `slug: <locale>/...`).
- New lessons must be added to the sidebar in `website/astro.config.mjs`.
- Use **reference-style links** for internal pages (`[x][ref]`, refs at page bottom, `../N-name/` routes); full URLs for external docs and `tailspin-toys`.
- Callouts: GitHub admonition syntax (`> [!NOTE]`), never Starlight `:::` directives.
- Images: lowercase-hyphen names, always alt text, paths relative to the source file.
- Prose duplicated across harnesses is copied inline — when editing it, update all copies (see `check-content-alignment` skill) and mirror structural changes in translations.
- Lesson flow: intro/objectives → `## Scenario` → guided steps → verification → summary/next steps.

## Workflow

- Run the verification script before committing; don't commit on failure.
- After renames or structural changes, sweep `README.md`, `AUTHORING.md`, and `.github/copilot-instructions.md` for stale references.
- Conventional commit prefixes (`docs:`, `chore:`, `fix:`, `ci:`, `feat:`).
- Don't create summary Markdown files at the end of a task; don't add parallel docs tooling (e.g. mkdocs).
