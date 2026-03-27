# Project Handoff — The Calgary Grille Website

## Project Overview
- **Client:** The Calgary Grille
- **Business type:** Upscale/luxury steakhouse restaurant
- **Location:** 123 Stephen Avenue SW, Calgary, Alberta T2P 1C5 (51.0447° N, 114.0719° W)
- **What was built:** A complete 3-page restaurant website — Homepage, Menu page, and Reservations & Contact page
- **Current status:** Built and functional as static HTML/CSS/JS files. Ready for client review. Not yet deployed to a live server.

---

## File Structure

```
calgary-grille-website/
├── index.html               — Homepage: hero, about section, featured dishes gallery, footer
├── menu.html                — Menu page: page hero, 4 menu categories (Starters, Mains, Sides, Desserts)
├── reservations.html        — Reservations page: booking form, contact info, hours, map placeholder
├── HANDOFF.md               — This file
├── NOTES.md                 — Session notes and next steps
├── design-2a9bcbd5-c967-4891-a69f-ef3ab6ea18f9.html  — Source design file A (Variant export)
└── design-49ebbc79-0f73-41d7-baa2-6e5f35a5bcc0.html  — Source design file B (Variant export)
```

---

## Design System

### Color Palette (extracted from both Variant source files)

| Variable | Hex / Value | Usage |
|---|---|---|
| `--bg` | `#000000` | Page base background |
| `--bg-surface` | `#0a0a0a` | Section backgrounds (about, reservations form) |
| `--bg-elevated` | `#111111` | Card backgrounds, form fields (now overridden to `#1a1a1a`) |
| `--gold` | `#d4af37` | Primary accent — logo, borders, hover states, prices |
| `--gold-muted` | `#8c734b` | Secondary gold — nav button border, image borders, tags |
| `--gold-dim` | `rgba(212,175,55,0.4)` | Number watermarks on gallery cards |
| `--gold-hair` | `rgba(212,175,55,0.15)` | Hairline borders throughout |
| `--amber` | `#ff6b1a` | Ambient glow in hero sections |
| `--amber-glow` | `#b84e14` | Secondary amber for radial gradients |
| `--crimson` | `#2a0808` | Deep shadow in amber radial gradients |
| `--text` | `#e8e3d8` | Primary body text |
| `--text-muted` | `#8a857d` | Secondary text, descriptions, labels |
| `--text-ghost` | `#4a453e` | Faint text — coordinates, established date |
| Form fields | `#1a1a1a` | Input background (set directly, not via variable) |

### Font Families

| Font | Source | Weight(s) | Where Used |
|---|---|---|---|
| Cormorant Garamond | Google Fonts | 300, 400, 600, italic variants | Section headings, display titles, CG. logomark, footer logo, drop-cap, dish names on gallery |
| Montserrat | Google Fonts | 300, 400, 500, 700 | Navigation, body text, t-micro labels, hero title (700), form elements, buttons |

**Typography hierarchy:**
- Hero title inside frame: Montserrat 700, uppercase, `letter-spacing: 0.3em`
- Section headings (About title, gallery title, category titles): Cormorant Garamond 300, `clamp()` sizing
- Page sub-hero titles: Montserrat 700, uppercase, `letter-spacing: 0.35em`
- `.t-micro` labels: Montserrat 500, `0.62rem`, uppercase, `letter-spacing: 0.22em`
- `.t-nav` links: Montserrat 400, `0.7rem`, uppercase, `letter-spacing: 0.15em`
- Body/descriptions: Montserrat 300, `0.86–0.88rem`, `line-height: 1.85–1.9`

### Spacing Conventions

| Variable | Value | Usage |
|---|---|---|
| `--pad` | `4vw` | Global horizontal padding on all sections |
| `--max` | `1600px` | Max content width (`.wrap` container) |
| `--nav-h` | `88px` | Navigation bar height (used for offset on inner pages) |
| Section padding | `8–10rem 0` | Vertical padding on major sections |
| Gallery gap | `12px` | Between all gallery cards |
| Grid gap | `8vw` | Between image and text in about section |

### CSS Custom Properties (defined in `:root` on each page)

All three pages share identical `:root` variable definitions. Each page is fully self-contained — there is no shared CSS file. Variables are inlined in each HTML file's `<style>` block.

```css
:root {
  --bg: #000000;
  --bg-surface: #0a0a0a;
  --bg-elevated: #111111;
  --gold: #d4af37;
  --gold-muted: #8c734b;
  --gold-dim: rgba(212,175,55,0.4);
  --gold-hair: rgba(212,175,55,0.15);
  --amber: #ff6b1a;
  --amber-glow: #b84e14;
  --crimson: #2a0808;
  --text: #e8e3d8;
  --text-muted: #8a857d;
  --text-ghost: #4a453e;
  --font-serif: 'Cormorant Garamond', serif;
  --font-sans: 'Montserrat', sans-serif;
  --ease: cubic-bezier(0.16, 1, 0.3, 1);
  --pad: 4vw;
  --max: 1600px;
  --nav-h: 88px;
}
```

