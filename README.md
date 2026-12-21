# notankit404-dev.github.io

The personal portfolio of **Ankit** (`not_ankit`) — live at **https://notankit404-dev.github.io/**.

A single-file, dependency-free static site with an **Ink & Signal** design system:

- **Palette** — near-black `#08090A` surfaces, warm off-white `#EDEEE9` type, one signal-green accent `#B9FF3C`
- **Typography** — Space Grotesk (display), Inter (body), JetBrains Mono (labels, terminal)
- **Atmosphere** — hairline grid fading from the top, fine film grain, flat ink panels with 1px hairlines. No glow, no gradient text, no neon.
- **Motion** — GSAP 3 + ScrollTrigger + SplitText (vendored locally in `assets/vendor/`, no CDN):
  - blur-in hero headline: SplitText sharpens each of the 36 characters from `blur(≈12px)` + transparent to crisp, staggered 16ms left to right (`data-split="blur"`, 0.9s)
  - staggered hero entrance (status pill, eyebrow, lead, actions, stack) and snapshot panel
  - numbers count up in the snapshot panel
  - section reveals on scroll
  - SplitText character motion on headings — the [React Bits SplitText](https://reactbits.dev/text-animations/split-text) behaviour ported to vanilla JS (`data-split`, `data-split-hover`, `data-split-accent`): wave/rise/fade/blur/flip/pop/skew entrances, sweep-in accent colour, and spring-based `lift` / `wave` hover on fine pointers. The hero uses `blur` + hover `lift`; section headings use `wave`
  - scroll progress line
  - a stall failsafe so the hero can never stay hidden if the render loop is throttled
  - full `prefers-reduced-motion` fallback to static content (SplitText is skipped entirely)
- **Accessibility** — skip link, signal-green focus rings, semantic landmarks, `aria-current` navigation, labelled icon-only controls, contrast-checked text
- **Responsive** — verified with no horizontal overflow from 320px through 1440px
- **SEO** — canonical URL, Open Graph + Twitter card metadata, 1200×630 share image, JSON-LD `Person` schema, SVG favicon and Apple touch icon

## Sections

| Section | What's inside |
| --- | --- |
| Hero | Status pill, blur-in headline, terminal snapshot panel with live stats |
| Work | 3 builds — not_ankit, wallwiddy and this site (with a design-token preview) |
| Now | What I'm building, learning and studying |
| About | Story, location, focus and availability |
| Journey | Learning path with honest status labels (shipped / live / learning) |
| Skills | Frontend, Mobile & PWA, Design, Platform + currently-learning strip |
| Contact | Email with copy button, GitHub, live portfolio and social links |

## Run locally

Open `index.html` in a browser — no build step, no install.

`package.json` only tracks `gsap` (installed with `npm install gsap`). The site itself loads the copies in `assets/vendor/`, which are byte-identical to `node_modules/gsap/dist/gsap.min.js`, `ScrollTrigger.min.js` and `SplitText.min.js` — no bundler, no CDN. `node_modules/` is git-ignored.

## Structure

```
index.html                # the whole site (HTML + CSS + tiny JS)
favicon.svg               # signal-green "A" mark
preview.html              # alternate layout preview (noindex, not linked from the live site)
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
