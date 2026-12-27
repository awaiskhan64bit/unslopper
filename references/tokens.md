# Tokens

Starting values, not a uniform. The direction picks the tint and accent;
these keep the rhythm honest.

## Spacing

4px grid. Steps: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96.

- Card padding 20 to 24, panel padding 24 to 32, page edge 24 to 32
- Nav rows 32 to 36 tall, 2 to 4 between
- Section label: 24 above, 8 below
- Icon to label gap 8 or 10, fixed everywhere

## Radius

- Controls 8 to 10, cards 12 to 16, panels 14 to 20
- Inner radius = outer radius minus padding, never under 4
- Pill only for tags and toggles that are truly pill-shaped

## Type

Sizes: 12, 13, 14, 16, 20, 24, 32, 40, 56. Weights 400 and 500, 600
rarely. Line height 1.5 body, 1.1 to 1.2 display. Tight tracking only on
large display text. Numbers tabular.

Good defaults by character:

- Exact, technical: Inter or Geist, plus a mono for figures
- Warm, editorial: a serif display with a humanist sans body
- Playful, loud: a heavy grotesque, used big and sparingly

## Colour ramps

Pick one ramp, tint it toward the world. Background, surface, border, and
text all come from it.

| Role | Graphite | Warm | Ink |
| --- | --- | --- | --- |
| Background | #101012 | #141110 | #0d1117 |
| Surface | #17181b | #1c1815 | #141a22 |
| Border | #ffffff14 | #ffffff14 | #ffffff14 |
| Text primary | #f2f2f3 | #f5efe9 | #eef2f7 |
| Text secondary | #a7a9b0 | #b8aa9c | #9fb0c3 |
| Text muted | #6e7078 | #7d7268 | #67788c |

Accent: one hue from the world or the real brand. Text on accent needs
4.5:1 contrast; darken the accent or use dark text on it. On dark themes
the primary button can be off-white with dark text, accent living smaller.

## Motion

- Easing: `cubic-bezier(0.22, 1, 0.36, 1)` for entrances,
  ease-in-out for zooms and scrolls
- Durations: 120ms feedback, 200ms hover, 320ms entrance, 600ms zoom
- Entrance: fade plus 8 to 14px rise, small stagger, once
- Press: scale 0.98. Hover: colour or surface change only
- Feedback under 400ms, always. Optimistic UI where safe
