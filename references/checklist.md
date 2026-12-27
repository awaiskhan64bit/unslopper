# Slop checklist

Audit a screen top to bottom. One line per hit, with where it lives.
Then fix by pass, not by hit.

## Colour

- [ ] Hue gradient on a surface, button, or background
- [ ] Gradient text, especially in the headline or logo
- [ ] Coloured glow, coloured shadow, neon border
- [ ] Radial colour wash or blob behind content
- [ ] More than one accent competing in the chrome
- [ ] Background tinted so strongly the screen reads as a colour
- [ ] Semantic colours used as decoration

Fix: one tinted neutral ramp, three text roles, one accent. Colour moves
into the content moment.

## Type and copy

- [ ] Uppercase labels with wide tracking
- [ ] Headline that fits any product (`Supercharge your workflow`)
- [ ] Hype words: seamless, unlock, magic, revolutionary, game-changing
- [ ] Exclamation marks in interface text
- [ ] Greeting headline (`Welcome back!`) instead of context
- [ ] Three or more font weights, italic emphasis
- [ ] Numbers in mixed formats, no tabular figures
- [ ] Claims nobody can check (`Loved by 10,000+ teams`)

Fix: plain words, sentence case, two weights, hierarchy from size and
colour. Unverifiable claims are removed or flagged to the user.

## Layout and spacing

- [ ] Everything stacked and centered
- [ ] Equal cards in a row with equal content
- [ ] Dead empty band in the first screen
- [ ] Spacing values off the 4px grid, one-off margins
- [ ] Labels and icons not sharing a column
- [ ] More than one primary action competing
- [ ] Mobile view is a zoomed-out desktop, text under 11px

Fix: 4px grid, grouped space, asymmetric split or scene hero, one primary
action, mobile stacks in reading order.

## Details

- [ ] Pill radius on everything
- [ ] Nested radii that ignore padding
- [ ] Emoji as icons or in every card title
- [ ] Icons in mixed sets, sizes, strokes, or colours
- [ ] Counts and meta as glowing pills
- [ ] Badges (`New`, `Beta`, `PRO`) with sparkles
- [ ] Rainbow chart series, glowing bars

Fix: radius from the scale, inner equals outer minus padding. One icon
set. Meta becomes quiet text. One accent per chart.

## Motion

- [ ] Shake, jitter, or pan that aliases
- [ ] Looping pulse, ping, shimmer, or breathing glow
- [ ] Bouncy springs, hover that scales cards
- [ ] `transition-all`, animated width, height, or margins
- [ ] Every card flying in from a different side

Fix: one easing curve, short durations, colour and opacity transitions.
Entrance is one fade and rise. Zooms ease in and out. Clicks and whooshes
in video work land exactly on the action.

## Data and honesty

- [ ] Placeholder numbers that mean nothing
- [ ] Fake testimonials, ratings, or user counts
- [ ] Demo data not labelled as demo
- [ ] Private or personal data in a public screenshot

Fix: plausible labelled demo data, or remove it. Never publish private
details in an example.
