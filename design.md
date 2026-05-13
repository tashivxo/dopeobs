# DOPE — Website Design Specification

## Brand Overview

**DOPE** is an independent, counter-culture lifestyle hub in Observatory, Cape Town.
It is simultaneously a cannabis dispensary, tattoo studio, and food spot ("Garage Grub") —
all wrapped in a raw, street-art, skate-culture aesthetic. The brand is unapologetically loud,
bold, and local. Think Cape Town underground meets graffiti mural meets neighbourhood hang.

**Tagline (from their window):** *"The dopest little dope shop with so much dopeness..."*

---

## Business Info

- **Name:** DOPE
- **Address:** 56 Lower Main Rd, Observatory, Cape Town, 7925
- **Phone:** 072 113 2880
- **Email:** dope2025obs@gmail.com
- **Instagram:** @dope.obs
- **Facebook:** dope.obs

### Trading Hours
| Day       | Hours          |
|-----------|----------------|
| Monday    | Depends        |
| Tuesday   | 10:00 – 21:00  |
| Wednesday | 10:00 – 21:00  |
| Thursday  | 10:00 – 21:00  |
| Friday    | 10:00 – 23:00  |
| Saturday  | 10:00 – 23:00  |
| Sunday    | 10:00 – 21:00  |

**Flash Fridays: R420**

---

## Services / Pillars

1. **Cannabis Dispensary** — Quality flower, accessories
2. **Tattoo Studio** — In-house artists, walk-ins welcome
3. **Garage Grub** — Street food, coffee, eats

---

## Visual Identity

### Color Palette

| Role              | Color              | Hex         |
|-------------------|--------------------|-------------|
| Primary           | Neon / Lime Green  | `#39FF14`   |
| Primary Dark      | Deep Green         | `#1A5E00`   |
| Background        | Near Black         | `#0A0A0A`   |
| Surface           | Dark Charcoal      | `#111111`   |
| Accent 1          | Orange (graffiti)  | `#FF6B00`   |
| Accent 2          | Purple (logo)      | `#8B2BE2`   |
| Accent 3          | Crimson Red        | `#CC1B1B`   |
| Text Primary      | Off White          | `#F0F0F0`   |
| Text Muted        | Mid Grey           | `#888888`   |

> The hero image (`hero-exterior.png`) shows the exact color relationships —
> dominant black/dark background, lime green graffiti, orange & purple lettering.

### Typography

- **Display / Hero headings:** Graffiti-inspired — use a font like `Permanent Marker`,
  `Boogaloo`, or a graffiti typeface. Bold, slightly irregular, all-caps or mixed case.
- **Section headings:** Heavy weight sans-serif — `Black Han Sans`, `Bebas Neue`, or `Anton`.
- **Body text:** Clean, readable sans-serif — `Inter` or `DM Sans`.
- **Accent labels / tags:** Monospace or stencil-style — `Courier New`, `Space Mono`.

### Aesthetic Language

- **Graffiti textures** — spray paint drips, tag-style sub-labels, bubble letter elements
- **Sticker culture** — overlapping sticker collage motifs used as decorative elements
- **Dark base** — near-black backgrounds throughout; never white
- **Neon glow effects** — green glow/bloom on key headings and CTAs
- **Street photography** — raw, unpolished imagery preferred over clean product shots
- **Noise/grain overlay** — subtle texture on backgrounds for that worn, street feel
- **No corporate polish** — asymmetric layouts, rough edges, energy over refinement

---

## Website Structure / Pages

### 1. Home (`/`)

**Hero Section**
- Full-viewport background: `hero-exterior.png` (Image 8 — best exterior shot)
- Dark overlay to ensure text legibility
- Large graffiti-style heading: **"DOPE"**
- Sub-line: *"The dopest little dope shop in Obs"*
- Two CTAs: `[ Shop Now ]` `[ Book a Tattoo ]`
- Animated spray-paint text reveal on load

