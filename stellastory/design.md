# Stella Story brand guide

Binding for every piece of UI, marketing and content for Stella Story: the app, the
website, mails, decks, social posts and video. When something here conflicts with a
local habit, this guide wins. Source of truth: this file and the tokens next to it
(`stellastory-tokens.json`, `stellastory-tokens.css`). Logo chosen on 20 December 2026
(variant 5A "Rechte diskette", ticket 1036).

## 1. The logo

The mark is Stella: a floppy disk that is also a friendly ghost. Upright, a straight body
with small rounded corners, one hard chamfer top right, a peach shutter with a window,
two round eyes looking up, and three waves along the bottom. It reads as a floppy disk
down to 16 px. The wordmark is "Stella Story" in Baloo 2 Bold, outlined.

### Versions

| Version | Use |
|---|---|
| Horizontal lockup (mark + wordmark) | Default. Headers, footers, mail signatures, decks. |
| Stacked lockup | Square or tall spaces: splash screens, title slides, merchandise. |
| Mark | App icons, favicons, avatars, small spaces, and wherever the name is already visible. |
| Wordmark | Only where the mark is already present nearby, or in running text layouts. |

Each comes in **light** (for white and light backgrounds), **dark** (for ink `#2d2650`
and darker), and **one colour** in lavender, white or ink. Use one-colour versions only
when full colour cannot be reproduced (embossing, single-colour print, system UIs such
as the Android themed icon and Safari pinned tab).

At 16 and 32 px use the pixel-hinted drawings (`*-16px.svg`, `*-32px.svg` and the
favicon files); they are drawn on the pixel grid and must not be scaled to other sizes.

### Clear space

Keep free space around the logo of at least one quarter of the mark's height (about the
height of the peach shutter) on all sides. Nothing enters it: no text, no edges, no other
logos. Every logo file already carries exactly this clear space, equal on all four sides,
both in the transparent and in the solid-background versions: place the file edge to edge,
never crop it. Only the 16 px favicon drawing is fitted to the pixel grid instead.

![Clear space](examples/clear-space.png)

### Minimum size

| Version | Screen | Print |
|---|---|---|
| Mark | 16 px (hinted file) | 6 mm |
| Horizontal lockup | 96 px wide | 25 mm wide |
| Stacked lockup | 64 px wide | 18 mm wide |

### Backgrounds

- Light version on white, `ink-50` or `lavender-50`.
- Dark version on `ink-900` (`#2d2650`) or `ink-950`.
- On lavender, peach, photos or any busy background: use the one-colour white or ink
  version on a calm area of the image, or place the logo on a white or ink panel.

### Do

![Light](examples/do-light.png) ![Dark](examples/do-dark.png) ![One colour white on lavender](examples/do-mono.png)

### Don't

| | |
|---|---|
| ![Stretched](examples/dont-stretch.png) | Do not stretch, squash or change proportions. |
| ![Recoloured](examples/dont-recolour.png) | Do not recolour; only the colours in this guide. |
| ![Rotated](examples/dont-rotate.png) | Do not rotate or tilt the logo (the mascot may move, the logo does not). |
| ![Low contrast](examples/dont-low-contrast.png) | Do not place the full-colour logo on lavender or other low-contrast colours. |
| ![Effects](examples/dont-effects.png) | No shadows, outlines, gradients, glows or 3D. |
| ![Busy](examples/dont-busy.png) | Do not use the full-colour logo on peach or busy backgrounds. |

Also: never redraw the wordmark in live text, never swap the font, never change the
order of mark and wordmark, never add a tagline inside the clear space, and never
use the old Stella illustration as the logo.

## 2. Colour

Lavender is the brand colour, peach the warm accent, ink the text colour. Large areas are
white (light mode) or ink (dark mode); lavender and peach are used as accents, not as
page backgrounds behind long text.

### Palette

