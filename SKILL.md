---
name: unslopper
description: Removes the AI-generated look from a UI and proves it with before/after screenshots and a scorecard. Use when a screen looks vibecoded, generic, or templated, when the user says unslop, polish, redesign, or make it look designed, or before shipping any agent-built interface.
license: MIT
metadata:
  author: Awais Khan
  version: 1.0.0
---

# Unslopper

AI-built UI has a smell. Purple gradients, glowing cards, emoji labels,
everything centered, every radius a pill, copy that shouts. Users spot it in
one second and trust the product less.

Unslopper is a pass your agent runs on a screen it already built. It keeps
every feature and fixes the craft: spacing, color, type, copy, layout, and
motion, in that order. Then it proves the change with screenshots and a
scorecard instead of claiming it looks better.

## The rules that matter most

1. **Screenshot first.** Never judge a screen from code. Render it, look at
   it, then decide. If you cannot render it, say so plainly.
2. **Keep the colour, move it.** Slop is not colour, slop is colour spread
   over everything. Quiet chrome, rich content. One or two moments carry
   the colour and the detail; the rest stays calm so they can.
3. **One idea per screen.** If the headline could belong to any product, it
   belongs to none. Say what this does, for whom, in plain words.
4. **No fake proof.** No invented stats, testimonials, user counts, or
   ratings. Plausible demo data is fine, labelled as demo.
5. **Motion explains, never decorates.** No shake, no floating blobs, no
   pulsing badges. Entrances are a short fade and rise. Zooms ease.
   Feedback lands under 400ms.
6. **Prove it.** Before screenshot, after screenshot, scorecard. The user
   decides from evidence, not from your adjectives.

## Run it

### 1. Capture the before

Render the screen at the size real users see (desktop 1440 wide, phone
390 wide, or both). Save `before.png`. Note what a stranger would say in
three seconds.

### 2. Audit, one line each

Walk this list and write down every hit with where it lives:

- Hue gradients on surfaces, gradient text, coloured glows or shadows
- Emoji used as icons or decoration
- Uppercase tracked labels, hype copy, exclamation marks
- Everything centered, equal cards in a row, dead empty bands
- Pill radius on everything, nested radii that do not add up
- Random spacing values, misaligned labels, icons in no column
- Ten text colours, three font weights too many, italic emphasis
- Looping, bouncy, or shaky motion; hover that scales cards
- Placeholder data that means nothing (`123,456`, `[X]`, lorem)
- Badges nobody asked for (`New`, `Beta`, `PRO` with sparkles)

Full list with fixes: [references/checklist.md](references/checklist.md).

### 3. Pick a direction in five lines

Write these before touching code. Derive them from the product, never from
what is trending.

- **Product:** what it does and for whom, one plain sentence
- **Character:** two or three concrete words (`calm, exact, warm`).
  Banned: clean, modern, sleek, minimal, premium. They describe everything.
- **World:** the place or material the product belongs to. A barber booking
  page lives near chairs, mirrors, and price boards. That world picks the
  neutrals, the accent, and the visual.
- **Moment:** the one place colour and detail concentrate. A real product
  view, a price board, a chart with meaning, a photo from the world.
- **Signature:** one small detail only this product would have, used once
  or twice, never five times.

If the product already has a real brand (logo, colour, type), keep it and
build around it. A gradient logo is not a brand unless the user says so.

### 4. Fix in passes, in order

Finish a pass across the whole screen before starting the next. Spacing
first, because everything reads differently once the rhythm is right.

1. **Spacing.** 4px grid. Same thing, same size, same gap. Space inside a
   group smaller than space between groups. Kill one-off values.
2. **Colour.** One neutral ramp tinted toward the world. Three text roles:
   primary, secondary, muted. One accent in the chrome, used rarely.
   Colour lives in the moment. No hue gradients, glows, or blobs.
3. **Icons.** One set, one size, one stroke, colour of their text role.
   Emoji icons become line icons or disappear.
4. **Copy.** Headlines say the thing. Short labels. Sentence case. Numbers
   say what they compare to. No hype words, no exclamation marks.
5. **Type.** One family, at most one partner. Two weights. Hierarchy from
   size and colour, not from boldness. Tabular numbers.
6. **Layout.** Asymmetry over stacked-and-centered. One primary action.
   The first screen is composed as a whole, no dead band. Mobile stacks in
   reading order, nothing below 11px.
7. **Details.** Nested radius: inner equals outer minus padding. Quiet
   hairline borders. Counts as plain text, not glowing pills. Vary card
   sizes so the grid has rhythm.
8. **Visual.** Show the real product or a true scene from its world.
   Decorative filler goes. If you generate an image, it carries the colour
   and the chrome stays quiet over it.
9. **Motion.** One easing curve, a few durations. Colour and opacity
   transitions, named. A press is a tiny scale down. Nothing loops unless
   it is live data.

Exact values: [references/tokens.md](references/tokens.md).

### 5. Capture the after and score it

Render the same size, save `after.png`, and fill the scorecard in
[references/scorecard.md](references/scorecard.md). Score honestly, no
grade inflation: 9 means a designer would ship it, 5 means template.

Template check, last: swap the product name for a competitor's. If the
screen still fits, the direction is not pushed hard enough. Fix that
before reporting.

### 6. Report

- The five direction lines
- Before and after screenshots, side by side
- Scorecard, before and after
- What changed, a few lines per pass
- Anything you could not verify (no render, no real data, no device)

## Hard limits

- Do not rename the product or remove features. Craft changes, product stays.
- Do not swap one trend for another. Glass, grain, neon, and bento are not
  fixes, they are the next template.
- Do not invent claims. Unverifiable numbers get removed or flagged.
- A screen that is already designed gets at most three small refinements,
  with exact values, applied only if the user agrees. Never change a good
  screen just to look busy.

## Credit

Unslopper is an original skill by Awais Khan, inspired by the unslopping
idea popularised by Damir Sokolovsky (@heydamir). The text, examples, and
workflow here are written from scratch. MIT licensed, use it anywhere.
