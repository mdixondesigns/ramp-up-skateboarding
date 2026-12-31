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

Christine gave more notes the same day. Rules from those notes say **(Notes,
2026-12-30)**. The website follows all of them but one. See "Still being worked
out" at the end.

## Logo

| File in `src/assets/brand/` | Use |
| :--- | :--- |
| `ramp-up-logo-white-wheels.svg` | **The main logo, for ink.** Pink board, white wheels. (Notes, 2026-12-30) |
| `ramp-up-logo-cream.svg` | One color, on ink |
| `ramp-up-logo-ink.svg` | One color, on paper or yellow |
| `ramp-up-logo.png` | The old version with pink wheels. Not in use. |

The SVG files are vectors, so a printer can make them any size.

### Its parts (Approved)

| Part | Color in the logo file | Note |
| :--- | :--- | :--- |
| The board | `#EE86A9` pink | Tipped and ready to roll. Always pink. |
| The wheels | `#FFFEFE` white | White on ink, so they stand out. |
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
- **Yes:** inside an ink circle. Use it for profile pictures and stickers.
  (Notes, 2026-12-30)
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

Keep the exact same drawing and change only the color.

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
| Paper | `--paper` | `#FAFAF8` | The page color, everywhere. White cards sit on it. |
| Cream | `--cream` | `#F5F2EE` | Text on dark. |

Deep ink, warm paper, and the old brown gold (`#C6A24A`) are gone. (Christine,
2026-12-30) Use ink, paper, and yellow. That gold is still one of the wood
colors inside the ply stripe.

### Accents

The four colors from the logo. (Christine, 2026-12-30) Yellow is the gold in the
logo. It is also the one loud color above.

For shapes, card tops, dots, and rings. **Never for words on a light page.** If
a word needs color there, use the dark version.

| Accent | Token | Hex | Dark version for text |
| :--- | :--- | :--- | :--- |
| Cyan | `--cyan` | `#6EE0F2` | `#2C7F94` |
| Pink | `--pink` | `#EF87A6` | `#C4677F`, large type only |
| Green | `--green` | `#63DD86` | `#2C6B3E` |
| Yellow | `--yellow` | `#F0B93F` | `#8A6A16`, dark gold |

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

**No small label above a heading.** (Notes, 2026-12-30) Those little lines like
"Start here" are gone. The heading does the job alone. Labels are for tags and
column titles only.

**Leave white space up and down.** (Notes, 2026-12-30) Put clear space between a
heading and the words under it, and between blocks. Don't make lines of text
narrower to get it.

## Shapes and patterns

- **Ply stripe** (`PlyStripe.astro`). The edge of a skateboard deck, which is
  thin sheets of wood pressed together. There are four versions. Show it as a
  flat stripe, not as a drawing of a board. (Christine, 2026-12-30)
  - **Where it goes is still being worked out.** Christine likes the stripe. The
    problem was where it was used. We will write the rules together. Until then
    the website keeps its stripes, and new designs leave it off.
- **Wheel dot** (`WheelDot.astro`). A ring that looks like a skate wheel, used
  as a bullet, a map pin, or a list marker. The hole is see-through and about a
  third of the wheel. Bright accent colors only. Skip it on a long list or a
  contents page, where it pulls the eye off the words. (Notes, 2026-12-30)
  - **Use checkboxes for requirements**, not wheel dots. A square with a check
    says you have to do it. (Christine, 2026-12-30)
    Keep the box light: a thin ink outline, nothing filled in, and a green check.
    (Christine, 2026-12-31)
- **Card tops** (`CardCap.astro`). A band of color with one of four textures:
  dots, stripes, arcs, or checker. One texture and one accent color per card.
  Any texture can go with any accent.
  - **Keep them thin**, with a circle cut into the bottom edge that holds a
    number or an icon. (Notes, 2026-12-30)
  - About 40px tall on the website. (Approved)
  - **Crop the texture, don't shrink it.** The dots, stripes, arcs, and checks
    stay the same size when the band gets thinner. (Christine, 2026-12-30)
  - **Use a number for steps in order, and for our four values.** Use an icon
    for everything else. (Christine, 2026-12-30)
