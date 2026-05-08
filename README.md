# hyperframes-evolution

`hyperframes-evolution` is a reusable agent skill for repairing, modularizing, and hardening HyperFrames video projects.

It was extracted from real work on a production-style HyperFrames repo, including:

- splitting a large root composition into reusable child scenes
- fixing black-screen rendering after modularization
- restoring correct sub-composition structure
- localizing GSAP timing for child compositions
- preserving a validation workflow with `npm run check`

## Files

- `SKILL.md` — the skill definition and workflow
- `REFERENCE.md` — troubleshooting rules and safe modularization guidance
- `FIX_EXPERIENCE.md` — the case-study writeup that informed the skill

## Intended Use

Use this skill when you need to:

- split a large HyperFrames composition into scene modules
- fix blank or black previews after a refactor
- repair broken sub-composition rendering
- improve video-project reuse and maintainability

## Install

Copy or symlink this folder into your agent skill directory, or deploy it through your own skill management workflow.

Common locations include:

- `~/.agents/skills/hyperframes-evolution`
- `~/.trae/skills/hyperframes-evolution`
- `~/.claude/skills/hyperframes-evolution`
- `~/.hermes/skills/hyperframes-evolution`

## Origin

This skill was derived from the debugging and modularization work documented in `FIX_EXPERIENCE.md`, rather than from a generic template.
