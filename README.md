# Halsey & Pace

A from-scratch Next.js / React rebuild of the Halsey & Pace qualitative
research agency site. Built per the original brief's structure (hero, about,
services, methodology, global reach, case studies, testimonials, contact),
but with the visual direction pushed away from the brief's most generic asks
— electric blue, glassmorphism, a literal particle globe — toward a warmer,
editorial "field research" aesthetic.

## Design system

- **Palette** — warm paper (`#F5F2EC`) and near-black ink (`#15140F`)
  instead of cold charcoal/white; a rust accent (`#C9461C`) instead of
  electric blue; a muted sage (`#7A8B7F`) for secondary structure.
- **Type** — an editorial high-contrast serif for display (Fraunces),
  a humanist sans for body copy (Inter), and a monospace for the recurring
  "field-note" annotation tags (JetBrains Mono).
- **Signature motif** — instead of glassmorphism panels and a particle
  globe, the site uses a recurring field-note / annotation device: the hero
  opens with fragments of observational research notes transcribing in
  before resolving into the headline, and the same mono-tag system recurs
  as section labels, margin notes, and map dispatches throughout.

## Running locally

```bash
npm install
npm run dev
```

## Fonts — read before you ship

`app/layout.tsx` ships with `next/font/google` (Fraunces, Inter, JetBrains
Mono) **commented out**. This project was built in a sandbox with no
network access to `fonts.googleapis.com`, and `next/font/google` fails the
build itself (not just the font load) when it can't fetch — there's no
graceful degradation for that case. `globals.css` already has matching
system-stack fallbacks wired up via `var(--font-display, ...)` etc., so the
page renders correctly as-is, just with system fonts standing in for the
real typefaces.

On your machine, with normal internet access:

1. Open `app/layout.tsx`.
2. Uncomment the `next/font/google` import and the three font calls.
3. Uncomment the `className` line on `<html>` that includes the font
   variables, and remove the plain `className="h-full antialiased"` line
   beneath it.

Nothing else needs to change — `globals.css` will pick up the real fonts
automatically once those CSS variables exist.

## Structure

```
app/
  layout.tsx        — root layout, metadata, font setup (see above)
  globals.css        — design tokens (color, type, easing), base styles
  page.tsx            — assembles all sections
  sections/           — one file per page section
components/
  Nav.tsx             — header with animated underline links
  FieldCursor.tsx     — custom cursor with context-aware annotation labels
  MagneticButton.tsx  — magnetic-hover CTA button
  RevealText.tsx      — line-reveal-on-scroll text wrapper
  FadeIn.tsx          — generic fade/scale-in-on-scroll wrapper
  Counter.tsx         — animated count-up statistic
  FieldTag.tsx        — recurring mono annotation tag
  SmoothScrollProvider.tsx — Lenis smooth-scroll setup (respects
                              prefers-reduced-motion)
```

## Notes

- Reduced motion is respected throughout (Lenis is skipped entirely, the
  cursor is disabled, and a global CSS rule collapses animation/transition
  durations) per `prefers-reduced-motion: reduce`.
- The custom cursor and magnetic buttons are skipped on touch/coarse
  pointers (`pointer: fine` media check).
- Case-study visuals and the world map are abstract SVG, not stock photography
  or real cartography — generated to match the palette rather than sourced.
