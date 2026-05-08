# HyperFrames Fix Experience

## Goal

This project started as a single large `index.html` HyperFrames composition and was later modularized into reusable scene files under `compositions/`. The work exposed several failure modes that are easy to repeat when evolving a video project, especially when splitting a root composition into sub-compositions.

This document records the real bugs, root causes, fixes, and reusable rules from this repo so future edits stay safe.

## Final Working Shape

- Root composition: `index.html`
- Original backup source: `index.original.html.bak`
- Scene generator: `split_scenes.cjs`
- Generated scene modules: `compositions/scene-*.html`

The current stable approach is:

1. Keep one root `index.html`.
2. Preserve the pre-split source as `index.original.html.bak`.
3. Generate scene modules from the backup with `split_scenes.cjs`.
4. Keep root-level transitions in `index.html`.
5. Keep scene-local markup, CSS, and GSAP timeline code inside each child composition.

## Problems And Fixes

### 1. Broken HTML From Accidental Line Numbers

- Symptom: the composition could not parse correctly.
- Root cause: copied line-number prefixes were left inside `index.html`.
- Fix: remove the prefixed line-number text and restore valid HTML and script syntax.

### 2. Missing Root Duration

- Symptom: the root composition metadata was incomplete.
- Root cause: the main composition was missing `data-duration`.
- Fix: add `data-duration="90"` to the root composition container.

### 3. Text Rendering Too Dark Or Black

- Symptom: some text rendered black or too dim on the dark background.
- Root cause:
  - missing or inconsistent shared class styling
  - overly dark text colors and opacity values
  - a badge style was only applied inline to the first instance
- Fix:
  - define shared `.bd` styling globally
  - normalize the first badge to use the class instead of a one-off inline style
  - brighten global text colors such as `body`, `.lede`, `.gold`, and `.dim`

### 4. Afterimage / Ghosting Between Scenes

- Symptom: outgoing scenes visually lingered during transitions.
- Root cause: scene timing overlapped without a proper exit transition.
- Fix: add root-level blur/crossfade exit animation so each outgoing scene fades and blurs before the next one takes over.

### 5. Git Push Failed

- Symptom: push failed with repository lookup/auth problems.
- Root cause:
  - malformed HTTPS remote URL
  - likely repo existence or permission issue afterward
- Fix:
  - correct the remote format
  - switch `origin` to SSH
  - verify SSH authentication separately

### 6. Multiple Root Compositions After Split

- Symptom: HyperFrames detected more than one root composition.
- Root cause: the original file was left in a form that still looked like another root.
- Fix: keep only one active root as `index.html` and rename the old source to `index.original.html.bak`.

### 7. Reference Errors In Generated Scene Scripts

- Symptom: generated scene files threw `ReferenceError` values such as `Cover` or `Prologue`.
- Root cause: extracted timeline code accidentally kept human-readable labels that were not valid JavaScript.
- Fix: strip leading labels from extracted timeline blocks before generating child scripts.

### 8. Black Screen After Modularization

- Symptom: after the split, `npm run dev` showed an all-black result.
- Root cause:
  - child compositions did not carry their own style system
  - copied GSAP timestamps still used root absolute times instead of child-local times
- Fix:
  - inject scene-local CSS into every generated child composition
  - convert root timeline positions into scene-local offsets by subtracting each scene start time
  - give each child a stable scoped root id such as `scene-2`

### 9. Wrong Sub-Composition Structure Experiment

- Symptom: an intermediate fix attempt still rendered nothing.
- Root cause: child compositions were briefly rewritten as plain HTML pages instead of template-wrapped sub-compositions.
- Fix: restore the correct HyperFrames sub-composition format using:
  - `<template id="scene-x-template">`
  - inner element with `data-composition-id="scene-x"`

### 10. Overflow Warnings During Inspect

- Symptom: inspect reported layout overflow after splitting.
- Root cause: the parent scene container intentionally hosted large positioned child compositions.
- Fix: mark the parent scene mount area with `data-layout-allow-overflow` where the overflow is expected and controlled.

## Safe Modularization Rules

When splitting a large HyperFrames composition into reusable child scenes:

1. Keep one root composition only.
2. Preserve the original file as a backup source before generating children.
3. Generate child scenes into `compositions/`.
4. Keep child scenes as template-wrapped sub-compositions, not standalone pages.
5. Give every child its own root id and scoped CSS.
6. Do not assume root CSS automatically applies inside child compositions.
7. Convert root timeline timestamps into child-local timestamps.
8. Strip labels and comments that are not valid JavaScript before embedding timeline code.
9. Keep ambient or cross-scene transitions in the root timeline unless they are intentionally scene-local.
10. Re-run generation from the backup source instead of hand-editing dozens of child files when the split logic changes.

## Validation Workflow

After any HTML or composition change:

```bash
npm run check
```

Review:

- lint errors
- validation errors
- inspect warnings
- contrast issues
- overflow warnings that might be intentional vs accidental

If the preview still looks wrong:

1. start a fresh `npm run dev`
2. verify you are opening the current port, not an older stale preview
3. inspect the generated child composition structure
4. check whether child CSS is self-contained
5. confirm child timeline times are local, not copied directly from the root

## Generator Responsibilities

`split_scenes.cjs` now carries the critical modularization logic. It should continue to own:

- extracting scene data from `index.original.html.bak`
- extracting timeline blocks
- stripping invalid labels
- localizing GSAP timestamps
- injecting scene-local CSS
- generating template-wrapped child compositions

If modularization breaks again, this file is the first place to inspect.

## Anti-Patterns To Avoid

- editing generated child scenes manually when the real bug is in the generator
- leaving more than one root composition in the repo
- assuming child compositions inherit the full root stylesheet
- copying GSAP timing values into child scenes without offset conversion
- converting child templates into standalone HTML pages
- trusting an old preview port after restarting dev tools

## Reusable Checklist

Before handoff, confirm all of the following:

- root composition is unique
- backup source still exists
- generated child scenes use templates
- every child has scene-local CSS
- every child timeline is paused and registered on `window.__timelines`
- child animation times are scene-local
- `data-composition-src` paths are valid
- `npm run check` passes without errors
- any remaining warnings are understood and intentional

## Future Improvements

- extract shared scene style tokens into generator constants for easier theme changes
- encode scene metadata in a machine-readable structure instead of parsing from raw HTML
- add a small verification script that checks generated files for template wrappers, scoped ids, and local timeline offsets
- add a repeatable render smoke test after successful `npm run check`
