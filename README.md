# Unslopper

Your AI agent built the UI. It works. It also looks like every other
AI-built UI on the internet: purple gradient, glowing pill cards, emoji
labels, copy that shouts.

Unslopper is a skill that teaches your agent to fix that, then prove it
with before/after screenshots and an honest scorecard.

## Add it to your agent

Paste this into Claude Code, Codex, Cursor, or any coding agent:

```text
Add this skill to your skills: https://github.com/awaiskhan64bit/unslopper
Read its SKILL.md and references, save it where you keep skills,
then use it whenever a screen looks AI-generated or I say unslop.
```

That is the whole install. No package, no API key, no build step.

Then say things like:

```text
Unslop this page. Screenshot before and after.
```

```text
This dashboard looks vibecoded. Run unslopper on it and show me the scorecard.
```

## Before and after

Same barber booking page, same features. Left is what agents ship by
default. Right is after one Unslopper pass.

| Before | After |
| --- | --- |
| ![Before: gradient slop](assets/before.png) | ![After: designed](assets/after.png) |

What changed: gradient and glow gone, colour moved into one price-board
moment, headline says the actual thing, fake `10,000+ customers` removed,
emoji icons removed, one primary action, prices you can read.

The example files are in [examples/](examples/), plain HTML, open them in
a browser.

## How it works

1. **Screenshot first.** The agent renders the screen and looks at it.
   No judging from code.
2. **Audit.** One line per slop sign, with where it lives.
   [Checklist](references/checklist.md)
3. **Direction in five lines.** Product, character, world, moment,
   signature. Derived from the product, not from trends.
4. **Nine passes, in order.** Spacing, colour, icons, copy, type, layout,
   details, visual, motion. [Tokens](references/tokens.md)
5. **Prove it.** After screenshot plus a scorecard with no grade
   inflation. [Scorecard](references/scorecard.md)

Rules the skill enforces:

- Keep the colour, move it. Quiet chrome, rich content.
- No fake stats, testimonials, or ratings. Demo data is labelled.
- Motion explains, never decorates. No shake, no pulsing badges.
- Features stay. Craft changes. A good screen is left alone.

## What's in here

```text
SKILL.md                  the skill your agent reads
references/checklist.md   every slop sign and its fix
references/tokens.md      spacing, radius, type, colour, motion values
references/scorecard.md   honest before/after scoring
examples/before.html      the slop version
examples/after.html       the unslopped version
assets/                   screenshots used above
```

## Credit and licence

Unslopper is an original skill by [Awais Khan](https://github.com/awaiskhan64bit),
inspired by the unslopping idea popularised by Damir Sokolovsky
(@heydamir). All text and examples here are written from scratch.

MIT licensed. Use it, fork it, ship better-looking UI.
