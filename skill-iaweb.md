# Skill Spec — Apply iaweb.dev Theme (NO content changes)

## Objective
- Adapt the existing site/app UI to match **iaweb.dev** visual theme and interaction feel.
- **CRITICAL CONSTRAINT:** Do **not** change the website content (text/copy), do **not** remove or add sections, and do **not** change the section order.  
  - Keep the same headings, paragraphs, labels, CTAs, and page structure.  
  - Only adapt **style, layout, spacing, typography, colors, components, and animations** to the iaweb.dev look.

## Reference (theme + behavior)
- Home: https://iaweb.dev/
- Service template example: https://iaweb.dev/services/developpement-web-apps/integrations-interconnexions/

## Non-negotiables
1) **Content must remain identical**
   - Same words, same order, same meaning, same CTAs.
   - Allowed: line breaks and responsive rearrangement ONLY if it does not alter meaning.
2) **Logo replacement**
   - Replace the current logo everywhere (header, footer, preloader if any, favicon/app icon if applicable) with the **logo file provided by the user**.
   - Do not recolor the logo unless the user logo file is explicitly provided in multiple variants. Prefer using the provided asset as-is.
3) **Theme match**
   - Dark premium background, high-contrast text, electric-blue accent consistent across buttons, links, highlights, focus states.
4) **Animations**
   - Smooth, subtle, performant; respect `prefers-reduced-motion`.

---

## Visual System (match iaweb.dev)
### Colors (targets — pull exact values from computed styles)
- `--bg-0`: near-black/navy main background
- `--bg-1`: slightly lighter panel background
- `--text-0`: white
- `--text-1`: muted gray for paragraphs
- `--border`: translucent white/gray (low alpha)
- `--primary`: electric blue accent
- `--primary-2`: darker blue for hover/active
- `--success/warn/error`: keep minimal; only if already present in content

### Typography
- Use a modern geometric/clean sans font (Inter/Manrope/Sora-like).
- Clear hierarchy:
  - H1: very large, bold, tight tracking
  - H2: strong, clean
  - Body: 16–18px, comfortable line-height
- Keep text crisp and readable on dark background.

### Layout & Spacing
- Container max-width: **1200–1280px** (desktop)
- Padding:
  - Mobile: 20–24px
  - Desktop: 32–48px
- Section spacing: 64–120px depending on density
- Cards radius: 16–24px
- Borders: 1px translucent, soft shadow on hover (subtle)

---

## Global Components (style-only adaptations)
### Header / Navigation
- Keep existing nav items and labels (no wording changes).
- Implement iaweb-like behavior:
  - Desktop: mega menu panel (if current site has dropdowns, restyle into grouped mega panel).
  - Mobile: full-screen overlay menu with “Close”, scroll lock, backdrop dim/blur.
- Add/keep a primary CTA button in header (same label as current content, do not rename).

### Buttons
- Primary:
  - electric-blue accent
  - hover: slightly brighter background, subtle glow, arrow/icon nudges right 4–6px
- Secondary:
  - outline/ghost on dark
  - hover: soft fill (low alpha)
- Focus ring: visible, accessible (blue)

### Cards
- Dark panels with slight contrast from background.
- Hover lift: 4–8px with smooth easing.
- Border brightens on hover; subtle shadow; optional image zoom.

### Tabs / Filters (if present)
- Keep current labels.
- Active state: blue underline/pill.
- Switch animation: fade out/in (200–300ms).

---

## Animation System (iaweb feel)
### Rules
- Respect `prefers-reduced-motion`:
  - Disable translate/scale/counters
  - Keep minimal opacity transition only
- Ease: `cubic-bezier(0.2, 0.8, 0.2, 1)`
- Durations:
  - micro: 200–300ms
  - section reveals: 500–800ms

### Scroll Reveal
- Use IntersectionObserver and `.is-visible`
- Default hidden:
  - opacity 0
  - translateY 12–20px
- Stagger children cards: 60–120ms

### Metrics Counters (only if already in content)
- If the existing site includes stats/metrics, animate count-up on first viewport entry.
- If not present, do not add new metrics.

### Preloader (only if already present)
- If a loader exists, restyle it with the new logo centered and fade-out on ready.

---

## Pages / Sections
- Keep all pages and sections exactly as they are (content and order).
- Apply the iaweb styling consistently:
  - Hero: large headline, short description, dual CTAs (if already present)
  - Proof/benefits blocks: clean typography, clear spacing
  - Services grid: cards with hover interactions
  - Projects/portfolio grid: tag pills + hover zoom + smooth filter transitions (if present)
  - Final CTA: big panel band with strong contrast

---

## Responsiveness
- Mobile:
  - single column
  - tabs become horizontally scrollable
  - menu overlay full screen
- Tablet:
  - 2-col grids
- Desktop:
  - 3–4 col grids where appropriate

---

## Performance & Accessibility
- Lazy-load images; prefer modern formats.
- Avoid heavy blur/shadows.
- Keyboard navigation works everywhere; focus visible.
- Color contrast meets accessibility on dark theme.

---

## Acceptance Checklist
- Content is **identical** (no copy edits, no reorder, no new sections).
- Theme matches iaweb.dev (dark + blue accent, premium spacing and typography).
- Menu overlay/mega menu interactions feel like iaweb.
- Buttons, cards, tabs have consistent hover/focus behavior.
- Scroll reveals are smooth and not heavy.
- Logo replaced everywhere using the user-provided asset.