| Token | Hex | RGB | HSL | CSS variable |
|---|---|---|---|---|
| `lavender-50` | `#f5f3ff` | rgb(245 243 255) | hsl(250 100% 98%) | `--ss-lavender-50` |
| `lavender-100` | `#ece8ff` | rgb(236 232 255) | hsl(250 100% 95%) | `--ss-lavender-100` |
| `lavender-200` | `#ddd6ff` | rgb(221 214 255) | hsl(250 100% 92%) | `--ss-lavender-200` |
| `lavender-300` | `#bdb2f2` | rgb(189 178 242) | hsl(250 71% 82%) | `--ss-lavender-300` |
| `lavender-400` | `#9a8ce6` | rgb(154 140 230) | hsl(249 64% 73%) | `--ss-lavender-400` |
| `lavender-500` | `#7462d4` | rgb(116 98 212) | hsl(249 57% 61%) | `--ss-lavender-500` |
| `lavender-600` | `#5a4bb8` | rgb(90 75 184) | hsl(248 43% 51%) | `--ss-lavender-600` |
| `lavender-700` | `#483b9a` | rgb(72 59 154) | hsl(248 45% 42%) | `--ss-lavender-700` |
| `lavender-800` | `#382e78` | rgb(56 46 120) | hsl(248 45% 33%) | `--ss-lavender-800` |
| `peach-100` | `#fff0e7` | rgb(255 240 231) | hsl(22 100% 95%) | `--ss-peach-100` |
| `peach-200` | `#ffd9c2` | rgb(255 217 194) | hsl(23 100% 88%) | `--ss-peach-200` |
| `peach-300` | `#ffb08a` | rgb(255 176 138) | hsl(19 100% 77%) | `--ss-peach-300` |
| `peach-400` | `#ff9f7a` | rgb(255 159 122) | hsl(17 100% 74%) | `--ss-peach-400` |
| `peach-700` | `#a3461d` | rgb(163 70 29) | hsl(18 70% 38%) | `--ss-peach-700` |
| `peach-800` | `#7f3412` | rgb(127 52 18) | hsl(19 75% 28%) | `--ss-peach-800` |
| `ink-50` | `#f7f6fb` | rgb(247 246 251) | hsl(252 38% 97%) | `--ss-ink-50` |
| `ink-100` | `#eeecf4` | rgb(238 236 244) | hsl(255 27% 94%) | `--ss-ink-100` |
| `ink-200` | `#dcd9e8` | rgb(220 217 232) | hsl(252 25% 88%) | `--ss-ink-200` |
| `ink-300` | `#b9b4cf` | rgb(185 180 207) | hsl(251 22% 76%) | `--ss-ink-300` |
| `ink-500` | `#6a6489` | rgb(106 100 137) | hsl(250 16% 46%) | `--ss-ink-500` |
| `ink-700` | `#4a4470` | rgb(74 68 112) | hsl(248 24% 35%) | `--ss-ink-700` |
| `ink-900` | `#2d2650` | rgb(45 38 80) | hsl(250 36% 23%) | `--ss-ink-900` |
| `ink-950` | `#1c1836` | rgb(28 24 54) | hsl(248 38% 15%) | `--ss-ink-950` |
| `white` | `#ffffff` | rgb(255 255 255) | hsl(0 0% 100%) | `--ss-white` |
| `success-100` | `#e3f4ea` | rgb(227 244 234) | hsl(145 44% 92%) | `--ss-success-100` |
| `success-300` | `#86d6a6` | rgb(134 214 166) | hsl(144 49% 68%) | `--ss-success-300` |
| `success-500` | `#3b9b63` | rgb(59 155 99) | hsl(145 45% 42%) | `--ss-success-500` |
| `success-700` | `#26704a` | rgb(38 112 74) | hsl(149 49% 29%) | `--ss-success-700` |
| `warning-100` | `#fff1d6` | rgb(255 241 214) | hsl(40 100% 92%) | `--ss-warning-100` |
| `warning-300` | `#ffcf7a` | rgb(255 207 122) | hsl(38 100% 74%) | `--ss-warning-300` |
| `warning-500` | `#f2a93b` | rgb(242 169 59) | hsl(36 88% 59%) | `--ss-warning-500` |
| `warning-700` | `#8a5a00` | rgb(138 90 0) | hsl(39 100% 27%) | `--ss-warning-700` |
| `error-100` | `#fde7ea` | rgb(253 231 234) | hsl(352 85% 95%) | `--ss-error-100` |
| `error-300` | `#ff9aa9` | rgb(255 154 169) | hsl(351 100% 80%) | `--ss-error-300` |
| `error-500` | `#e0485f` | rgb(224 72 95) | hsl(351 71% 58%) | `--ss-error-500` |
| `error-700` | `#b0243b` | rgb(176 36 59) | hsl(350 66% 42%) | `--ss-error-700` |
| `info-100` | `#e5eefc` | rgb(229 238 252) | hsl(217 79% 94%) | `--ss-info-100` |
| `info-300` | `#9bbdf4` | rgb(155 189 244) | hsl(217 80% 78%) | `--ss-info-300` |
| `info-500` | `#4a7fd8` | rgb(74 127 216) | hsl(218 65% 57%) | `--ss-info-500` |
| `info-700` | `#2f5fb0` | rgb(47 95 176) | hsl(218 58% 44%) | `--ss-info-700` |

