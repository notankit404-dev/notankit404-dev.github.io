# notankit404-dev.github.io

The personal portfolio of **Ankit** (`not_ankit`) — live at **https://notankit404-dev.github.io/**.

A single-file, dependency-free static site with a **dark neon / futuristic** design system:

- **Palette** — deep space navy `#05060D`, electric cyan `#22D3EE`, blue `#4D8DFF`, violet `#8B5CF6`, pink `#E879F9`
- **Typography** — Space Grotesk (headings), Inter (body), JetBrains Mono (labels & terminal)
- **Atmosphere** — drifting aurora orbs, a fading perspective grid, glass HUD panels and gradient-glow borders
- **Motion** — scroll-triggered reveals via `IntersectionObserver`, gradient shimmer, marquee ticker, active-nav highlighting; all disabled for `prefers-reduced-motion`
- **Accessibility** — skip link, visible cyan focus rings, semantic landmarks, `aria-current` navigation, high-contrast text
- **Responsive** — tuned for 375px, 680px, 1020px and 1440px
- **SEO** — canonical URL, Open Graph + Twitter card metadata, 1200×630 share image, JSON-LD `Person` schema, SVG favicon and Apple touch icon

## Sections

| Section | What's inside |
| --- | --- |
| Hero | Status pill, gradient headline, glass HUD terminal with live stats |
| Work | 3 selected builds — not_ankit, wallwiddy and this site's source |
| Now | What I'm building, learning and studying |
| About | Story, location, focus and availability |
| Journey | Learning path with honest status labels (shipped / live / learning) |
| Skills | Frontend, Mobile & PWA, Design, Platform + currently-learning strip |
| Contact | Email with copy button, GitHub, live portfolio and social links |

## Run locally

Open `index.html` in a browser — no build step, no dependencies.

## Structure

```
index.html                # the whole site (HTML + CSS + tiny JS)
favicon.svg               # neon gradient "A" monogram
assets/
  og.jpg                  # 1200×630 social sharing preview
  apple-touch-icon.png    # 180×180 home-screen icon
```

## Deploying

Pushed to `main`; GitHub Pages serves the repository root automatically.
