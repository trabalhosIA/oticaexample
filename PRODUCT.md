# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS (single-file demo). No build step. Google Fonts for typography (Cormorant Garamond + Montserrat). Images in WebP with srcset for responsive loading.

## Users

Primary: People interested in premium artisanal eyewear, browsing on mobile or desktop. They value craftsmanship, durability, and style guidance. They are in a consideration/research phase — comparing frame shapes, understanding fit, evaluating quality signals.

Secondary: Potential wholesale/retail partners or press evaluating the brand aesthetic.

## Product Purpose

Auric Frames is a demonstration brand for an artisanal eyewear atelier in São Paulo. The site showcases:

- **Frame collection**: 5 categories (Redondo, Quadrado, Aviador, Gatinho, Retangular) with 90+ models total
- **Handcrafted process**: 12-day acetate polishing, 38 finishing steps, 5-barrel hinges per temple
- **Style guidance**: 4 editorial looks (Clássico, Minimalista, Ousado, Vintage) + face-shape matching tool
- **Trust signals**: 10-year warranty, 30-day returns, free shipping Brazil-wide, 4.9/5 rating

Success = visitor engages with collection (filters, favorites, cart), uses face-shape guide, or signs up for newsletter (10% first-order incentive). The demo simulates a functional e-commerce experience without backend — cart/favorites persist in localStorage, WhatsApp-ready checkout would be the final step.

## Positioning

"Feito no ateliê, medido em milímetros" — Unlike mass-market eyewear, every frame starts as a solid acetate block, milled, heat-curved, and tumbled in wooden drums for 12 days. The bridge, lens width, and temple length are calibrated per model so the frame rests without pressure from first coffee to last appointment. This is the only eyewear brand in the demo portfolio that combines: (1) editorial storytelling, (2) interactive face-shape matching with SVG-rendered frame geometry, (3) a fully client-side cart/favorites system, and (4) a design system built on alternating dark/cream editorial bands with a gold accent palette.

## Operating Context

- **Browsing context**: Mobile-first, single-page scroll. Sections: Hero → Frame Categories → Bestsellers (filterable grid) → Style Guide → Face Shape Guide → Ateliê Story → Testimonials Carousel → New Arrivals → Newsletter → Footer.
- **Interaction patterns**: Filter chips (Todos/Grau/Sol/Favoritos), search modal, mobile hamburger menu, horizontal scroll-snap carousels (mobile) / grids (desktop), face-shape selector with live recommendations, testimonial carousel with keyboard nav.
- **Data persistence**: Favorites + cart count in localStorage (keys: `auric-favs`, cart in memory).
- **Imagery**: 27 WebP assets in `/img` (hero, 5 frame category icons, 5 product shots with 400w/800w variants, 4 style guide shots with 480w/768w variants, ateliê photo). All with descriptive alt text.
- **Typography scale**: Display (Cormorant Garamond, uppercase, wide tracking) for headlines; Body (Montserrat) for UI. Letter-spacing as design token (0.12–0.42em).
- **Color system**: Gold primary (#B58A4D) on black/cream grounds. Semantic tokens for dark/cream/deep bands, text on dark/light, borders, states.

## Capabilities and Constraints

**Confirmed functionality:**
- Responsive single-page layout with smooth-scroll navigation
- Sticky header with search modal, mobile drawer menu, cart badge
- Product grid: filter by type (grau/sol), favorites, search, add-to-cart toast
- Favorites persist across sessions (localStorage)
- Face-shape guide: 6 shapes, SVG-rendered silhouettes, dynamic frame recommendations with chip links
- Testimonial carousel: touch scroll + buttons + keyboard arrows, live region for screen readers
- Newsletter form with client-side validation, success toast
- Announcement bar with responsive short/long copy
- Footer: accordion columns on mobile, open grid on desktop
- Reduced-motion respected globally

**Constraints / explicitly undecided:**
- No real checkout / WhatsApp order flow (demo only)
- No user accounts, auth, or server persistence
- No real inventory, pricing API, or stock levels
- Instagram/Pinterest links in footer point to generic domains (placeholder)
- "Visite o ateliê" button links to newsletter section (placeholder)
- Brand is fictitious — "Marca fictícia criada para demonstração do design system" in footer

## Brand Commitments

- **Name**: Auric Frames (logo: "Auric Frames" in Cormorant Garamond, 0.42em tracking)
- **Tagline/voice**: "Enxergue com intenção" — deliberate, crafted, enduring. Portuguese copy, editorial tone, restrained luxury without superlatives.
- **Visual identity**: Alternating black/cream/deep-cream bands; gold accent (#B58A4D); high-tracking uppercase display type; generous whitespace; editorial layout.
- **Assets on hand**: Logo is typographic (no separate mark). 27 WebP images in `/img`. No favicon, no social share image specified.
- **Personality**: Ateliê heritage (since 2014), São Paulo origin, millimetric precision, 10-year guarantee.

## Evidence on Hand

**Real content (from the demo implementation):**
- 5 frame categories with counts: Redondo (18), Quadrado (24), Aviador (12), Gatinho (15), Retangular (21)
- 5 featured products with full specs: Lumière AF-201 (R$ 689), Noir AF-114 (R$ 649), Solenne AF-330 (R$ 899), Margaux AF-407 (R$ 729), Atlas AF-152 (R$ 699)
- 4 style guide looks with model attributions
- 6 face shapes with guidance copy and recommended frame types
- 3 ateliê facts: 38 etapas, 2014 founding, UV400 protection
- 4 testimonials with names, locations, models
- Newsletter incentive: 10% cupom AURIC10

**Absences that future work must not fabricate:**
- Real customer reviews beyond the 4 testimonials provided
- Press mentions, certifications, sustainability audits
- Physical store addresses / ateliê visiting hours
- WhatsApp number for orders
- Team photos, founder bios
- Actual inventory counts beyond the category totals shown

## Product Principles

1. **Craft over spectacle** — The 12-day polish, 38 steps, 5-barrel hinges are the hero. Visual design serves the product story, not the reverse.
2. **Guidance over catalog** — Face-shape tool, style guide, and fit specs exist so visitors choose by fit and attitude, not SKU.
3. **Editorial rhythm** — Alternating bands create reading cadence. Each section earns its space; nothing feels like filler.
4. **Respect the medium** — Semantic HTML, reduced-motion, 44px touch targets, focus states, lazy loading, WebP. The demo proves production-grade front-end craft.
5. **Durable by default** — 10-year warranty isn't marketing copy; it's a product principle. The code mirrors it: no framework churn, vanilla JS, CSS custom properties, future-proof tokens.

## Accessibility & Inclusion

- WCAG AA contrast on all tokens (verified in design system)
- Semantic landmarks: header, main, sections with aria-labelledby, footer
- Focus-visible outlines (gold on dark, dark gold on light)
- ARIA live regions for cart/favorites toasts, search results, testimonial carousel status
- Keyboard navigation: carousel arrow keys, focus trapping in modals, Esc to close
- Reduced-motion: all animations/transitions disabled via media query
- Alt text on all images (descriptive, not generic)
- Form labels, aria-invalid, aria-describedby on newsletter
- Touch targets ≥44px
- lang="pt-BR" implied (copy is Portuguese)