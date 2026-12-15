# design-stack

A Claude Code skill: one order of operations for making a site or app screen look
designed instead of generated. Direction, build, tokens and lint, motion, an
optional signature figure, and a rendered check.

It is a workflow. It does not copy the skills it refers to. Each step names a
companion skill and also gives a short fallback checklist, so it works alone.

## Install

Copy the `design-stack` folder into your skills folder:

- Windows: `%USERPROFILE%\.claude\skills\design-stack`
- macOS or Linux: `~/.claude/skills/design-stack`

Then ask Claude to "redesign this page with design-stack".

## Companion skills (optional, install separately from their own sources)

| Step | Skill | Author or source |
|---|---|---|
| Direction, polish | `unslop` | Damir Sokolovsky (CC BY 4.0) |
| Build new page, lint | `hallmark` | Nutlope (MIT) |
| Refine existing UI | `impeccable` | its own repository (Apache 2.0) |
| Motion | `emil-design-eng` | based on Emil Kowalski's design-engineering writing |
| Signature figure | `hairline-create`, `hairline-adopt` | lucasmarkes/hairline |
| Component library | `astryx` | Astryx design system |

Credits belong to those authors. Check each skill's own licence before reuse.

## Licence

MIT, see `LICENSE`. This covers only the text in this repository.