### Roles (light and dark mode)

Use roles in code, not raw palette values. `stellastory-tokens.css` switches them with
`prefers-color-scheme` and with `data-theme="dark|light"` on the root element.

| Role | Light | Dark |
|---|---|---|
| `--ss-bg` | `white` #ffffff | `ink.950` #1c1836 |
| `--ss-surface` | `ink.50` #f7f6fb | `ink.900` #2d2650 |
| `--ss-surface-raised` | `white` #ffffff | `lavender.800` #382e78 |
| `--ss-border` | `ink.200` #dcd9e8 | `ink.700` #4a4470 |
| `--ss-text` | `ink.900` #2d2650 | `ink.50` #f7f6fb |
| `--ss-text-muted` | `ink.500` #6a6489 | `ink.300` #b9b4cf |
| `--ss-text-on-brand` | `white` #ffffff | `ink.900` #2d2650 |
| `--ss-brand` | `lavender.500` #7462d4 | `lavender.200` #ddd6ff |
| `--ss-brand-strong` | `lavender.600` #5a4bb8 | `lavender.300` #bdb2f2 |
| `--ss-brand-soft` | `lavender.100` #ece8ff | `lavender.800` #382e78 |
| `--ss-accent` | `peach.300` #ffb08a | `peach.400` #ff9f7a |
| `--ss-accent-soft` | `peach.100` #fff0e7 | `peach.800` #7f3412 |
| `--ss-accent-text` | `peach.700` #a3461d | `peach.300` #ffb08a |
| `--ss-text-on-accent` | `ink.900` #2d2650 | `ink.900` #2d2650 |
| `--ss-link` | `lavender.600` #5a4bb8 | `lavender.300` #bdb2f2 |
| `--ss-focus` | `lavender.500` #7462d4 | `lavender.300` #bdb2f2 |
| `--ss-success` | `success.700` #26704a | `success.300` #86d6a6 |
| `--ss-success-bg` | `success.100` #e3f4ea | `ink.900` #2d2650 |
| `--ss-warning` | `warning.700` #8a5a00 | `warning.300` #ffcf7a |
| `--ss-warning-bg` | `warning.100` #fff1d6 | `ink.900` #2d2650 |
| `--ss-error` | `error.700` #b0243b | `error.300` #ff9aa9 |
| `--ss-error-bg` | `error.100` #fde7ea | `ink.900` #2d2650 |
| `--ss-info` | `info.700` #2f5fb0 | `info.300` #9bbdf4 |
| `--ss-info-bg` | `info.100` #e5eefc | `ink.900` #2d2650 |

### Allowed text and background combinations

Every pair below is measured against WCAG 2.2 AA (4.5:1 for normal text). Use only these
pairs for text. Lavender 500 (`#7462d4`) is a graphic colour: on white it reaches 4.8:1,
use `lavender-600` for links and lavender text to keep a margin. Peach is never a text
colour on white; use `peach-700`.

