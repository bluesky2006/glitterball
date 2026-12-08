---
name: glitterball
description: One-page site for a Somerset club night, styled like a photocopied 80s/90s rave flyer.
colors:
  neon-accent: "#6EF5D9"
  page-black: "#000000"
  ink-black: "#000000"
  ink-white: "#FFFFFF"
  masking-tape: "rgba(240, 220, 180, 0.55)"
typography:
  note:
    fontFamily: "Caveat, cursive"
    fontSize: "1.5rem"
    fontWeight: 400
    lineHeight: 1.375
    letterSpacing: "0.04em"
  label:
    fontFamily: "hello-bloomie-serif, serif"
    fontSize: "1.25rem"
    fontWeight: 400
    letterSpacing: "0.1em"
rounded:
  paper: "2px"
  button: "8px"
spacing:
  edge: "2rem"
  icon-gap: "2rem"
  frame-sm: "1.5rem"
  frame-lg: "3rem"
components:
  post-it:
    backgroundColor: "{colors.neon-accent}"
    textColor: "{colors.ink-black}"
    typography: "{typography.note}"
    rounded: "{rounded.paper}"
    padding: "1rem 1.4rem 1.2rem"
    width: "240px"
  ticket-button:
    backgroundColor: "{colors.neon-accent}"
    textColor: "{colors.ink-black}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "1rem 2rem"
  social-icon:
    textColor: "{colors.neon-accent}"
    size: "30px"
  sound-toggle:
    textColor: "{colors.neon-accent}"
    size: "28px"
---

# Design System: glitterball

## Overview

**Creative North Star: "The Photocopied Flyer"**

The site is a rave flyer pinned to a corkboard: a found photograph fills the sheet, the name is stamped across it in loud neon ink, and a handwritten note is taped on with the details. Everything sits on the photo, nothing in front of it. The page is one screen, no scrolling. Scroll, swipe or tap pulls the next flyer from the pile: a new vintage photo and a new ink colour.