---

## Key Design Decisions

### Source Designs
Two HTML mockup files were exported from Variant and provided as the design brief:
- **design-2a9** (stark/architectural, cool gold on ultra-dark): the older, more minimal design
- **design-49e** (cinematic/warm, amber glows, serif typography): the newer, more atmospheric design

### What Came From design-2a9
- **Hero treatment**: centered title inside a `2px solid gold` rectangular frame with corner notch decorations, food photography background at `opacity: 0.42`, radial gradient overlay darkening the edges
- **Established date**: MMXIV displayed above the frame in `.t-micro` style
- **Coordinates**: Fixed to bottom-right corner on all three pages (`51.0447° N / 114.0719° W`)
- **Spaced uppercase lettering**: Montserrat 700 with `letter-spacing: 0.3em` for the hero title
- **About section layout**: Image left with offset gold border decoration, text right with gold left-border divider

### What Came From design-49e
- **Navigation**: `CG.` logomark in Cormorant Garamond gold, horizontal nav links, outlined RESERVATIONS button with bottom-up fill animation on hover
- **Color palette**: Warmer blacks (`#000`, `#0a0a0a`), amber glow system (`#ff6b1a`, `#b84e14`), muted gold `#8c734b`
- **Ambient hero glow**: Radial gradient with amber core, `mix-blend-mode: screen`, `filter: blur(80px)`
- **Gallery hover effect**: `scale(1.04)` zoom + opacity `0.75 → 1` (brighten), `transition: 1.5s cubic-bezier(0.16, 1, 0.3, 1)`
- **Typography hierarchy**: Cormorant Garamond for all display/section headings, drop-cap style in about section
- **Footer**: Centered layout with Cormorant Garamond large logomark
- **Button animation**: `scaleY(0 → 1)` fill from bottom, `cubic-bezier(0.16, 1, 0.3, 1)` easing

### Decisions Made During Build
- **Gallery layout**: Converted from design-49e's asymmetric staggered grid (3 cards) to a uniform 2×2 grid with fixed `480px` height at client request — ensures consistent sizing and hover behavior
- **Dark overlay on gallery images**: Added `rgba(10,6,4,0.38)` with `mix-blend-mode: multiply` over all gallery images to unify images with different natural tones into the same warm-dark world
- **Form fields**: Background set to `#1a1a1a` (brighter than `--bg-elevated`) with gold hairline border that brightens on focus — improves legibility while maintaining premium feel
- **Hero opacity**: Raised from initial `0.28` to `0.42` so food photography is recognizable, not just a texture
- **Scroll reveal**: All major sections use IntersectionObserver to fade+slide in on scroll (`opacity: 0 → 1`, `translateY(24px → 0)`)
- **Nav behavior**: On homepage, nav starts with gradient (transparent bottom) and transitions to solid black on scroll. On menu/reservations pages, nav is always solid since there is no full-height hero behind it

---

## Features and Interactions

### Navigation
- **Fixed position** on all pages, sits above all content
- **Scroll behavior** (homepage only): Adds `.scrolled` class at 60px scroll — triggers solid background + `backdrop-filter: blur(16px)` + gold hairline border
- **Active state**: Current page link is colored `--gold`
- **Button hover**: `btn-reserve` uses CSS `::before` pseudo-element with `scaleY(0→1)` from bottom, background fills to `--gold-muted`, text color inverts to black
- **Mobile hamburger**: Appears below 640px. Three-line icon animates to × on open. Reveals full-width overlay menu. Closes on any link click.

### Hero (index.html)
- Food photo background at `opacity: 0.42`
- Radial gradient overlay: `transparent center → rgba(0,0,0,0.95) edges`
- Amber glow: radial gradient with `mix-blend-mode: screen`, `filter: blur(80px)`, positioned behind the frame
- Scroll indicator: animated line pulses with `scaleY` keyframe animation

### Gallery — Featured Dishes (index.html)
- **Grid**: 2 columns × 2 rows, `gap: 12px`, each card `height: 480px`
- **Image fill**: `object-fit: cover`, `object-position: center` — images always fill regardless of natural ratio
- **Toning overlay**: `::after` on `.g-img-wrap` with `mix-blend-mode: multiply` — darkens bright images, unifies tones
- **Hover zoom**: `transform: scale(1.04)`, transition `1.5s var(--ease)`
- **Hover brighten**: `opacity: 0.75 → 1`, same transition
- **Hover text reveal**: `.g-info` positioned `absolute; bottom: 0` inside the card, slides up `translateY(10px → 0)` + `opacity: 0 → 1` over `0.7s`
- **Number watermarks**: Cormorant Garamond, `--gold-dim` color, `top: 0.8rem; right: 1rem` inside card, `z-index: 8`
- **Badges** (Signature / Reserve): `backdrop-filter: blur(4px)`, gold text, `top: 1rem; left: 1rem`, `z-index: 8`
- **z-index stack**: image = 1, toning overlay = 2, badge/number = 8, hover text = 10