| Mode | Pair | Colours | Contrast | WCAG |
|---|---|---|---|---|
| light | `text` on `bg` | #2d2650 on #ffffff | 13.96:1 | AA |
| light | `text` on `surface` | #2d2650 on #f7f6fb | 12.98:1 | AA |
| light | `text-muted` on `bg` | #6a6489 on #ffffff | 5.53:1 | AA |
| light | `text-muted` on `surface` | #6a6489 on #f7f6fb | 5.14:1 | AA |
| light | `brand-strong` on `bg` | #5a4bb8 on #ffffff | 6.70:1 | AA |
| light | `link` on `bg` | #5a4bb8 on #ffffff | 6.70:1 | AA |
| light | `link` on `surface` | #5a4bb8 on #f7f6fb | 6.23:1 | AA |
| light | `text-on-brand` on `brand-strong` | #ffffff on #5a4bb8 | 6.70:1 | AA |
| light | `accent-text` on `bg` | #a3461d on #ffffff | 6.08:1 | AA |
| light | `accent-text` on `accent-soft` | #a3461d on #fff0e7 | 5.47:1 | AA |
| light | `text-on-accent` on `accent` | #2d2650 on #ffb08a | 7.86:1 | AA |
| light | `text` on `brand-soft` | #2d2650 on #ece8ff | 11.67:1 | AA |
| light | `success` on `success-bg` | #26704a on #e3f4ea | 5.26:1 | AA |
| light | `warning` on `warning-bg` | #8a5a00 on #fff1d6 | 5.31:1 | AA |
| light | `error` on `error-bg` | #b0243b on #fde7ea | 5.63:1 | AA |
| light | `info` on `info-bg` | #2f5fb0 on #e5eefc | 5.31:1 | AA |
| light | `success` on `bg` | #26704a on #ffffff | 6.00:1 | AA |
| light | `warning` on `bg` | #8a5a00 on #ffffff | 5.93:1 | AA |
| light | `error` on `bg` | #b0243b on #ffffff | 6.64:1 | AA |
| light | `info` on `bg` | #2f5fb0 on #ffffff | 6.20:1 | AA |
| dark | `text` on `bg` | #f7f6fb on #1c1836 | 15.84:1 | AA |
| dark | `text` on `surface` | #f7f6fb on #2d2650 | 12.98:1 | AA |
| dark | `text-muted` on `bg` | #b9b4cf on #1c1836 | 8.51:1 | AA |
| dark | `text-muted` on `surface` | #b9b4cf on #2d2650 | 6.97:1 | AA |
| dark | `brand-strong` on `bg` | #bdb2f2 on #1c1836 | 8.77:1 | AA |
| dark | `link` on `bg` | #bdb2f2 on #1c1836 | 8.77:1 | AA |
| dark | `link` on `surface` | #bdb2f2 on #2d2650 | 7.19:1 | AA |
| dark | `text-on-brand` on `brand-strong` | #2d2650 on #bdb2f2 | 7.19:1 | AA |
| dark | `accent-text` on `bg` | #ffb08a on #1c1836 | 9.59:1 | AA |
| dark | `accent-text` on `accent-soft` | #ffb08a on #7f3412 | 4.92:1 | AA |
| dark | `text-on-accent` on `accent` | #2d2650 on #ff9f7a | 6.97:1 | AA |
| dark | `text` on `brand-soft` | #f7f6fb on #382e78 | 10.67:1 | AA |
| dark | `success` on `success-bg` | #86d6a6 on #2d2650 | 8.10:1 | AA |
| dark | `warning` on `warning-bg` | #ffcf7a on #2d2650 | 9.61:1 | AA |
| dark | `error` on `error-bg` | #ff9aa9 on #2d2650 | 6.94:1 | AA |
| dark | `info` on `info-bg` | #9bbdf4 on #2d2650 | 7.30:1 | AA |
| dark | `success` on `bg` | #86d6a6 on #1c1836 | 9.88:1 | AA |
| dark | `warning` on `bg` | #ffcf7a on #1c1836 | 11.72:1 | AA |
| dark | `error` on `bg` | #ff9aa9 on #1c1836 | 8.47:1 | AA |
| dark | `info` on `bg` | #9bbdf4 on #1c1836 | 8.90:1 | AA |

## 3. Typography

| Role | Font | Weights | Use |
|---|---|---|---|
| Logo | Baloo 2 | Bold 700 | Only inside the logo and wordmark files. Never for running text. |
| Headings and UI | DM Sans | Medium 500, Bold 700 | Headings, buttons, navigation, labels. |
| Body | DM Sans | Regular 400 | Running text, forms, tables. |
| Editorial accent | Fraunces Italic | SemiBold 600 | One or two words in a large marketing headline ("your own voice."). Never in the app UI, never for whole sentences. |

Fallback stack: `system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif`.

Scale (1.25 ratio, 16 px base): 12, 14, 16, 20, 25, 31, 39, 49, 61 px.
Line height: 1.5 for body text, 1.2 for headings up to 39 px, 1.05 for display sizes.
Letter spacing: 0 for body, -1% for headings from 31 px, -2% for display sizes.
Line length 60 to 75 characters for running text.