The mood is warm, a bit wistful, and homemade. Imagery is faded 70s–90s stock and snapshot photography (skies, coasts, houses, weather); the neon ink is what makes it a party. Character comes from wobble and tilt (the two-frame boiling logo, the post-it's random angle, the tape), not from polish.

**Key Characteristics:**
- Full-bleed vintage photo as the only surface, crossfaded on every change.
- One random neon accent per photo, shared by every UI element.
- Hand-drawn wordmark tilted on a diagonal, boiling between two frames.
- Handwritten note on a taped post-it carries all the words.
- Slow glitter falling over everything.

## Colors

One loud ink colour over a faded photograph; everything else is black or white.

### Primary
- **Neon Ink** (`neon-accent`, sample #6EF5D9): not a fixed colour. Each background change picks a new one from `hsl(0–360, 80–100%, 55–75%)` in `getRandomColor()`. It colours the logo, the post-it paper, the social icons, the sound toggle and the ticket button, all at once. #6EF5D9 is only a representative sample.

### Neutral
- **Page Black** (#000000): behind the photo while it loads, and the dark ink on light accents.
- **Ink White** (#FFFFFF): text on the post-it or ticket when the accent is dark (luminance ≤ 0.5, `getContrastColor()`).
- **Masking Tape** (rgba(240, 220, 180, 0.55)): the translucent tape strip on the post-it.

### Named Rules
**The One Ink Rule.** At any moment the UI uses exactly one accent colour. Logo, note, icons and buttons always share it, and it changes only when the photo changes. Never introduce a second accent or a fixed brand colour.

**The Auto-Contrast Rule.** Text set on the accent is black or white, picked by luminance. Never hard-code a text colour on accent surfaces.

## Typography

**Wordmark:** custom hand-drawn artwork (`logos/frame1.svg`, `frame2.svg`), never typeset.
**Note Font:** Caveat (Google Fonts), with cursive fallback.
**Label Font:** hello-bloomie-serif (Typekit), with serif fallback.

**Character:** handwriting for anything said to the visitor, a soft quirky serif for anything they press. No neutral sans for content; the Mixcloud wordmark is that brand's own artwork.

### Hierarchy
- **Wordmark** (SVG, up to 85vw / 65vh): the name, tilted on a diagonal, one per page.
- **Note** (400, 1.5rem, line-height 1.375, 0.04em tracking): party details or the between-parties message, in a 240px column.
- **Label** (400, 1.25rem, wide tracking 0.1em): the ticket button.

### Named Rules
**The Lowercase Name Rule.** It is always "glitterball", lowercase, and on the page it appears only as the logo artwork. Don't retype the name in a font.

## Layout

One fixed, non-scrolling viewport (100dvh), stacked as a single centred column:

1. **Logo** takes whatever height is left (1.5rem padding, 3rem from 640px) and shrinks to fit, so it never collides with the note however long the party details run.
2. **Post-it**, max 240px wide, with the **ticket button** 1.75rem beneath it when tickets are on sale.
3. **Social links**, 3rem below, 2rem from the bottom edge. Sound toggle fixed 2rem from bottom-left (top-left on phones under 480px).

On phones held sideways (landscape, height ≤ 560px) the column splits in two: logo on the left, note, ticket and links stacked on the right. Parallax (desktop pointer) shifts the photo up to 18px.

**The Logo Gives Way Rule.** When space runs short, the logo shrinks; the note, ticket and links never overlap it or each other.

## Elevation & Depth

Depth is physical, like paper on a board: the photo is the board, the post-it casts a real drop shadow and its tape a lighter one. Nothing else is lifted. The logo glows briefly (shimmer) rather than casting a shadow.

### Shadow Vocabulary
- **Paper on board** (`box-shadow: 4px 6px 16px rgba(0,0,0,0.45), 1px 1px 0 rgba(0,0,0,0.1)`): the post-it.
- **Tape** (`box-shadow: 0 1px 4px rgba(0,0,0,0.2)`): tape strip.
- **Lifted ticket** (`box-shadow: 0 4px 12px rgba(0,0,0,0.2)`): ticket button.
- **Neon glow** (`filter: brightness(1.6) drop-shadow(0 0 12px currentColor)`): logo shimmer, every 3–8s.

### Named Rules
**The Photo Is the Canvas Rule.** No panels, cards, scrims or solid colour blocks over the photo, apart from the post-it (and the ticket button when tickets are on sale).

## Shapes

Paper-cut, not app-like. The post-it has barely rounded corners (2px) and sits at a random tilt of ±7°. The tape is a 44×22px strip, rotated 1°. The ticket button is the only softer shape (8px) and carries a dashed outline. Glitter particles are small diamonds (squares at 45°).

**The Handmade Rule.** Prefer tape, tilt, wobble and texture to clean UI. No gradients, glassmorphism, pill buttons or rounded cards.

## Components

### Post-it (signature)
Handwritten note taped over the photo.
- **Shape:** paper square-ish corners (2px), random tilt ±7°, tape strip centred on the top edge.
- **Colour:** accent paper, auto-contrast text.
- **Behaviour:** fades in over 0.8s after 0.3s; on hover, re-tilts by a further ±3° and scales to 1.04.
- **Content:** `date • time • price • location` when a party is planned, otherwise the message.

### Ticket button
Shown only while tickets are on sale (commented out in `index.html` otherwise).
- **Shape:** 8px corners, dashed 3px outline in the accent.
- **Colour:** accent fill, auto-contrast text, Label type.
- **Hover:** lifts 10px. Wiggles (±2° rotate, twice) every 5 seconds to catch the eye.

### Social icons
Mixcloud wordmark (135px), Instagram and email glyphs (30px), all in the accent. Hover scales up (1.1 for the wordmark, 1.25 for glyphs) over 200ms.

### Sound toggle
28px speaker glyph bottom-left, accent colour. 40% opacity when muted (the default), 85% when on; audio fades in over 4s.

### Logo
Two-frame SVG swapped every 700ms so the hand-drawn line boils. Fill follows the accent (`currentColor`).

### Glitter rain
70 canvas particles drifting down and swaying, flashing white at peak; silver/white with icy blue, gold, rose, mint and lavender pops. Sits above the photo, never blocks clicks.

## Do's and Don'ts

### Do:
- **Do** take every UI colour from the current accent (`currentColor`), and change it only with the photo.
- **Do** use faded vintage stock or snapshot photography, full-bleed with `cover`, crossfaded over 0.8s.
- **Do** put words on the post-it in Caveat, tilted and taped.
- **Do** keep the page a single, non-scrolling screen.
- **Do** keep the logo as the SVG artwork with its two-frame boil.

### Don't:
- **Don't** use two accent colours at once, or a fixed brand colour.
- **Don't** put panels, cards, scrims or solid blocks over the photo (the post-it and ticket are the exceptions).
- **Don't** use gradients, glassmorphism, pill shapes or slick rounded UI.
- **Don't** type "glitterball" in a font or capitalise it.
- **Don't** use crisp modern stock photography; images should look found, faded and analogue.
