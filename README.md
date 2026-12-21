# notankit404-dev.github.io

The personal portfolio of **Ankit** (`not_ankit`) — live at **https://notankit404-dev.github.io/**.

A single-file, dependency-free static site with an **Ink & Signal** design system:

- **Palette** — near-black `#08090A` surfaces, warm off-white `#EDEEE9` type, one signal-green accent `#B9FF3C`
- **Typography** — Space Grotesk (display), Inter (body), JetBrains Mono (labels, terminal)
- **Atmosphere** — flat ink surfaces and hairline borders, one signal accent, generous Space Grotesk display type. No glow, no gradient text, no drop shadows.
- **Mark** — the notankit404 zigzag in a signal-green rounded tile (header logo, favicon, Apple touch icon)
- **Motion** — GSAP 3 + ScrollTrigger + SplitText (vendored locally in `assets/vendor/`, no CDN):
  - blur-in hero headline: SplitText sharpens each of the 36 characters from `blur(≈12px)` + transparent to crisp, staggered 16ms left to right (`data-split="blur"`, 0.9s)
  - staggered hero entrance (status pill, meta, lead, pills, stack, rotating badge)
  - section headings animate in with SplitText wave / rise (`data-split="wave"`) and the contact heading sweeps through the lime accent
  - About paragraph fills word by word as you scroll — key words land in signal green
  - "What I do" cards stack on scroll; Work cards wipe in signal green from the bottom on hover, rotate their arrow and tilt in 3D; pill buttons are magnetic on fine pointers
  - two opposite-direction word marquees (pause on hover)
  - stats count up when they enter the viewport
  - real GitHub contribution graph (last 27 weeks on desktop, 17 on phones, fetched from the public jogruber contributions API with a fallback link) pops in square by square
  - scroll progress line; header hides on scroll down and returns on scroll up
  - stall failsafes so the hero and headings can never stay hidden if the render loop is throttled
  - full `prefers-reduced-motion` fallback to static content (SplitText and all GSAP motion skipped)
- **Accessibility** — skip link, signal-green focus rings, semantic landmarks, full-screen mobile menu with `aria-expanded` / Escape close, labelled icon-only controls, contrast-checked text
- **Responsive** — verified with no horizontal overflow from 320px through 1440px
- **SEO** — canonical URL, Open Graph + Twitter card metadata, 1200×630 share image, JSON-LD `Person` schema, SVG favicon and Apple touch icon

## Sections

| Section | What's inside |
| --- | --- |
| Hero | Status pill, blur-in headline, lead, pill buttons, stack line, rotating circular badge |
| Marquee | Two scrolling word rows in opposite directions |
| About | Word-by-word scroll-fill paragraph with lime key words |
| What I do | Four sticky stacking cards — Frontend, Mobile & PWA, Design, Platform |
| Work | not_ankit, wallwiddy, this site and a "More on GitHub" card with lime wipe hover + 3D tilt |
| Stats | 03 Builds · 03 Live · 02 Public repos · ∞ Ideas, counting up |
| GitHub | Profile card, real links, live contributions graph |
| Contact | Giant mailto email, copy email button, GitHub / live portfolio pills, social chips |

## Run locally

Open `index.html` in a browser — no build step, no install.

`package.json` only tracks `gsap` (installed with `npm install gsap`). The site itself loads the copies in `assets/vendor/`, which are byte-identical to `node_modules/gsap/dist/gsap.min.js`, `ScrollTrigger.min.js` and `SplitText.min.js` — no bundler, no CDN. `node_modules/` is git-ignored.

## Structure

```
index.html                # the whole site (HTML + CSS + vanilla JS)
favicon.svg               # signal-green tile with the notankit404 zigzag mark
preview.html              # redirects to / (the old preview URL)
package.json              # tracks gsap 3.15.1 (vendored files are copied from it)
assets/
  og.jpg                  # 1200×630 social sharing preview
  apple-touch-icon.png    # 180×180 home-screen icon
  vendor/
    gsap.min.js           # GSAP 3.15.1
    ScrollTrigger.min.js  # GSAP ScrollTrigger 3.15.1
    SplitText.min.js      # GSAP SplitText 3.15.1 (free since 3.13)
```

GSAP is free to use under the [GreenSock standard license](https://gsap.com/standard-license) (now free for everyone, including commercial work).

## Deploying

Pushed to `main`; GitHub Pages serves the repository root automatically.