**What We Do** (3-column cards)
- 🌿 Cannabis Dispensary
- 🪡 Tattoo Studio
- 🍔 Garage Grub
Each card: dark surface, green accent border, icon, short copy

**Vibe Gallery** (masonry / staggered grid)
- Mix of: `exterior-daytime.png`, `indoor-garage-grub.png`, `tattoo-studio.png`,
  `outdoor-seating.png`, `cannabis-macro.png`, `coffee-nightview.png`
- Hover effects: slight scale, colour overlay

**Flash Fridays Banner**
- Full-width dark strip
- Animated marquee / ticker: "FLASH FRIDAYS — R420 — FLASH FRIDAYS — R420"
- Green on black, bold

**Hours + Find Us**
- Trading hours table (styled as a street sign / blackboard)
- Embedded Google Map pin: 56 Lower Main Rd, Observatory
- Contact details

**Footer**
- Social links (Instagram, Facebook, X)
- Address, Phone, Email
- Disclaimer: Age-restricted / 18+ only
- Small cannabis leaf motif

---

### 2. Dispensary (`/shop`)

- Product categories: Flower, Pre-rolls, Accessories
- Card grid layout, dark surfaces
- Cannabis macro (`cannabis-macro.png`) as section hero

### 3. Tattoo Studio (`/tattoo`)

- Artist profiles
- Gallery of work
- Flash Fridays call to action
- Booking enquiry form
- `tattoo-studio.png` as section image

### 4. Garage Grub (`/grub`)

- Menu items
- `interior-garage-grub.png` as hero
- Dark, industrial food-counter aesthetic

### 5. Contact (`/contact`)

- Form: Name, Email, Message, Service Interest
- Hours, phone, email, map
- Instagram embed or link

---

## Component Notes for Stitch / React

### Key Components to Generate

1. **`<HeroSection />`** — Full-screen image, overlay, graffiti heading, dual CTA buttons
2. **`<ServiceCards />`** — 3-column card grid with icon + description
3. **`<MarqueeBanner />`** — Horizontal scrolling ticker (Flash Fridays)
4. **`<GalleryGrid />`** — Masonry image grid with hover effects
5. **`<HoursTable />`** — Styled trading hours (street sign aesthetic)
6. **`<ContactSection />`** — Map + details + social links
7. **`<Navbar />`** — Sticky, dark, logo left, links right, mobile hamburger
8. **`<Footer />`** — Dark, minimal, social icons

### Animations (for reactbits.dev / 21st.dev)
- Spray paint text reveal on hero
- Scroll-triggered fade-in on sections
- Marquee / infinite scroll for Flash Fridays
- Hover: card lift + green glow
- Noise/grain texture animation on hero overlay

---

## Assets Reference

| File | Usage |
|------|-------|
| `hero-exterior.png` | Home page hero background |
| `dope-graffiti-door.png` | About / brand section |
| `exterior-daytime.png` | Secondary exterior shot |
| `outdoor-seating.png` | Vibe / outdoor section |
| `interior-garage-grub.png` | Garage Grub page hero |
| `tattoo-studio.png` | Tattoo Studio page |
| `cannabis-macro.png` | Dispensary / flower section |
| `coffee-nightview.png` | Vibe gallery |
| `exterior-night.png` | Night vibes / gallery |
| `trading-hours.png` | Reference for hours layout |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite (or Next.js) |
| Styling | Tailwind CSS |
| Components | shadcn/ui + reactbits.dev + 21st.dev |
| Animations | Framer Motion |
| Hosting | Vercel |
| Database | Supabase |
| Backend | Supabase (BaaS) + optional Java service |
| CMS | Supabase tables or Sanity (TBD) |

---

## Tone of Voice

- **Bold and direct** — no waffle, no corporate-speak
- **Local Cape Town slang** — "lekker", "chilled", "Obs"
- **Humorous and self-aware** — "Monday: Depends" energy
- **Inclusive and welcoming** — everyone's welcome in the spot
- **Not taking itself too seriously** — this is a vibe, not a brand strategy deck
