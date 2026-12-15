---
name: design-stack
description: A step-by-step workflow for making or redesigning a website or app screen so it looks designed rather than generated. Chains a direction pass, a build pass, a token and lint pass, a motion pass, an optional signature figure, and a rendered check at real sizes. Use when asked to redesign, polish or "unslop" a landing page, portfolio, dashboard or app UI, or when several design skills are installed and you need one order of operations. Works with or without the companion skills; each step names a fallback.
license: MIT
---

# design-stack

One order of operations for UI work. Each step can call a companion skill if it is
installed (names in parentheses) and otherwise follows the short checklist given here.
Do the steps in order and stop to look at the rendered page between steps 3 and 4,
and again at the end.

## 0. Ground rules

- Read the existing project first: tokens, fonts, copy, what already works. Redesign
  keeps the product's facts, content and function; it replaces the look.
- Never change factual copy, numbers or claims without asking.
- Work on a branch. Publish only when the user says so.
- Keep the user's personal details (names, school, contacts) out of any public page
  unless they asked for them there.

## 1. Direction (companions: `unslop`, `impeccable`)

Write three lines before touching code: who visits and what they must do, one
adjective pair for the mood ("calm, technical"), and one thing the page will do that
a template would not. Pick one palette, one type pairing and one radius, then keep
them. If a companion offers a direction deal, take the first result instead of
choosing by taste.

Fallback checklist: one accent colour, two fonts at most, sentence-case labels,
no gradient text, no glow, no emoji as icons, no pulsing decorations.

## 2. Build or refine (companions: `hallmark` for new pages, `impeccable` or
`design-taste-frontend` for existing ones)

- New page: build from a layout, not from a blank file.
- Existing page: refine in place, do not restart.
- Hero: the product shown for real, one sentence, one action.
- One idea per screen; equal left and right edges; body text 16 px or larger.

## 3. Tokens and lint (companion: `hallmark` lint script)

- Move every colour, radius, shadow and spacing step into CSS variables on `:root`.
  No colour literals elsewhere.
- Add `overflow-x: clip` on `html` and `body`.
- Anything hidden at rest (reveal animations, menus) must be hidden only under a
  `.js` class set by an inline head script, so the page still reads without scripts.
- Run the lint script if one exists and fix FAILs. Record deliberate exceptions
  in the project README instead of silencing them (for example grammatical dashes
  in Russian or Kazakh).

Now render the page at 1360, 1250 and 375 px wide and look at it.

## 4. Motion (companions: `emil-design-eng`, `animate`, `choreograph`)

- Animate only what repeats rarely. Never animate keyboard-driven actions.
- Only `transform` and `opacity`. Ease-out for entrances, under 300 ms for UI.
- Press feedback `scale(0.97)`. Respect `prefers-reduced-motion` for everything.
- Stagger a hero in one sequence, not many separate animations.
- Pitfall: an animation with `fill-mode: both` leaves a transform on the element,
  which becomes the containing block for `position: fixed` children (a menu scrim
  collapses to height 0). Use `backwards`.
- Language or page switches: `@view-transition { navigation: auto }` with a plain
  fade as fallback, and keep the URL hash.

## 5. Signature figure (optional; companions: `hairline-create`, `hairline-adopt`)

If the hero needs one memorable object, draw a single line figure that answers the
pointer, in the page's own palette via CSS variables, and let it idle on a short
tour while visible. Skip on pages where the content already carries the hero.

## 6. Verify

- Render at desktop and mobile widths. Read the console: no errors.
- Check the menu opens and closes, the language or theme switch works, and
  reduced-motion removes the animation.
- Run type checks and the project linter.
- Fonts: if weights in CSS changed, update the font request to match.

## 7. Report

Say what changed, what was checked, what was not (real devices, native-speaker
review of translations), and what exceptions were left on purpose.

## Companion skills

This skill does not bundle or copy the others. Install them from their own sources
and keep their licences and credits. See the README for the list.
