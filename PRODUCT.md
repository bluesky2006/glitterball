# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two audiences, weighted equally:

- **Regulars** who already know the night, usually arriving from an Instagram link to check the next date and get a ticket.
- **Newcomers** (friends of friends) who have never been and are deciding whether it's their kind of night.

Most arrive on a phone.

## Product Purpose

glitterball.info is the website for Glitterball, a club night co-run in Somerset, revived from a London night run nearly a decade earlier. Its main job is to feel like the night: a mood piece and calling card for the brand. Selling tickets is secondary; tickets mostly sell through Instagram, and the site carries the ticket link and party details when a party is on.

Success: someone who lands on it gets the feel of the night straight away, and when a party is announced can find the date, place, price and ticket link without hunting.

## Positioning

A real, small, independent night with its own history (London original, Somerset revival) and its own look, not a venue or promoter template.

## Operating Context

- One page, two states, switched by hand in `scripts.js` (`siteContent`):
  - **Party announced:** `plannedParty` holds date, time, price, location; the ticket link in `index.html` is uncommented (tickets via buytickets.at).
  - **Between parties:** `plannedParty: null` and a `noPartyMessage` (currently a thank-you after the 14 Nov 2026 party). Ticket link hidden.
- Sets are recorded and posted to Mixcloud after each party; Instagram is the main announcement channel.
- Updated once per party cycle by Simon, who maintains it himself.

## Capabilities and Constraints

Current implementation (not binding; may change):

- Static HTML/CSS/vanilla JS, deployed to GitHub Pages on push to `main`, domain `glitterball.info`. Tailwind via CDN, fonts via Typekit (hello-bloomie-serif) and Google Fonts (Caveat). No build step.
- Two-frame logo animation (`logos/frame1.svg`, `frame2.svg`).
- 73 full-bleed backgrounds (`backgrounds/`) shuffled on scroll, swipe and click, with an accent colour that follows each change.
- Extras: post-it text for party info / message, parallax, logo shimmer, glitter particle rain, optional ambient audio toggle (`audio/ambient.mp3`).
- Links out: Mixcloud, Instagram, email.

## Brand Commitments

- **Binding:** the look is inspired by 80s/90s rave flyers and vintage stock photography (assets drawn from archives such as the Internet Archive). Future work keeps this identity.
- Name is written lowercase: "glitterball" (page title spaced as "g l i t t e r b a l l").
- Voice is warm and informal ("Stay tuned for our next date... xx").

## Evidence on Hand

- Logo artwork: `logos/frame1.svg`, `logos/frame2.svg`; favicons in `favicon/`.
- Background imagery: `backgrounds/` (73 images); older sets in `backgrounds - old/` and `backgrounds-original/`.
- Ambient track: `audio/ambient.mp3`.
- Recorded sets on Mixcloud (`mixcloud.com/_Glitterball_`).
- No testimonials, press, photos of the night, line-ups or attendance figures are in the repo. Do not invent them.

## Product Principles

1. The feeling comes first; the page should read as the night itself.
2. When a party is on, date, place, price and tickets must be findable in seconds on a phone.
3. Between parties, keep the door warm: a friendly message and the links to stay in touch.
4. Updating for a new party stays a two-minute edit Simon can do himself.
5. The rave-flyer / vintage-stock identity is the brand; extend it, don't replace it.
