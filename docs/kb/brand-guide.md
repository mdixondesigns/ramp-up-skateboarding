# Brand guide

How Ramp Up looks. Read this before designing anything with our name on it: a
page, a flyer, a shirt, a post.

## Where each rule lives

**The repo is the source of truth.** The brand book is a designed copy of these
files for people who don't use the repo. Change the rule here first, then
update the book. If the two disagree, the repo wins.

| Rule | File |
| :--- | :--- |
| How to use the logo, color, type, shapes, and photos | This file |
| Exact values: colors, type sizes, corners, shadows | `src/styles/tokens.css` |
| How we sound | `brand-voice.md` |
| Facts, and what not to claim | `content-rules.md` |
| Who we are and our four values | `business.md` |

If a value here ever differs from `tokens.css`, `tokens.css` wins. Fix this
file.

Sections marked **Approved** were drafted for the brand book and approved by
Christine on 2026-12-30. The rest was already in use on the site.

## Logo

The file is `src/assets/brand/ramp-up-logo.png`.

### Its parts (Approved)

| Part | Color in the logo file | Note |
| :--- | :--- | :--- |
| The board | `#EE86A9` pink | Tipped and ready to roll. Always pink. |
| The letters | `#6AE6FC` cyan | Hand-drawn, not a font. Never retype them. |
| The ramp | `#F5BE41` yellow | One big curve that holds "Up." |
| The motion marks | Green `#65D97F`, plus pink and yellow | Short dashes that give it spin. They stay on. |

The logo's colors are slightly different from the site's accent colors. That is
how the file was made. Don't recolor the logo to match the site.

### Background

The logo lives on dark.

- **Yes:** on ink.
- **Yes:** on a light page, inside a rounded ink chip. The site header does
  this.
- **No:** straight on paper. The cyan letters fade out, at 1.5 to 1 contrast.
  (Approved)
- **No:** straight on yellow. The ramp vanishes. (Approved)

### Space and size (Approved)

- **Clear space:** a quarter of the logo's width on all four sides. No words,
  photos, or other logos in it.
- **Smallest on screen:** 36 pixels tall, the size in the phone header.
- **Smallest in print:** three quarters of an inch tall. This is an estimate.
  Test it with a printer.

### One color (Approved)

Only when full color isn't possible, like a stamp, a sticker, or a one-color
shirt. Full color is always the first choice.

- Cream on ink
- Ink on paper
- Ink on yellow

Keep the exact same drawing and change only the color. These versions are not
in the repo as files yet.

### Don't (Approved)

- Stretch or squash it
- Tilt it
- Swap its colors
- Fade it
- Crowd it with words
- Put it on a busy photo

## Color

| Name | Token | Hex | Use |
| :--- | :--- | :--- | :--- |
| Yellow | `--yellow` | `#F0B93F` | The one loud color. Save it for the thing you want people to do. |
| Ink | `--ink` | `#2E2A28` | Text and dark blocks. Never pure black. |
| Deep ink | `--ink-deep` | `#232120` | The footer and the darkest bands. |
| Paper | `--paper` | `#FAFAF8` | The main page color. |
| Warm paper | `--paper-alt` | `#F3F1EC` | Every other section, for rhythm. |
| Cream | `--cream` | `#F5F2EE` | Text on dark. |

### Accents

For shapes, card tops, dots, and rings. **Never for words on a light page.** If
a word needs color there, use the dark version.

| Accent | Token | Hex | Dark version for text |
| :--- | :--- | :--- | :--- |
| Cyan | `--cyan` | `#6EE0F2` | `#2C7F94` |
| Pink | `--pink` | `#EF87A6` | `#C4677F`, large type only |
| Green | `--green` | `#63DD86` | `#2C6B3E` |
| Gold | `--gold` | `#C6A24A` | `#8A6A16` |

**Dark pink is for large type only.** It measures 3.75 to 1 on white, and small
text needs 4.5 to 1. Large means 24px and up, or 19px and up in bold.
The site uses it for some row labels in `SpecCard.astro`, at 20px extra bold,
which is big enough.

### How much of each (Approved)

