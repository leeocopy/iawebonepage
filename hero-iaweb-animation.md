# Hero Section Spec — Match iaweb.dev animation (Light)

Target
- Apply this to the FIRST section that contains the headline:
  “Votre présence en ligne, enfin rentable.”
- Keep the text EXACTLY as-is. Only style + animate.

Layout
- Section height: min-height 92vh (desktop), auto on mobile with large bottom padding for the visual.
- Centered content block:
  - Top small label (uppercase, blue): optional if already exists in content.
  - H1: large bold, tight tracking.
  - Subtitle: muted, max-width ~ 720px.
  - CTA row: two buttons centered with 12–14px gap.

Background
- Light gradient like iaweb:
  - base: off-white (#F7F9FC)
  - subtle radial/linear wash to very light blue (#EEF3FF) near center/top.
- No heavy patterns; keep clean.

Buttons (iaweb feel)
- Primary: blue filled (e.g., #1E5BFF), rounded pill, arrow/icon nudges right on hover.
- Secondary: soft blue tint background, blue text, rounded pill.
- Micro transitions: 200–250ms, ease cubic-bezier(0.2, 0.8, 0.2, 1).

Hero Visual (the “cards collage”)
- A collage container anchored to the bottom of the hero:
  - position: relative (hero) + absolute child (collage)
  - bottom: -40px to -80px (so it “breaks” the fold like iaweb)
  - width: 100%
  - height: 360–460px (desktop), 260–320px (mobile)
  - overflow: hidden
  - pointer-events: none (so it never blocks clicks)

Cards styling
- 5–7 rounded cards (radius 22–28px) with bold repeated word pattern:
  - Blue “DESIGN”
  - Pink “DÉVELOPPEMENT”
  - Yellow “AUTOMATISATION”
  - Teal “PERFORMANCE”
  - Red “STRATÉGIE”
- Each card has:
  - background color
  - big repeated text at low opacity (like 20–35%)
  - optional cut-out objects/hands on top (PNG) for depth
  - subtle shadow: 0 14px 35px rgba(11,18,32,0.12)

Animation (match the video)
1) Entrance (on load)
- Collage fades in + slides up:
  - from: opacity 0, translateY(26px), scale(0.98)
  - to: opacity 1, translateY(0), scale(1)
  - duration: 700–900ms, ease-out

2) Infinite drift loop (per-card)
- Each card runs a slow “float” animation:
  - translateX: ±20–60px
  - translateY: ±10–26px
  - rotate: -10deg to +10deg
  - duration: 6–12s (different per card)
  - direction: alternate, iteration: infinite
- Stagger start delays (0–1.5s) so it feels organic.

3) Optional parallax (nice-to-have)
- On mouse move, apply small parallax to the entire collage:
  - max translate: 8–14px
  - deeper layers move less, front layers move more
- On mobile: disable parallax.

Reduced motion
- If prefers-reduced-motion:
  - disable drift + parallax
  - keep only a simple fade-in

Implementation hint (no framework lock)
- Use IntersectionObserver for “entered” state if needed.
- Use CSS keyframes for drift (preferred for performance) OR GSAP timeline.
