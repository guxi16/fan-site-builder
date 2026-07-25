---
name: fan-site-builder
description: Build elegant single-page celebrity/artist fan sites with responsive design. Use when user asks to create a fan page, idol portrait site, celebrity showcase, or similar personal tribute website. Provides structure template, CSS patterns for cinematic layout, interactive effects, mobile adaptation, and GitHub Pages deployment.
agent_created: true
---

# Fan Site Builder

Build elegant single-page celebrity/artist/portrait tribute websites with cinematic aesthetics.

## When to Use

Invoke when the user asks to:
- Create a fan page or idol site
- Build a celebrity showcase
- Make a portrait/tribute website
- Any similar single-page visual storytelling project

## Page Structure

A typical fan site follows this single-page layout (top to bottom):

1. **Hero** — Full-screen portrait with blur bg, artist name, tagline (mouse parallax optional)
2. **Gallery** — Photo grid with pull quotes interspersed
3. **Timeline / Filmography** — Chronological work showcase with cards
4. **Quote Banner** — Emotional pull quote as section divider
5. **About** — Brief bio with portrait background
6. **Video** (optional) — Embed Bilibili/YouTube performance
7. **Footer** — Social links + copyright

## Key CSS Techniques

### Responsive Photo Grid (Desktop → Mobile)

Desktop: 12-column irregular masonry grid with varied spans.
Mobile: Single-column or 2-column, all photos full-width.

```css
/* Desktop */
.portrait-grid { grid-template-columns: repeat(12, 1fr); }

/* Mobile */
@media (max-width: 767px) {
  .portrait-grid { grid-template-columns: repeat(2, 1fr); }
  .p-card { grid-column: 1 / -1; aspect-ratio: 3 / 4; }
}
```

### Section Blending (Seamless Transitions)

To prevent hard boundaries between sections:
- Match adjacent section background colors exactly
- Use `mask-image: linear-gradient(...)` to fade image edges
- Add gradient overlays (`::before`/`::after`) at section boundaries

### Quote Cards in Photo Grids

Embed pull-quote cards within the photo grid using `grid-column: 1 / -1` on mobile. Style with glassmorphism (backdrop-filter + rgba bg) and a subtle gold accent for visual distinction.

### Timeline Layout

Desktop: Left-right alternating S-curve with CSS grid (`grid-template-columns: 1fr 40px 1fr`).
Mobile: Single column, all left-aligned (`grid-template-columns: 36px 1fr`).

### Interactive Effects

For cinematic feel, add sparingly:
- **Mouse parallax**: Translate hero background on mousemove (use outer wrapper + CSS animation on inner element to avoid conflicts)
- **Hover glow**: Sweeping linear-gradient on `::before` pseudo-element, driven by `@keyframes` animation (NOT CSS transition, to prevent hover-leave artifacts)
- **Scroll reveal**: Use `IntersectionObserver` with staggered `transitionDelay` for timeline items

### Hover vs Touch

Always disable hover effects on mobile. Use `@media (max-width: 767px)` to reset all `:hover` states.

## Mobile Adaptation Checklist

When adapting for mobile (`@media (max-width: 767px)`):
- [ ] Grid: 12-col → 2-col or single column
- [ ] Quote cards: span full width, compact height (max-height: 100-120px)
- [ ] Timeline: S-curve → straight single column
- [ ] Disable all hover effects
- [ ] Hide performance-heavy elements (particle animations)
- [ ] Ensure tap targets ≥ 44px
- [ ] Make timeline descriptions always visible (no hover)
- [ ] Shrink hero, navigation, footer text
- [ ] Vertical writing mode (writing-mode: vertical-rl) → horizontal on mobile

## Deployment

### GitHub Pages (Recommended)

1. Create public repo on GitHub
2. Ensure `index.html` is at repo root
3. Upload all files (HTML, photos/, music/)
4. Settings → Pages → Source: main branch, root folder → Save
5. Site live at `https://<username>.github.io/<repo>/`

### Common Pitfalls

- Files in subfolder: dragging folder into GitHub creates nested directory → Pages won't find `index.html`. Upload CONTENTS of folder, not folder itself.
- `@keyframes` inside `@media`: allowed but may cause render issues in some viewers. Prefer keeping `@keyframes` at global scope.
- Music autoplay: blocked by Chrome/Safari without user interaction. Use visual hint (pulse animation on player button) when autoplay fails.

## Design Philosophy

Keep the aesthetic understated and cinematic. "Misty blue narrative" works well: deep navy blues, muted grays, a single warm accent (gold) for pull quotes. Avoid flashy effects; let the photography and typography carry the emotion.
