# Skill Spec — iaweb.dev Style in LIGHT MODE (NO content changes)

## Objective
- Restyle the existing website/app to match **iaweb.dev** section composition + card styles, but in **Light Mode**.
- **CRITICAL CONSTRAINT:** Do **not** change any content (no copy edits), do not add/remove sections, and do not change the section order.
- Only change: **theme, colors, typography, spacing, layout, components styling, and animations**.

## Reference (visual + section patterns)
- Home: https://iaweb.dev/
- Service template: https://iaweb.dev/services/developpement-web-apps/integrations-interconnexions/

---

## Non‑negotiables
1) **Content remains identical**
   - Same words, same CTAs, same order.
2) **Logo replacement**
   - Replace the logo everywhere (header/footer/preloader/favicon if applicable) with the provided user logo asset.
3) **LIGHT MODE**
   - The default UI background is light (white/off‑white).  
   - Dark navy can be used only as an accent band for 1–2 highlight sections (optional), but the overall site must read as light mode.
4) **Animations**
   - Subtle, smooth, performant; respect `prefers-reduced-motion`.

---

## Light Theme Design Tokens (targets — confirm via computed styles once implemented)
Use these as starting targets; adjust slightly to match iaweb feel while staying light.

### Core
- `--bg-0`: #F7F9FC (page background)
- `--bg-1`: #FFFFFF (cards/panels)
- `--bg-2`: #EEF3FF (soft tinted section background)
- `--text-0`: #0B1220 (main text)
- `--text-1`: #4B5B73 (muted text)
- `--border`: rgba(11, 18, 32, 0.10)
- `--shadow`: 0 12px 30px rgba(11, 18, 32, 0.10)

### Brand Accent (iaweb-like blue)
- `--primary`: #1E5BFF
- `--primary-2`: #1848CC
- `--primary-soft`: rgba(30, 91, 255, 0.10)

### Optional Dark Band (accent only)
- `--band-bg`: #0B1530
- `--band-text`: #FFFFFF
- `--band-muted`: rgba(255, 255, 255, 0.75)

---

## Typography (clean, modern)
- Font: Inter/Manrope/Sora-like (pick one, consistent).
- H1: big, bold, tight tracking
- H2: strong hierarchy
- Body: 16–18px, line-height 1.5–1.7

---

## Layout & Spacing (iaweb rhythm)
- Container max width: 1200–1280px
- Padding:
  - Mobile: 20–24px
  - Desktop: 32–48px
- Section spacing: 72–120px
- Card radius: 18–24px
- Use airy spacing and clear alignment.

---

## Component Styling (match iaweb cards/sections, but light)

### Header
- Light header (transparent or white) with subtle bottom border.
- Primary CTA button in blue (keep existing label).
- Mobile menu: full-screen overlay with close + backdrop; light overlay with slight blur.

### Buttons
- Primary: blue filled, rounded, strong contrast
  - Hover: slightly darker + subtle glow
  - Optional arrow icon shifts right 4–6px (if icon already exists)
- Secondary: outline/ghost with blue border/text
  - Hover: soft blue tint background
- Focus ring: visible (blue), accessible

### Cards (core visual identity)
- White card on off-white bg:
  - Border: 1px `--border`
  - Shadow: soft `--shadow`
  - Hover: lift 4–8px + shadow increases slightly
  - Title strong, body muted
- “Colored metric cards” (if a metrics/stats section already exists):
  - Use 4 cards with different soft gradients/tints (blue/purple/teal/red style)
  - Keep the existing numbers/text exactly; only the card style changes

### Logos Row (if present)
- Put logos in a clean row with subtle separators.
- Optional gentle grayscale → color on hover.

### Services / Feature Blocks (if present)
- Use an iaweb-like “stacked cards list” pattern:
  - Left: thumbnail/visual
  - Right: title + short description + chevron/plus
  - Alternating soft pastel backgrounds per card (very light tints)

### Portfolio / Projects (if present)
- Use clean project cards:
  - Tag pills (rounded, small, subtle border)
  - Hover: image zoom 1.03–1.06 + overlay gradient

### Highlight Band (optional, only if you already have a CTA/feature section)
- You may restyle **one** existing section into a dark navy band (like iaweb’s mid-page highlight),
  but do **not** add a new section and do not move sections.
- Inside band:
  - text white
  - primary CTA stays blue
  - image sits right on desktop, stacked on mobile

### Footer
- Light footer with clear columns; optional top divider.
- Newsletter input: rounded, white field, subtle border.

---

## Animations (iaweb feel)
- Ease: `cubic-bezier(0.2, 0.8, 0.2, 1)`
- Micro transitions: 200–300ms
- Section reveal: 500–800ms
- Scroll reveal:
  - hidden: opacity 0 + translateY(14px)
  - visible: opacity 1 + translateY(0)
  - stagger children 80–120ms
- Tabs/filters transitions (if present): cross-fade 200–300ms
- Counters (only if metrics already exist): count-up once on first viewport entry

### Reduced motion
- If `prefers-reduced-motion: reduce`:
  - disable translate/scale, counters
  - keep simple opacity fades only

---

## Responsiveness
- Mobile: single column; large type scales down; tabs become horizontal scroll.
- Tablet: 2 columns grids.
- Desktop: 3–4 columns where appropriate.

---

## Acceptance Checklist
- Site is clearly **Light Mode** (off-white background, dark text).
- Content is identical: no text changes, no section reorder, no additions/removals.
- Cards/sections match iaweb composition style (rounded, airy, modern) but light.
- Header + CTAs + hover/focus states consistent.
- Animations are subtle and performant.
- Logo replaced everywhere with provided asset.
