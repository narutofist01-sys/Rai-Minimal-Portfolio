# Portfolio Redesign — Minimal & Human-Crafted

## What Changed

Your portfolio has been completely redesigned from a "vibe-coded" neon aesthetic to a **minimal, warm, human-crafted design** that looks like a real developer made it — not an AI.

### Before (Problems)
- ❌ Glowing purple blobs and particle fields
- ❌ Animated vines with flowers on the sides
- ❌ Floating code snippets scattered everywhere
- ❌ VS Code status bar at the bottom
- ❌ 3D tilting project cards
- ❌ Neon purple/fuchsia color scheme
- ❌ Corner "sticky notes" with tape effects
- ❌ Flashy boot loader animation
- ❌ Gradient scroll progress bar
- ❌ Too many competing animations

### After (Solutions)
- ✅ Clean neutral dark theme (warm grays, no neon)
- ✅ Subtle noise texture overlay for depth
- ✅ Minimal pill-shaped navigation
- ✅ Simple fade-up entrance animations
- ✅ Proper typography hierarchy
- ✅ Lots of whitespace and breathing room
- ✅ Refined borders and cards
- ✅ Clean hover states (no glows)
- ✅ Professional but personal tone
- ✅ Instant load (no splash screen)

## Design Philosophy

**Inspired by:** Personal developer blogs, Vercel's minimal aesthetic, human-crafted portfolios

**Colors:**
- Background: Very dark gray (not pure black)
- Text: Soft white (not harsh)
- Muted: Medium gray for secondary text
- Accents: Subtle, no neon

**Typography:**
- Sans: Inter (clean, readable)
- Mono: JetBrains Mono (for labels, not overused)
- Serif: Instrument Serif (for the italic "fix them")

**Animation:**
- Smooth scroll with Lenis
- Subtle fade-up on sections
- Number counters animate on scroll
- Minimal hover states
- No unnecessary motion

## File Changes

### Core Files Modified
1. **src/index.css** — Complete rewrite: removed purple theme, glows, custom animations. Added noise texture, neutral palette.
2. **src/App.tsx** — Complete rewrite: removed all decorative components (particles, vines, status bar, stickers, code notes). Clean single-page layout with proper sections.
3. **src/components/LanyardCard.tsx** — Updated to match minimal aesthetic
4. **index.html** — Updated fonts, removed video preload
5. **src/main.tsx** — Removed flashy console styling
6. **src/components/BootLoader.tsx** — Removed (now a no-op)
7. **src/pages/not-found.tsx** — Updated to match new design
8. **vite.config.ts** — Simplified, removed Replit-specific plugins
9. **package.json** — Cleaned up dependencies, removed three.js, removed catalog: references

### What Was Removed
- Background video (hero now has simple dark background)
- Particle field system
- Glowing vines decoration
- Floating code snippets
- Corner stickers
- VS Code status bar
- 3D tilt effects on cards
- Boot loader animation
- All glow effects and shadows
- Gradient text (except the subtle hero italic)

### What Stayed
- All your content (bio, projects, skills, contact info)
- Discord presence via Lanyard
- Smooth scrolling
- Section structure (about, projects, stack, contact)
- Mobile responsive design
- Animated stat counters

## Running the Site

**Development:**
```bash
npm run dev
```
Server: http://localhost:5173

**Build for production:**
```bash
npm run build
```
Output: `dist/public/`

**Preview production build:**
```bash
npm run serve
```

## The Result

Your portfolio now looks like it was carefully crafted by a real developer who cares about design — not generated or "vibe-coded". It's:

- **Professional** but still personal
- **Minimal** but not boring  
- **Animated** but not distracting
- **Dark** but not harsh
- **Modern** but timeless

The content shines through without competing with flashy effects. Every detail feels intentional.

---

**Live at:** http://localhost:5173 (dev server running)