About 60% paper, 25% ink, 10% yellow, and 5% accents. A guide, not math
homework.

### Pairs that are easy to read

| Pair | Contrast |
| :--- | :--- |
| Ink on paper | 13.6 to 1 |
| Cream on ink | 12.7 to 1 |
| Ink on cyan | 9.2 to 1 |
| Ink on green | 8.3 to 1 |
| Ink on yellow, or yellow on ink | 7.9 to 1 |
| Ink on pink | 5.9 to 1 |

White on yellow or cyan is never readable enough.

Print colors have not been matched yet. These are screen values.

## Type

Both typefaces are free on Google Fonts.

- **Baloo 2** for headings. 800 for big headings, 700 for card titles.
- **Nunito Sans** for everything else. 400 for sentences, 700 for buttons and
  labels.

| Role | Typeface | Size on a wide screen |
| :--- | :--- | :--- |
| Hero heading | Baloo 2, 800 | 76px |
| Section heading | Baloo 2, 800 | 48 to 54px |
| Card title | Baloo 2, 700 | 22 to 26px |
| Body | Nunito Sans, 400 | 16 to 19px |
| Label | Nunito Sans, 700, all caps | 13 to 14px |

Headings use sentence case. Only the small label is ever in all caps.

## Shapes and patterns

- **Ply stripe** (`PlyStripe.astro`). The edge of a skateboard deck, which is
  thin sheets of wood pressed together. It finishes a photo, a footer, or a
  card. Always flat, always edge to edge. There are four versions. Mix them so
  repeats don't look stamped out.
- **Wheel dot** (`WheelDot.astro`). A ring that looks like a skate wheel, used
  as a bullet, a map pin, or a list marker. The hole is see-through and about a
  third of the wheel. Bright accent colors only.
- **Card tops** (`CardCap.astro`). A band of color with one of four textures:
  dots, stripes, arcs, or checker. One texture and one accent color per card.
  Any texture can go with any accent.
- **Patterns** (`PatternOverlay.astro`). "Blocks" is a solid field of stairs and
  ramps, used behind big headlines on dark. "Park lines" is a light line
  drawing, used in one corner of dark bands and the footer. Always white on
  dark. Always faded before it reaches the words. Keep both off busy photos.
- **Corners.** 44px on big blocks, 28px on cards, 22px on list rows, fully round
  on buttons and tags.

## Buttons, links, and tags

- **Yellow** is the main button. It marks the one thing we most want people to
  do.
- **Ink** is for a button that sits on yellow.
- **Text links** are bold with a thick yellow underline.
- **Status tags** say it in words. Color only helps.

## Photos

### Style (Approved)

- Real moments from real sessions: the wobble, the grin, the coach's steady
  hand.
- Shoot at kid height. Go for warm light and big color.
- No stock photos and no pro skaters. A nervous parent needs to see their own
  kid in the frame.

### Before a photo goes out (Approved)

- Every skater has a helmet on, and it's buckled.
- A parent or guardian said yes to using it.
- The coach in it said yes too.
- No kid's name in the caption or the file name.
- Alt text says what's in the photo, plainly. No selling.

### Words over a photo

Fade the photo to ink on the side with the text. Finish the bottom edge with a
ply stripe.

## Sample layouts (Approved)

The brand book has three samples to copy from. The design is approved. Dates,
places, names, and roles are placeholders.

- **Social post:** one photo, one short line in Baloo 2, ply stripe at the
  bottom.
- **Flyer:** logo on ink across the top, ply stripe, headline, one or two short
  sentences, date and place, one yellow button.
- **Business card:** logo on ink on one side. Name, role, and website on yellow
  on the other.

The website is `rampupskateboarding.com`. `rampupskate.com` is for email only.

## Check before it ships (Approved)

- The logo is on ink, with room around it.
- There's one yellow thing to do.
- Bright accents are shapes, not words.
- Headings are Baloo 2. The rest is Nunito Sans.
- It answers the reader's biggest worry. See "Who is reading" in
  `brand-voice.md`. [proposed]
- Every fact matches `content-rules.md`.
- A third grader could read it.
- Every skater in the photo has a helmet on.
