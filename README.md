# Aurai — Wellness Companion Landing Page

A single-page, light-theme landing page for Aurai, an always-on wellness companion built by clinicians.

## Stack

- Static HTML, no build step
- Tailwind via Play CDN (with `tailwind.config` set in `<head>` for custom fontFamily)
- Google Fonts: Inter (400, 500)
- Askan Light via onlinewebfonts
- Lenis 1.1.20 for smooth scrolling (CDN, deferred)
- All animations driven by `IntersectionObserver` and CSS `animation-timeline: view()` — no animation libraries

## Sections

1. **Hero** — full-viewport video, nav pill, headline, email form
2. Practice — clinical credibility
3. Manifesto — scroll-linked display
4. Method — asymmetric bento (1 feature + 2 stacked)
5. Moments — sticky text + 5 stacked moment cards
6. Marquee — single permitted horizontal word strip
7. What Aurai is not — 3 honest contrast cards
8. Evidence — 4 stat tiles + practitioner quote
9. Privacy + CTA — principles list + email form
10. Closing — display line + footer

## Design system

- Single white background across all sections (`#ffffff`)
- Glass panels via `backdrop-filter: blur(24px) saturate(160%)` on a translucent white surface
- Askan Light serif for display, Inter for body
- Ink tokens in CSS custom properties (`--ink`, `--ink-soft`, `--ink-mute`, `--ink-faint`)

## Local development

```bash
python -m http.server 8000
# open http://localhost:8000
```

Any static file server works. There is no build step.

## Accessibility

- `prefers-reduced-motion` honored at every motion layer (reveals, marquee, Lenis init)
- `:focus-visible` rings on every interactive element (white in the hero, ink everywhere else)
- Reload always returns to the top of the hero (`history.scrollRestoration = 'manual'`)
