# AGENTS.md

## What this repo is

- Single-page Astro invitation. The live entrypoint is `src/pages/index.astro`, which renders `src/components/scenes/SceneOne.astro` inside `src/layouts/BaseLayout.astro`.
- Scene 1 is the product. Do not assume a larger app architecture.

## Commands that are actually useful

- Install deps: `bun install`
- Dev server: `bun run dev`
- Production check: `bun run build`
- Local preview of built output: `bun run preview`

## Verification reality

- There is no test, lint, or typecheck script configured. The only verified project-level check is `bun run build`.

## Asset rules

- `assets/` is protected source-of-truth art. Never move, rename, delete, recompress, or overwrite anything there.
- The page currently serves scene assets from `public/assets/layers/image-1/`.
- If art changes, keep `assets/` untouched and update only the served copies or the scene wiring.

## Scene wiring

- Scene composition is in `src/components/scenes/SceneOne.astro`.
- Global Tailwind imports live in `src/styles/global.css`.
- Scene-specific layout and motion live in `src/styles/scene-one.css`.
- Animation is CSS-only now: `tailwind-animations` is imported globally, and SceneOne uses explicit classes like `animate-scene-forest`, `animate-scene-totoro`, etc. Do not reintroduce JS animation bootstrap unless there is a real need.

## Repo-specific conventions

- Mobile-first fidelity matters more than desktop embellishment; validate scene changes against the phone-sized composition first.
- Every scene must fit inside the viewport height; treat `100dvh` as the maximum visible scene height.
- Desktop can add breathing room, width, radius, or framing, but must not change the scene composition model.
- Reuse the scene design-system primitives: `ds-page-main`, `ds-scene-shell`, `ds-scene-frame`, and `ds-scene-canvas`.
- Preserve scene aspect ratio through `--scene-aspect-width` and `--scene-aspect-height` instead of ad-hoc sizing math in components.
- Put reusable layout rules and tokens in `src/styles/global.css`; keep scene-specific layering and motion in the scene stylesheet.
- Keep motion atmospheric and obvious enough to notice, but use transform/opacity-based animation only.
- Default artifact language is English for code, filenames, commit messages, and technical docs unless the user asks otherwise.

## Keep / remove boundaries

- Keep tooling/process dirs unless explicitly asked: `openspec/`, `artifacts/`, `engram/`, `.atl/`, `.pi/`, `.pi-lens/`.
- Runtime/source dirs that matter: `src/`, `public/`, `assets/`.

## Scene design system reference

- Canonical guide: `docs/scene-design-system.md`.
- Use it as the source of truth for scene layout primitives, tokens, and future scene structure.

## Project skill

- For layered art, scene composition, or asset-handling decisions, read `skills/layered-scene-imaging/SKILL.md` first.
