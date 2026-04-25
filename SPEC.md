# SPEC.md — Royal Time Landing Page

## 1. Concept & Vision

A luxury watch landing page for "Royal Time" that exudes sophistication, minimalism, and modern elegance. The page feels like stepping into a high-end boutique — every element breathes premium quality, from the dark canvas to the gold accents. Dark theme is the primary experience; light theme provides an airy alternative. The overall mood is confident, refined, and trustworthy.

## 2. Design Language

### Aesthetic Direction
Inspired by Swiss luxury watch brands — clean layouts with generous whitespace, restrained typography, and gold as the sole accent. The page should feel like a product catalog you'd find in a high-end department store, not a typical e-commerce site.

### Color Palette
- **Primary Background:** #0B0B0D (near-black)
- **Secondary Background/Card:** #16171A
- **Muted Background:** #24262B
- **Primary Text:** #F5F5F5
- **Secondary Text:** #A6A6A6
- **Border Color:** #2F3137
- **CTA Primary:** #E5E7EB → #C7CBD1 (hover)
- **Accent Gold:** #D4AF37
- **Accent Hover Gold:** #C4A030
- **Light theme:** inverted with warm whites (#FAFAF8, #F0EDE8, etc.)

### Typography
- **Headings:** Cormorant Garamond (600-700 weight), serif elegance
- **Body:** Inter (400-500 weight), modern readability
- **Logo:** Cormorant Garamond, gold gradient

### Spatial System
- Large padding (py-20 to py-32 sections on desktop)
- Max-width container: max-w-7xl centered
- Generous margins between elements
- Cards: rounded-xl with subtle borders

### Motion Philosophy
- **Entrance:** Fade-up + slight translate on scroll-reveal (IntersectionObserver)
- **Hero image:** Continuous subtle floating (CSS keyframe, 4s cycle)
- **Roman numeral falling:** CSS keyframe animation (18-26s, staggered delays). Falls to 88vh → bounces up to 84vh → settles at 87vh (multi-step bounce). Stays at bottom ~75% of duration. Fades out at end.
- **Roman numeral collision:** JavaScript checks settled numerals every 80ms (within 40px proximity, within 50px of viewport bottom). Touching numerals get a `.touching` CSS class: glow text-shadow, scale(1.2), accent color, and elevated z-index. Resets on each check pass.
- **Counters:** Count-up animation triggered on viewport entry
- **Button animations:** Primary CTA buttons have shimmer sweep (light bar slides across on hover), glow pulse (ambient light breathing 2.5s loop), and ripple click effect. Secondary buttons have border glow on hover. Nav links have slide-in underline on hover.
- **Glow & shadow effects:** Stats numbers glow on hover. Social icons spin 360° on hover with border glow. CTA section background blob pulses opacity/scale (4s). Product "Xem chi tiết" button scales on hover. Card hover-glow-border adds box-shadow + inset glow. All glow effects adapt for light theme.
- **Micro-interactions:** Scale 0.95 on button press, border glow on card hover
- **Modal/Drawer:** Slide-in from right + backdrop fade
- **Accordion:** Max-height transition + icon rotation
- **Theme toggle:** Smooth CSS variable transition (300ms)
- All durations: 200-600ms, ease-out curves

### Visual Assets
- Lucide Icons via CDN
- Google Fonts: Cormorant Garamond + Inter
- Watch images: Unsplash URLs (real luxury watch photos)
- Placeholder images: styled divs with gradient if Unsplash fails

## 3. Layout & Structure

### Page Flow
1. **Sticky Navigation** — Transparent → blurred glass on scroll
2. **Hero** — 2-col desktop (content left, watch image right), centered on mobile
3. **Problem Statement** — 4 pain point cards, 2×2 grid
4. **Solution** — Centered text + 5 feature items in grid
5. **Collections** — 4 cards in responsive grid (4-col → 2-col → 1-col)
6. **Featured Products** — Filter tabs + 4-8 product cards in grid
7. **Social Proof** — Quote highlight + stats + 3 review cards
8. **CTA Section** — Centered form with gold accents
9. **FAQ** — Accordion, max-w-3xl centered
10. **Footer** — 4-col desktop, stacked mobile

### Responsive Strategy
- Mobile-first Tailwind breakpoints (sm:, md:, lg:, xl:)
- Navigation collapses to hamburger on mobile
- Product grid: 1 col → 2 col → 4 col
- Collection grid: 1 col → 2 col → 4 col

## 4. Features & Interactions

### Navigation
- Sticky top-0, z-50
- Background: transparent → bg-black/80 backdrop-blur-md + border-bottom on scroll
- Mobile: hamburger menu with slide-down drawer
- Theme toggle icon (sun/moon)

### Hero
- Fade-up animation on load (CSS animation, 0.6s delay)
- Watch image floats gently (translateY ±10px, 4s infinite)
- Two CTA buttons: primary gold fill, secondary outlined
- Three stats with count-up on scroll

### Product Filter
- Tabs: All, Classic, Sport, Luxury, Minimal
- Active tab: gold underline/background
- Cards filter with fade transition

### Product Quick View Modal
- Triggered by "Xem chi tiết" button
- Backdrop blur overlay
- Shows: large image, name, price, description, add-to-cart
- Close: X button or backdrop click or Escape key

### Mini Cart Drawer
- Triggered by shopping bag icon
- Slides in from right
- Shows: cart items, quantity controls, total, checkout button
- Close: X button or backdrop click

### FAQ Accordion
- Click to toggle open/close
- Icon rotates 180°
- Content: max-height transition 300ms

### Scroll Reveal
- All sections and cards animate on viewport entry
- Uses IntersectionObserver, threshold 0.1
- Animation: opacity 0→1, translateY 30px→0, 600ms ease-out

### Count-Up
- Stats numbers animate from 0 to target when in viewport
- Duration: 2s, easing: ease-out

## 5. Component Inventory

### Button — Primary
- Gold background (#D4AF37), dark text
- Hover: darker gold (#C4A030) + scale(0.95)
- Active: scale(0.95)

### Button — Secondary
- Transparent, gold border, gold text
- Hover: gold background → dark text

### Button — Ghost
- Transparent, muted text
- Hover: slightly brighter text

### Product Card
- bg-[#16171A], rounded-xl, border
- Image: aspect-square, object-cover, zoom 1.05 on hover
- Hover: border-gold (#D4AF37), shadow, translateY(-4px)
- Contains: image, name, line, price, rating, button

### Collection Card
- Large image, overlay gradient
- Title + subtitle centered
- Hover: overlay darkens, scale 1.02

### FAQ Item
- Question: clickable, flex between text and icon
- Answer: collapsible, max-height 0 → auto
- Open state: border-left gold accent

### Navigation
- Logo: gold gradient text
- Links: hover gold underline
- Icons: Lucide, hover gold

### Modal
- Centered card, max-w-2xl
- Backdrop: bg-black/60 backdrop-blur-sm

### Cart Drawer
- Right side, w-96, full height
- Backdrop: bg-black/60

## 6. Technical Approach

- Single HTML file, no build step
- Tailwind CSS via CDN (play.tailwindcss.com script or CDN link)
- Google Fonts via link tag
- Lucide Icons via unpkg CDN
- Vanilla JavaScript (ES6+)
- CSS custom properties for theming
- IntersectionObserver for scroll effects
- No external JS libraries
