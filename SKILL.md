---
name: hyperframes-evolution
description: Evolves, repairs, modularizes, and hardens HyperFrames video projects using repo-backed troubleshooting rules. Use when a user asks to split a large HyperFrames composition, modularize scenes, fix black screens, repair sub-composition rendering, improve video reusability, or stabilize a HyperFrames refactor.
---

# HyperFrames Evolution

## Quick start

Use this skill when editing a HyperFrames video project that is being refactored, split into scene modules, or debugged after structural changes.

Core outputs:

- a safe plan for the refactor or repair
- minimal code changes in the right source of truth
- validation with `npm run check`
- a short handoff that explains root cause, fix, and residual risks

## Workflow

1. Read project instructions first:
   - `AGENTS.md`
   - `CLAUDE.md`
2. Identify the current source of truth:
   - active root composition such as `index.html`
   - preserved pre-split source such as `index.original.html.bak`
   - generator scripts such as `split_scenes.cjs`
3. Classify the request:
   - repair visual bug
   - modularize scenes
   - debug black screen
   - improve reuse workflow
4. Prefer fixing the generator over mass-editing generated child files when the same issue affects many scenes.
5. Preserve HyperFrames structure:
   - one root composition
   - child scenes in `compositions/`
   - sub-compositions remain template-wrapped
   - paused GSAP timelines registered on `window.__timelines`
6. When splitting scenes:
   - keep a backup of the original source
   - give each child a stable root id
   - inject scene-local CSS
   - convert root timeline times into child-local times
   - strip invalid labels from extracted JS
7. After edits, run `npm run check` and inspect errors, warnings, overflow, and contrast findings.

## Decision rules

- If child scenes render black or blank, check scene-local CSS and child-local timeline offsets first.
- If HyperFrames reports multiple roots, keep only one active root composition and rename backups so they are not treated as roots.
- If generated files all share the same defect, repair the generator and regenerate.
- If preview output conflicts with expected code, verify the current dev server port before assuming the fix failed.

## Deliverables

Return:

- what changed
- why it was broken
- how it was verified
- what to watch next

## Reference

See [REFERENCE.md](REFERENCE.md) for failure patterns, modularization rules, and the repo-tested checklist.