All fonts are under the SIL Open Font License; the files and licences are in `fonts/`.

## 4. Mascot and motion

Source: `animated/MASCOT-MOTION.md` (animation track, ticket 1036), summarised here.

Use the 5A master in the matching light or dark version. Keep the chamfered corner, the
peach shutter and the three waves recognisable. Draw accessories in the same flat colours
with round line ends. Let the eyes start a gesture and the floppy react after them.

| Moment | Pose or movement | Timing |
|---|---|---|
| Welcome or greeting | Wave, a short look up on focus or hover | Once, 0.75 s |
| Introduction | Come closer with a small bounce back, shutter settles into place | Once, 1.6 s |
| Transcription | Listening with three rhythmic dashes | 1.5 s loop while the task runs |
| Empty state | Thinking, sleeping or calm breathing | Still, or a calm 4 s loop |
| Confirmation | Saving a strip of paper | Once, 1.25 s after a confirmed save |
| Website or video | Mark and wordmark slide into their place | Once, 2 s |

When to use the mascot: on the website Stella may return in a few places with a gesture
that helps read the section: reading next to sources, listening next to conversations,
pointing at a next step. Celebrating is reserved for a finished action. When not to:
navigation, forms, error messages and long reading text stay calm. No moving character
that floats over the content all the time. The mascot is never the logo: the logo never
moves, tilts or gets accessories.

Tone: helpful and calm, a little playful, never silly; Stella reacts to what the user
does, she does not demand attention.

Motion: ease in and out between poses, at most one small overshoot. Pupils move inside
the eyes. A short glance works without a speech bubble. Reserve the space beforehand (no
layout shift). A decorative mascot gets an empty alt or `aria-hidden`. Actions stay
reachable by touch and keyboard. With `prefers-reduced-motion` Stella shows the readable
end pose at once; for video, GIF, APNG and Lottie offer a still alternative or pause the
player. Loading, saving and error states always have their own text, independent of Stella.

Motion tokens: short 150 ms (hover, focus), medium 250 ms (panels, toasts), long 400 ms
(page transitions); easing `cubic-bezier(.2, .8, .2, 1)` for enter, `cubic-bezier(.4, 0, 1, 1)`
for exit. Mascot timings follow the table above. With `prefers-reduced-motion: reduce`
nothing moves: show the end state at once.

## 5. Imagery and icons

- Illustrations are flat: full colour areas from the palette, no gradients, no outlines
  around shapes, rounded line ends where lines are used.
- Icons in the UI: 1.5 to 2 px strokes, rounded caps and joins, 24 px grid, `currentColor`.
  SVG only, never emoji as icons.
- Photos: real people and real work situations, natural light, no stock handshakes. Do
  not place text over the busy part of a photo.
- The 3D line illustrations on the website (wave and loop) stay: they use the peach and
  lavender families.

## 6. Tone of writing

- Sentence case everywhere: headings, buttons, menus ("Start with Stella", not "Start With Stella").
- No emojis in UI, mails, decks or posts written as Stella Story.
- No em-dashes. Use a comma, a colon or a new sentence.
- Short, warm and concrete. Speak to one person ("you"). Dutch and English per audience;
  in Dutch use "je", not "u".
- The product is "Stella Story" (two words, both capitalised); "Stella" alone is fine in
  running text once the full name is clear.

## 7. Accessibility

- Text contrast at least 4.5:1 (3:1 only for text from 24 px, or 19 px bold); use the
  pairs in section 2.
- Never use colour as the only signal: add an icon or text for success, warning and error.
- Focus is always visible: 2 px `focus` ring with 2 px offset.
- No horizontal scrolling at 360 px width.
- Decorative logo or mascot: `alt=""` or `aria-hidden="true"`. The logo as a link has the
  accessible name "Stella Story".
- Respect `prefers-reduced-motion` and `prefers-color-scheme`.

## 8. Files

The kit (`stellastory-brandkit.zip`) holds `logo/` (every version, SVG, PDF, PNG 16 to 4096,
WebP), `platform/` (favicon, iOS, Android, Windows, PWA), `social/` (OG, X, LinkedIn,
YouTube, avatars, mail signature, presentation), `fonts/`, `tokens/`, `master/` (layered
SVG source), `animated/` (mascot animations) and this guide.