- **Patterns** (`PatternOverlay.astro`). "Blocks" is a solid field of stairs and
  ramps, used behind big headlines on dark. "Park lines" is a light line
  drawing, used in one corner of dark bands and the footer. Always white on
  dark. Always faded before it reaches the words. Keep both off busy photos.
  - **On the website, patterns drift a little as you scroll.** This is called
    parallax. (Notes, 2026-12-30) Keep it slow: about a quarter of the scroll
    speed. (Approved) It turns off for people who ask their device for less
    motion.
- **Street art meets the playbook.** The look for shirts, and a direction for more
  of the brand. (Christine, 2026-12-30) Take the shapes in the logo, like the
  broken rings, dashes, and dots, and grow them into street art with splats and
  spray paint. Then add the marks a coach draws on a plan: dotted lines, X's,
  O's, arrows, and measuring lines. The art stands for our step-by-step way of
  teaching. Go big. A small logo on a plain shirt is not enough.
- **Give each color its own mark.** Christine likes each color having its own shape
  and personality. (2026-12-30) Keep it in mind for new designs. A first try:
  cyan is a zigzag, pink is a loop with an arrow, yellow is a star, and green is
  three speed lines. The shapes are not final.
- **Corners.** Two kinds: 22px (`--r-box`) on every box, card, photo, and list
  row, and fully round (`--r-pill`) on buttons and tags, like the ends of a
  skateboard. (Approved)

## Buttons, links, and tags

- **Yellow** is the main button. It marks the one thing we most want people to
  do.
- **Ink** is for a button that sits on yellow.
- **Text links** are bold with a thick yellow underline.
- **Status tags** say it in words. Color only helps.

### When you point at something (Approved)

| Thing | What it does |
| :--- | :--- |
| Button | Tips up a little, about 3 degrees, like a board. Keep it subtle. (Christine, 2026-12-30) Leaves a small hard shadow: ink on light, white on dark or under an ink button, yellow under a white button |
| Text link | The yellow underline grows up behind the words |
| Card | Lifts, and the texture on its top slides a little |
| Photo | Zooms in a little inside its frame |

People using a keyboard see the same thing. People who ask for less motion see
the color change only.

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

Fade the photo to ink on the side with the text. Leave the bottom edge plain.
(Notes, 2026-12-30)

## Sample layouts [proposed]

Christine has picked the cover, social posts, flyer, and business card. The brand book still has
options to choose from for shirts, boards, and photo treatments. Dates, places, names, and roles are placeholders.

- **Cover:** a grid of tiles with one big photo of a single skater. Next to it are
  an ink tile with the logo and title, a texture tile, and a small photo.
  (Christine, 2026-12-30)
- **Photo treatments:** Christine likes two directions and wants to keep exploring
  both. (2026-12-30) One is **magazine**: a skater in full color in front of a dot
  print. The other is **collage**: a skater cut out with a thick white edge, with
  torn paper, tape, and paint. Nothing is final. Until then, use photos plain.
  Paint, paper, and words stay off faces.
- **Social post:** four kinds. Just a photo, a photo with one short line on it, an
  Instagram story for a date and a sign-up link, and a plain post on X with a
  photo. Don't make the "teach a word" or "calm a worry" posts. (Christine,
  2026-12-30) Show samples inside the real app, with the caption.
- **Flyer:** one big photo on top that fades to ink, with the words below.
  (Christine, 2026-12-30) Made for paper. No buttons. Say where to go, and leave
  room for a QR code. (Notes, 2026-12-30)
- **Shirts:** Christine turned down the first six, which were mostly a logo or a few
  words on a plain shirt. (2026-12-30) The new six follow "Street art meets the
  playbook" above, and Christine has not picked yet.
- **Hats:** two caps. An ink cap with the full color logo, and a yellow cap with an
  ink brim and the logo in ink. (Christine, 2026-12-30)
- **Boards:** Christine likes where the first six are going and asked for ten more.
  (2026-12-30) No picks yet.
- **Business card:** the front is the full logo on ink, with the faint block pattern
  behind it. The back is paper white with one big yellow wheel, cut off by the
  top right corner. Name, role, phone, and website go on the back. (Christine,
  2026-12-30) Christine also likes the version with all four textures on the
  front and the ink back with four wheels. What it is for is not decided.

The website is `rampupskateboarding.com`. `rampupskate.com` is for email only.

## Still being worked out

- **The ply stripe.** Christine asked to keep the stripes on the website for now
  and will sort out the rules first. (2026-12-30) Don't remove them until then.
