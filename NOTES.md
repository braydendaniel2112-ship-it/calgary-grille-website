# Project Notes — The Calgary Grille

## Session Log

### Session 1 — 2026-03-27
**What was accomplished:**
- Read and analyzed both Variant export design files (design-2a9 and design-49e)
- Built all three pages from scratch: `index.html`, `menu.html`, `reservations.html`
- Extracted exact color codes, font weights, spacing values, and animation curves from source files
- Fused design elements: hero treatment from design-2a9, nav/palette/gallery from design-49e
- Applied three targeted refinements:
  - Hero bg opacity increased from 0.28 → 0.42
  - Dark toning overlay added to gallery images (`mix-blend-mode: multiply`) for visual cohesion
  - Reservation form fields improved: `#1a1a1a` background, gold border that brightens on focus
- Fixed gallery section: converted asymmetric staggered layout to uniform 2×2 grid with fixed 480px card height, consistent hover overlays always inside the card

---

## Client Preferences

### Design Direction
- Wants a **dark, warm, premium aesthetic** — not cold/clinical, but cinematic and atmospheric
- Prefers the **warm amber/gold color world** from design-49e over the cooler gold-on-black of design-2a9
- Explicitly chose the **bordered hero frame** treatment (centered title with gold border) as the hero signature element
- Wants **food photography to be visible and atmospheric** — not just a dark texture (hence opacity raised to 0.42)
- Likes the **spaced uppercase lettering** for the hero title specifically
- Wants **visual consistency** in the gallery — all four images should feel like they belong in the same world (dark overlay fix was approved)
- Prefers **clean, uniform grids** over asymmetric/editorial layouts for the gallery (explicitly requested 2×2 uniform over the staggered design)
- Coordinates in the bottom-right corner were a keeper — described as a meaningful detail
- Established date in Roman numerals (MMXIV) was a keeper

### What to Keep
- Gold `CG.` logomark in Cormorant Garamond
- The bordered logo-frame on all hero sections
- Coordinates fixed bottom-right corner
- MMXIV established date
- Hover zoom + brighten on gallery cards
- The RESERVATIONS button with outline + fill animation
- Amber glow behind hero sections

### No Strong Opinions Expressed Yet On
- Actual menu content (all placeholder/fictional)
- Restaurant details (address, phone, chef name are all placeholder)
- Whether to add more pages (wine list, private dining, etc.)
- Deployment platform

---

## Next Steps

### High Priority (Before Client Review)
1. **Replace Unsplash images** with real Calgary Grille photography — this is the single biggest visual improvement possible
2. **Update placeholder contact details** — phone, email, address, chef name, established year (currently MMXIV/2014, source file had 2024)
3. **Confirm established date** — design-2a9 used MMXIV (2014), design-49e used 2024. Currently showing MMXIV. Confirm with client.
4. **Connect reservation form** — integrate Formspree or Netlify Forms for actual form submissions

### Medium Priority (Pre-Launch)
5. **Google Maps embed** — replace the CSS placeholder with a real iframe using Google Maps API key
6. **Add favicon** — ideally a minimal gold `CG` mark on black
7. **Add OG meta tags** — for social sharing previews (og:title, og:description, og:image)
8. **Replace social/press/careers links** with real URLs
9. **Verify menu content** — all dish names, descriptions, and prices are fictional and need client approval

### Low Priority / Nice to Have
10. Add `loading="lazy"` to all below-fold images for performance
11. Consider a 4th page — Wine & Spirits, or Private Dining / Events
12. Add print CSS for menu page so it prints cleanly
13. Consider shared CSS file once content is finalized (currently all styles are duplicated inline across 3 files)

---

## Ideas and Suggestions

### Content Pages Worth Adding
- **Wine & Spirits page**: The cocktail (Midnight Smokescreen) and caviar (Imperial Osetra) in the current menu suggest an elevated drinks program — a dedicated page could reinforce the luxury positioning
- **Private Dining / Events page**: "Capacity: Intimate" is mentioned in the about section — a private room offering would suit the restaurant's positioning

### Design Ideas
- **Subtle page transition**: A CSS fade or wipe between pages would elevate the feel on production
- **Menu PDF download link**: Many fine dining restaurants offer a printable PDF menu — a "Download Menu" link in the menu page header could be useful
- **Parallax on hero bg**: The food photo background could have a slow parallax scroll effect for added depth
- **Chef photography**: Adding an Executive Chef section with a portrait (referenced as Elias Vanderbilt in design-2a9) would add personality

### Technical
- Consider Netlify for hosting — free tier supports static sites, has built-in form handling (which would solve the reservation form), and deploys directly from a GitHub repo with zero configuration
- If the client wants online reservation management, consider integrating with **OpenTable** or **Resy** instead of a custom form — they handle confirmations, reminders, and capacity management