### About Section (index.html)
- Drop-cap: first letter of paragraph, Cormorant Garamond, `5rem`, gold, `float: left`
- Stats row (Wood / Aging / Capacity): separated by gold hairline vertical borders
- Image: offset gold border decoration via `::after` pseudo-element

### Scroll Reveal (all pages)
- Uses `IntersectionObserver` with `threshold: 0.06–0.08`
- Elements with `.reveal` class: `opacity: 0`, `transform: translateY(24px)` → `.vis` adds `opacity: 1`, `translateY(0)`
- Stagger delays: `.d1` = 0.1s, `.d2` = 0.2s, `.d3` = 0.3s

### Menu Page (menu.html)
- 4 categories: Starters, Mains, Sides, Desserts
- Featured dishes (with photo): image has same `scale(1.04)` hover zoom as gallery
- Category headers with gold hairline separator
- Small gold accent line above each text-only dish item (`::before` pseudo-element)

### Reservation Form (reservations.html)
- Fields: Date, Time (select), Party Size (select), Full Name, Email, Phone, Special Requests (textarea)
- Validation: HTML5 `required` attributes
- Submit interaction: button text changes to "Sending Request…", disables for 1.4s, then hides form button and shows success message
- Custom select arrow: SVG data URI in `background-image`
- Field focus: border brightens from `rgba(212,175,55,0.4)` to `rgba(212,175,55,0.8)`, background shifts to `#1f1c17`, subtle gold glow ring

### Map Section (reservations.html)
- Decorative CSS map placeholder — crosshatch grid lines, radial gold glow, animated pin, address card
- Note: Real Google Maps embed should replace this on production deployment

---

## Known Issues / Future Improvements

### Placeholder / Incomplete
- **Google Maps**: The map on reservations.html is a CSS placeholder. A real embed requires a Google Maps API key and `<iframe>` replacement.
- **Form submission**: The form has a simulated success state (1.4s delay). A real backend (Netlify Forms, Formspree, or custom endpoint) is needed to actually receive reservations.
- **Social links**: Instagram, Press, and Careers links in the footer are `href="#"` placeholders.
- **Phone/email**: Contact details (`+1 (403) 555-0192`, `reservations@thecalgarygrille.com`) are fictional placeholders — replace with real info before launch.

### Images
All food photography uses Unsplash URLs. These are real images that load but:
- They are not licensed for commercial use without proper Unsplash attribution
- They should be replaced with actual Calgary Grille photography before launch
- Current URLs used:
  - Hero bg: `photo-1555939594-58d7cb561ad1` (steak close-up)
  - About: `photo-1514362545857-3bc16c4c7d1b` (restaurant interior)
  - Gallery 1: `photo-1558030006-450675393462` (tomahawk steak)
  - Gallery 2: `photo-1546069901-ba9599a7e63c` (plated food)
  - Gallery 3: `photo-1504674900247-0877df9cc836` (food spread)
  - Gallery 4: `photo-1579584425555-c3ce17fd4351` (caviar)
  - Menu hero/about bg: `photo-1414235077428-338989a2e8c0` (dark restaurant)
  - Various menu item photos: oysters, plated dish, steak, dessert

### Future Improvements (Priority Order)
1. Replace all placeholder Unsplash images with real photography
2. Connect reservation form to a real backend or service (Formspree recommended for static sites)
3. Replace map placeholder with a real Google Maps embed
4. Add a favicon
5. Add `<meta>` OG tags for social sharing (og:title, og:image, og:description)
6. Consider adding a wine/drinks page as a 4th page
7. Consider a private dining / events page
8. Add print stylesheet for the menu page
9. Add lazy loading (`loading="lazy"`) to all below-fold images
10. Consider converting to a proper build system (Vite, etc.) with a shared CSS file rather than duplicating styles across 3 HTML files

---

## How to Continue Working

### Opening the project
1. Open Terminal
2. Navigate to: `cd /Users/user/Desktop/AI-Projects/calgary-grille-website`
3. Open in VS Code: `code .`
4. Launch Claude Code from within VS Code or run `claude` in the terminal from that directory

### What to tell Claude Code at the start of a new session

Paste this at the start of any new session:

```
We are working on The Calgary Grille restaurant website located at:
/Users/user/Desktop/AI-Projects/calgary-grille-website/

The project has three complete HTML files:
- index.html (Homepage)
- menu.html (Menu page)
- reservations.html (Reservations & Contact page)

Please read HANDOFF.md before making any changes — it contains the full design system,
all CSS variables, font choices, and decisions made. The design language was extracted
from two Variant export files (design-2a9... and design-49e...) also in this folder.

All three pages are self-contained HTML files with inline CSS. There is no build system.
The color palette is a warm-dark luxury system: black base (#000), gold accent (#d4af37),
amber glow (#ff6b1a), Cormorant Garamond for display type, Montserrat for sans/UI.
```
