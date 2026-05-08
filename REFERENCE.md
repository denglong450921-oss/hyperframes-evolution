# HyperFrames Evolution Reference

## Proven failure patterns

### Black or blank preview after splitting

Check in this order:

1. child compositions still use `<template id="scene-x-template">`
2. child root element still has `data-composition-id="scene-x"`
3. child files include scene-local CSS
4. child GSAP timings are local to the scene, not copied directly from the root
5. the mounted `data-composition-src` paths are correct
6. the current preview port is fresh

### Multiple root compositions

Common cause:

- the original file was kept in a form that HyperFrames still detects as another root

Repair:

1. keep only one active root such as `index.html`
2. rename backup sources so they are clearly archival, for example `index.original.html.bak`

### Reference errors in generated scripts

Common cause:

- timeline extraction accidentally preserves labels or comments that are not valid JavaScript

Repair:

1. clean extracted JS before writing child files
2. strip leading labels such as `Cover`, `Prologue`, or divider titles

## Safe scene split rules

When generating reusable scene modules:

1. keep the original source as a backup input
2. generate child files into `compositions/`
3. scope CSS to the child root id
4. localize timeline offsets with `childTime = rootTime - sceneStart`
5. keep root-only transitions in the root composition
6. re-run generation when the split logic changes

## Source-of-truth rule

If a defect appears across many scene files, first inspect:

- generator script
- backup source file
- root composition mount data

Do not hand-edit 25 generated files unless the problem is intentionally one-off.

## Validation rule

Always run:

```bash
npm run check
```

Review:

- lint errors
- validation errors
- inspect warnings
- contrast warnings
- intentional overflow markers

## Repo-specific notes

In this repo, the most important files for future evolution are:

- `index.html`
- `index.original.html.bak`
- `split_scenes.cjs`
- `compositions/scene-*.html`
- `FIX_EXPERIENCE.md`

Start there before making structural changes.
