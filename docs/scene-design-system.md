# Scene Design System

## Core rule

Every scene is designed **mobile-first** and must fit inside the viewport height.

- Base target: phone composition first.
- Maximum visual height: `100dvh`.
- Desktop only adds breathing room, never changes the scene logic.

## Layout primitives

### `ds-page-main`

Full-page wrapper for invitation screens.

### `ds-scene-shell`

Centers the scene and owns page paddings.

### `ds-scene-frame`

Constrains the scene width and guarantees the frame never exceeds the viewport height. Base component: `src/components/scenes/SceneFrame.astro`.

### `ds-scene-canvas`

Actual scene surface. Base component: `src/components/scenes/SceneCanvas.astro`.

### `ds-scene-atmosphere`

Reusable atmospheric layer for premium scenes. Base component: `src/components/scenes/SceneAtmosphere.astro`.

Available children:

- `ds-scene-atmosphere__halo`
- `ds-scene-atmosphere__mist`
- `ds-scene-atmosphere__veil`
- `ds-scene-atmosphere__grain`

Use scene-local CSS variables to retint the atmosphere without rewriting the full pattern.

Example:

```astro
---
import SceneAtmosphere from '../components/scenes/SceneAtmosphere.astro'
---

<SceneAtmosphere class="scene-atmosphere" />
```

Example:

```astro
---
import SceneFrame from '../components/scenes/SceneFrame.astro'
import SceneCanvas from '../components/scenes/SceneCanvas.astro'
---

<SceneFrame>
  <SceneCanvas aspectWidth={783} aspectHeight={1280}>
    <!-- scene content -->
  </SceneCanvas>
</SceneFrame>
```

## Tokens

Defined in `src/styles/global.css`:

- `--ds-scene-max-width`
- `--ds-scene-max-width-wide`
- `--ds-page-gutter`
- `--ds-page-vertical-pad`
- `--ds-scene-radius`
- `--ds-scene-shadow`
- `--ds-color-page`
- `--ds-color-scene-top`
- `--ds-color-scene-bottom`

Use tokens first. Avoid hardcoded viewport math inside scene components.

## Scene structure

Recommended order inside each scene component:

1. `section.ds-scene-shell`
2. `div.ds-scene-frame`
3. `div.ds-scene-canvas`
4. optional `ds-scene-atmosphere`
5. scene-specific layer/content stack

## Rules for future scenes

1. Compose for mobile first.
2. Keep the scene inside `100dvh`.
3. Preserve aspect ratio with `--scene-aspect-width` and `--scene-aspect-height`.
4. Put reusable layout decisions in `global.css`.
5. Reuse `ds-scene-atmosphere` when a scene needs premium depth or glow.
6. Keep scene-specific animation and layering in the scene stylesheet.
7. Prefer transform/opacity animation only.
8. Desktop can add padding, radius, and width — not a different composition model.

## Current reference

- Layout base: `src/layouts/BaseLayout.astro`
- Page entry: `src/pages/index.astro`
- Design tokens and primitives: `src/styles/global.css`
- Scene implementation: `src/components/scenes/SceneOne.astro`
- Scene-specific styling: `src/styles/scene-one.css`
