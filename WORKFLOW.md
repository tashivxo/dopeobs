# DOPE Website — Sonnet Build Workflow

> **For:** Claude Sonnet (GitHub Copilot / VS Code)
> **Project:** DOPE dispensary website — 56 Lower Main Rd, Observatory, Cape Town
> **Stack:** Next.js 15 App Router · TypeScript · Tailwind CSS v4 · shadcn/ui · Framer Motion · Supabase · Vercel
> **Design Reference:** See `design.md` in this repo root
> **Assets:** All images in `assets/` folder

---

## ✅ CONFIRMED DECISIONS

These have been locked in. Do not second-guess or ask about them.

| Decision | Answer | Notes |
|----------|--------|-------|
| Framework | **Next.js 15 App Router** | Use `app/` directory, Server Components where possible |
| Monday hours | **"DEPENDS"** | Keep exactly as-is — it's on-brand, do not normalise it |
| Age gate | **Future implementation** | Build the architecture now, don't activate it. See Age Gate section below. |
| Shop | **Real shop — prototype phase** | Treat as production-intent. Full product grid, Supabase-backed, future online ordering. |

### Age Gate — Architecture Notes

Do not show the age gate modal to users **yet**. But build it now so it's a one-line toggle to activate.

```tsx
// lib/config.ts
export const FEATURES = {
  AGE_GATE_ENABLED: false, // flip to true when ready to go live
  ONLINE_ORDERING_ENABLED: false, // future phase
}
```

```tsx
// components/AgeGate.tsx  ← build this component fully
// - shadcn AlertDialog
// - "Are you 18 or older?" with YES / NO
// - YES: sets localStorage flag, dismisses
// - NO: redirects to google.com (standard practice)
// - Checks localStorage on mount, skips if already confirmed
// - ONLY renders when FEATURES.AGE_GATE_ENABLED === true
```

### Online Ordering — Architecture Notes

Future phase but design for it now. The shop product cards must include:
- `Add to Cart` button (disabled state with tooltip: "Online ordering coming soon")
- Cart icon in Navbar (shows 0, non-functional for now)
- Supabase `orders` table stub (schema below)
- The UI scaffold communicates the intent — users see what's coming

```sql
-- Future: Online Ordering
create table orders (
  id uuid primary key default gen_random_uuid(),
  customer_name text,
  customer_email text,
  customer_phone text,
  items jsonb,
  total_zar numeric(8,2),
  status text default 'pending',
  id_verified boolean default false,  -- 18+ verification
  created_at timestamptz default now()
);
```

---

## 🧠 MANDATORY SKILL ACTIVATION

Before writing a single line of code or making any design decision, Sonnet MUST activate and apply these skills in order. These are non-negotiable — they define the quality standard for this build.

### Skill Activation Order

```
1. /ckmbrand          → Brand identity, voice, color tokens, consistency
2. /ckmdesign         → Design system, tokens, visual identity
3. /ckmui-styling     → shadcn/ui + Tailwind implementation patterns
4. /ui-ux-pro-max     → UX rules, accessibility, interaction patterns
5. /frontend-design   → Aesthetic direction, anti-AI-slop enforcement
6. /ux-heuristics     → Usability audit on every component (target 10/10)
7. /duthaho-brainstorming → Use when multiple valid approaches exist
8. /web-artifacts-builder → Component architecture and bundling
```

### What Each Skill Enforces

| Skill | Enforces |
|-------|----------|
| `/ckmbrand` | DOPE color palette is consistent everywhere. No off-brand hex values. |
| `/ckmdesign` | CSS design tokens used throughout — no hardcoded colors in components. |
| `/ckmui-styling` | shadcn/ui + Tailwind v4 patterns. Radix UI accessibility primitives. |
| `/ui-ux-pro-max` | 44×44px touch targets. 4.5:1 contrast. Mobile-first. Semantic tokens. |
| `/frontend-design` | NO generic AI aesthetics. No Inter font. No purple gradients. No centered-everything layouts. Bold, intentional, contextual. |
| `/ux-heuristics` | Every page scores 10/10 on Nielsen heuristics. Every CTA is self-evident. No "clever" labels. |
| `/duthaho-brainstorming` | When stuck between approaches, present 2-3 options with trade-offs before committing. |
| `/web-artifacts-builder` | React + Vite + Tailwind + shadcn/ui component architecture. |

---

## 📐 BRAND SYSTEM (from `/ckmbrand` + `/ckmdesign`)

### Design Tokens — `tailwind.config.ts`

```typescript
// DOPE Brand Tokens — source of truth
const dopeTokens = {
  colors: {
    // Primary
    'dope-green':       '#39FF14', // Neon lime — primary brand
    'dope-green-dark':  '#1A5E00', // Deep forest green
    'dope-green-dim':   '#2A8800', // Mid green for hover states

    // Backgrounds
    'dope-black':       '#0A0A0A', // Near black — primary bg
    'dope-surface':     '#111111', // Card/panel surface
    'dope-surface-2':   '#1A1A1A', // Elevated surface

    // Accents
    'dope-orange':      '#FF6B00', // Graffiti orange
    'dope-purple':      '#8B2BE2', // Logo purple
    'dope-red':         '#CC1B1B', // Crimson

    // Text
    'dope-white':       '#F0F0F0', // Primary text
    'dope-muted':       '#888888', // Secondary text
    'dope-border':      '#2A2A2A', // Subtle borders
  },
  fontFamily: {
    'display':  ['Permanent Marker', 'cursive'],   // Hero / graffiti headings
    'heading':  ['Bebas Neue', 'sans-serif'],       // Section headings
    'body':     ['DM Sans', 'sans-serif'],           // Body text
    'mono':     ['Space Mono', 'monospace'],         // Labels / tags / hours
  },
  backgroundImage: {
    'noise': "url('/textures/noise.svg')",
    'spray': "url('/textures/spray-overlay.svg')",
  }
}
```

### CSS Variables — `globals.css`

```css
:root {
  --color-primary:     #39FF14;
  --color-bg:          #0A0A0A;
  --color-surface:     #111111;
  --color-orange:      #FF6B00;
  --color-purple:      #8B2BE2;
  --color-text:        #F0F0F0;
  --color-muted:       #888888;
  --glow-green:        0 0 20px #39FF1466, 0 0 60px #39FF1422;
  --glow-orange:       0 0 20px #FF6B0066;
}
```

### shadcn/ui Theme Override

```css
/* Override shadcn defaults with DOPE brand */
:root {
  --background: 0 0% 4%;           /* #0A0A0A */
  --foreground: 0 0% 94%;          /* #F0F0F0 */
  --primary: 111 100% 54%;         /* #39FF14 neon green */
  --primary-foreground: 0 0% 4%;
  --secondary: 0 0% 7%;            /* #111111 */
  --accent: 24 100% 50%;           /* #FF6B00 orange */
  --muted: 0 0% 10%;
  --border: 0 0% 16%;              /* #2A2A2A */
  --ring: 111 100% 54%;
}
```

---

## 🎨 AESTHETIC DIRECTION (from `/frontend-design`)

### The Concept

**"Observatory Graffiti Hall"** — A digital version of the physical space. Raw, loud, proud.
The wall IS the website. Graffiti tags are navigation elements. The spray paint reveals ARE the animations.

### Anti-Slop Checklist (enforce on every component)

- ❌ NO Inter, Roboto, or Arial fonts
- ❌ NO purple gradients on white/light backgrounds
- ❌ NO perfectly centered hero with big button below
- ❌ NO rounded-everything card grids with drop shadows
- ❌ NO generic "lorem ipsum" placeholder vibes
- ❌ NO cookie-cutter navbar with logo left / links right at equal spacing
- ✅ YES asymmetric layouts, overlapping elements, diagonal cuts
- ✅ YES grain/noise texture overlays on backgrounds
- ✅ YES neon glow effects on primary CTAs
- ✅ YES spray-paint text reveal animations
- ✅ YES sticker-collage decorative elements
- ✅ YES graffiti tag typography for accent labels
- ✅ YES raw, unpolished photo treatment (slight desaturation + green tint)

### Typography Rules

```
Display/Hero:   Permanent Marker — graffiti energy, use for "DOPE" wordmark
Section heads:  Bebas Neue — heavy, industrial, all caps
Sub-headings:   DM Sans 700 — readable, modern
Body copy:      DM Sans 400 — clean and legible
Tags/Labels:    Space Mono — stencil feel, lowercase
```

---

## 📁 PROJECT STRUCTURE

```
dope-website/
├── app/
│   ├── layout.tsx              # Root layout, fonts, metadata
│   ├── page.tsx                # Home page
│   ├── shop/page.tsx           # Dispensary
│   ├── tattoo/page.tsx         # Tattoo Studio
│   ├── grub/page.tsx           # Garage Grub
│   └── contact/page.tsx        # Contact
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx          # Sticky dark nav
│   │   └── Footer.tsx          # Dark footer
│   ├── home/
│   │   ├── HeroSection.tsx     # Full-screen hero (hero-exterior.png)
│   │   ├── ServiceCards.tsx    # 3 pillar cards
│   │   ├── MarqueeBanner.tsx   # Flash Fridays ticker
│   │   ├── GalleryGrid.tsx     # Masonry photo grid
│   │   └── HoursContact.tsx    # Hours + map
│   ├── shop/
│   │   ├── ProductGrid.tsx
│   │   └── ProductCard.tsx
│   ├── tattoo/
│   │   ├── ArtistCard.tsx
│   │   └── FlashFridayBanner.tsx
│   ├── ui/                     # shadcn/ui components
│   └── effects/
│       ├── GrainOverlay.tsx    # Noise texture layer
│       ├── NeonGlow.tsx        # CSS glow wrapper
│       ├── SprayReveal.tsx     # Animated text reveal
│       └── StickerCluster.tsx  # Decorative sticker elements
├── lib/
│   ├── supabase.ts             # Supabase client
│   └── utils.ts
├── public/
│   ├── images/                 # All assets/ images go here
│   │   ├── hero-exterior.png
│   │   ├── dope-graffiti-door.png
│   │   ├── exterior-daytime.png
│   │   ├── outdoor-seating.png
│   │   ├── interior-garage-grub.png
│   │   ├── tattoo-studio.png
│   │   ├── cannabis-macro.png
│   │   ├── coffee-nightview.png
│   │   ├── exterior-night.png
│   │   └── trading-hours.png
│   └── textures/
│       └── noise.svg           # Grain texture
├── styles/
│   └── globals.css
├── design.md                   # Full brand/design spec ← READ THIS FIRST
└── WORKFLOW.md                 # This file
```

---

## 🏗️ BUILD SEQUENCE

### Phase 1 — Foundation

```bash
npx create-next-app@latest dope-website \
  --typescript --tailwind --eslint --app --src-dir=false \
  --import-alias "@/*"

cd dope-website
npx shadcn@latest init

# Install core deps
npm install framer-motion
npm install @supabase/supabase-js
npm install next-themes

# Install fonts
# Add to layout.tsx: Permanent Marker, Bebas Neue, DM Sans, Space Mono
# from next/font/google
```

**Step 1a:** Configure `tailwind.config.ts` with full DOPE token system (see Brand System above)
**Step 1b:** Set `globals.css` with CSS variables and shadcn overrides
**Step 1c:** Set up `app/layout.tsx` with fonts, dark theme, metadata

---

### Phase 2 — Core Components

Build in this order. Apply `/ux-heuristics` scoring to each before moving on.

#### 2.1 `<Navbar />`
- Sticky, `position: fixed`, backdrop blur on scroll
- Left: "DOPE" wordmark in Permanent Marker, neon green glow
- Right: Nav links in Bebas Neue — SHOP · TATTOO · GRUB · CONTACT
- Mobile: Hamburger → full-screen overlay menu
- **UX rule:** Active state must be obvious. No hover-only feedback.

#### 2.2 `<HeroSection />`

```tsx
// Layout: full viewport height (100svh)
// Background: hero-exterior.png with dark overlay (bg-black/60)
// Grain texture overlay (GrainOverlay component, 15% opacity)
//
// Content structure (NOT centered — left-aligned, bottom-third):
// - Tag line in Space Mono: "obs · dispensary · tattoo · food"
// - "DOPE" in Permanent Marker, massive (text-[12rem] md:text-[18rem])
//   with neon green glow: filter: drop-shadow(0 0 30px #39FF14)
// - Sub-line in DM Sans: "The dopest little shop in Observatory"
// - Two CTAs side by side:
//     [ SHOP NOW ]       [ BOOK A TAT ]
//     bg-dope-green      border-dope-green
//     text-black         text-dope-green
//
// Animation (Framer Motion):
// - "DOPE" text: spray paint reveal (clip-path wipe + blur)
// - CTA buttons: staggered fade up (delay 0.8s, 1.0s)
// - Background: very slow Ken Burns (scale 1→1.05 over 20s)
```

#### 2.3 `<MarqueeBanner />`

```tsx
// Full width dark strip between hero and service cards
// Infinite horizontal scroll (CSS animation or Framer Motion)
// Content: "FLASH FRIDAYS — R420 ✦ FLASH FRIDAYS — R420 ✦ FLASH FRIDAYS — R420"
// Font: Bebas Neue, text-3xl
// Colors: text-dope-black bg-dope-green (inverted for impact)
// Speed: 30s linear infinite
```

#### 2.4 `<ServiceCards />`

```tsx
// 3 cards — asymmetric layout, NOT equal columns
// Use CSS grid: grid-cols-[1.2fr_0.9fr_0.9fr] on desktop
// Each card:
//   - Background: dope-surface with subtle grain
//   - Top accent bar: 3px solid (green / orange / purple respectively)
//   - Icon: large, outline style SVG
//   - Title in Bebas Neue
//   - Body in DM Sans
//   - CTA link with arrow
//
// Card 1 (Cannabis): icon=leaf, accent=green, image=cannabis-macro.png
// Card 2 (Tattoo):   icon=needle, accent=orange, image=tattoo-studio.png
// Card 3 (Grub):     icon=fork, accent=purple, image=interior-garage-grub.png
//
// Hover: card lifts (translateY(-4px)), accent glow intensifies
// Animation: scroll-triggered stagger (Framer Motion useInView)
```

#### 2.5 `<GalleryGrid />`

```tsx
// Masonry grid — NOT a boring uniform grid
// Use CSS columns: 2 cols mobile, 3 cols tablet, 4 cols desktop
// Images: all 10 assets, mixed portrait/landscape
// Treatment: slight desaturation (filter: saturate(0.85)) + green tint overlay on hover
// Hover: scale(1.03), remove desaturation, show caption
// Lightbox: shadcn Dialog for full-screen view
```

#### 2.6 `<HoursContact />`

```tsx
// Two-column layout: Hours left, Map/Contact right
// Hours styled as a STREET SIGN / BLACKBOARD
//   - Background: #111, border: 2px solid dope-green
//   - Font: Space Mono for days and times
//   - Monday row: italic, muted — "DEPENDS"
//   - Friday/Saturday: neon green highlight (latest hours)
//   - Icons at bottom: food / tattoo / cannabis (matching trading-hours.png)
//
// Contact right:
//   - Google Maps embed (56 Lower Main Rd, Observatory)
//   - Phone / Email / Instagram / Facebook links
//   - Each with icon + Space Mono text
```

#### 2.7 `<Footer />`

```tsx
// Dark, minimal
// Top: horizontal rule with spray paint texture
// Left: DOPE wordmark small + "Observatory, Cape Town"
// Center: Nav links
// Right: Social icons (Instagram, Facebook, X)
// Bottom: "18+ only · Cannabis is legal in South Africa"
// Background: dope-black with very subtle noise
```

---

### Phase 3 — Effects Layer (from `/frontend-design` + `/ui-ux-pro-max`)

These are what separate this from a generic site.

#### `<GrainOverlay />`

```tsx
// SVG noise texture positioned fixed, pointer-events-none
// opacity: 0.08-0.15 depending on section
// Creates the worn, street-printed feel
```

#### `<NeonGlow />`

```tsx
// Wrapper component that adds CSS drop-shadow glow
// Variants: green | orange | purple
// Use on: logo, primary CTAs, section headings
```

#### `<SprayReveal />`

```tsx
// Framer Motion animation
// Simulates spray paint appearing left to right
// Use: Hero "DOPE" text, section reveal headings
// Implementation: clipPath animation from left to right + blur fade
```

#### `<StickerCluster />`

```tsx
// Decorative component — random sticker images positioned absolutely
// Use in: hero corners, gallery section dividers
// Images: small sticker-like badges at rotated angles
// pointer-events-none, aria-hidden
```

---

### Phase 4 — Inner Pages

#### `/shop` — Dispensary

- Hero: `cannabis-macro.png` fullscreen with purple/green color grade
- Filter bar: strain type (All · Indica · Sativa · Hybrid) + price sort — Space Mono labels
- Product cards: dark surface, neon green price, strain type badge (colour-coded)
  - Indica = purple badge · Sativa = orange badge · Hybrid = green badge
  - "Add to Cart" button present but **disabled** with tooltip: "Online ordering coming soon"
- Supabase table: `products` — seeded with 6–8 placeholder products for prototype
- Age gate: NOT activated (FEATURES.AGE_GATE_ENABLED = false) but `<AgeGate />` component built
- Cart icon in navbar: visible, shows 0, non-functional — communicates future intent

#### `/tattoo` — Tattoo Studio

- Hero: `tattoo-studio.png`
- Flash Fridays section: R420 flash deal, orange accent
- Artist cards: dark, with portfolio preview
- Booking form: Name, email, idea description, date preference
- Supabase table: `bookings`

#### `/grub` — Garage Grub

- Hero: `interior-garage-grub.png`
- Menu sections: burgers / snacks / drinks / coffee
- Supabase table: `menu_items`
- Industrial aesthetic: chalk board pricing

#### `/contact`

- Full-page map top half
- Contact form bottom: Name / Email / Message / Service
- Supabase table: `contact_submissions`

---

### Phase 5 — Animations (21st.dev + reactbits.dev MCPs)

When running in VS Code with these MCPs available, use them for:

**From reactbits.dev:**
- `<TextReveal />` — For section heading reveals on scroll
- `<InfiniteScroll />` — For the marquee / Flash Fridays ticker
- `<MagneticButton />` — For primary CTAs (cursor magnetic effect)
- `<AnimatedBorder />` — For card hover states

**From 21st.dev:**
- Smooth scroll behavior
- Page transition animations
- Parallax hero effect on scroll

**Framer Motion specifics:**
```tsx
// Page transitions
const pageVariants = {
  initial: { opacity: 0, y: 20 },
  in: { opacity: 1, y: 0 },
  out: { opacity: 0, y: -20 }
}

// Scroll-triggered reveals
const useReveal = () => useInView({ threshold: 0.1, once: true })

// Stagger children
const containerVariants = {
  hidden: {},
  visible: { transition: { staggerChildren: 0.1 } }
}
```

---

## ♿ UX HEURISTICS CHECKLIST (from `/ux-heuristics`)

Run this against every page before committing. Target score: 10/10.

```
Visibility of System Status
  ☐ Loading states on all async actions
  ☐ Active nav item clearly indicated
  ☐ Form submission feedback (success/error)

Match Between System & Real World
  ☐ "Shop" not "Catalogue" · "Book a Tat" not "Schedule Appointment"
  ☐ "Monday - Depends" kept as-is (brand voice)
  ☐ Cape Town locale: R420 not $420, 10:00 not 10am

User Control & Freedom
  ☐ Close/dismiss on all modals
  ☐ Age gate can be bypassed (no hard block)
  ☐ Back navigation never broken

Consistency & Standards
  ☐ Primary CTA always neon green
  ☐ Destructive actions always red
  ☐ All times in 24h format (matching trading-hours.png)

Error Prevention
  ☐ Form validation before submit
  ☐ Phone number formatted hint: 072 xxx xxxx
  ☐ Email format validation

Recognition Over Recall
  ☐ Nav labels self-evident
  ☐ Service icons match labels
  ☐ No icon-only buttons without labels

Flexibility & Efficiency
  ☐ Keyboard navigable
  ☐ Skip to main content link

Aesthetic & Minimalist Design
  ☐ Every element earns its place
  ☐ Grain/noise is subtle, not distracting
  ☐ Glow effects used sparingly (max 2-3 per page)

Help & Documentation
  ☐ Contact info visible from every page (footer)
  ☐ Error messages say what to do, not just what went wrong
```

---

## 🗄️ SUPABASE SCHEMA

```sql
-- Products (Dispensary) — seed with prototype data
create table products (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  strain_type text check (strain_type in ('indica','sativa','hybrid')),
  description text,
  price_zar numeric(8,2),
  image_url text,
  available boolean default true,
  created_at timestamptz default now()
);

-- Seed data for prototype
insert into products (name, strain_type, description, price_zar, available) values
  ('Cape Haze',       'sativa',  'Energetic, citrus notes, great for daytime',   180.00, true),
  ('Obs OG',          'indica',  'Deep relaxation, earthy, perfect for nights',  160.00, true),
  ('Lower Main Haze', 'hybrid',  'Balanced hybrid, floral with a kick',          200.00, true),
  ('Kaapstad Kush',   'indica',  'Heavy-hitting local favourite',                220.00, true),
  ('Green Point',     'sativa',  'Uplifting, creative, lemony finish',           190.00, true),
  ('Observatory OG',  'hybrid',  'The house special. Enough said.',              250.00, true);

-- Bookings (Tattoo Studio)
create table bookings (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  email text not null,
  phone text,
  idea_description text,
  preferred_date date,
  status text default 'pending',
  created_at timestamptz default now()
);

-- Menu Items (Garage Grub)
create table menu_items (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  category text check (category in ('burgers','snacks','drinks','coffee')),
  description text,
  price_zar numeric(6,2),
  available boolean default true
);

-- Contact Submissions
create table contact_submissions (
  id uuid primary key default gen_random_uuid(),
  name text,
  email text,
  message text,
  service_interest text check (service_interest in ('dispensary','tattoo','grub','general')),
  created_at timestamptz default now()
);

-- FUTURE: Online Orders (schema ready, feature flagged off)
create table orders (
  id uuid primary key default gen_random_uuid(),
  customer_name text,
  customer_email text,
  customer_phone text,
  items jsonb,
  total_zar numeric(8,2),
  status text default 'pending',
  id_verified boolean default false,
  created_at timestamptz default now()
);
```

---

## 🚀 DEPLOYMENT

### Vercel

```bash
vercel --prod
```

Environment variables needed:
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

### next.config.ts

```typescript
const nextConfig = {
  images: {
    domains: ['your-supabase-project.supabase.co'],
    formats: ['image/avif', 'image/webp'],
  },
}
```

---

## 📋 BUSINESS INFO (for metadata + content)

```
Name:      DOPE
Address:   56 Lower Main Rd, Observatory, Cape Town, 7925
Phone:     072 113 2880
Email:     dope2025obs@gmail.com
Instagram: @dope.obs
Facebook:  dope.obs
Coords:    -33.9374, 18.4726 (Observatory, Cape Town)

Hours:
  Monday:    Depends
  Tue–Thu:   10:00–21:00
  Fri–Sat:   10:00–23:00
  Sunday:    10:00–21:00

Special:   Flash Fridays — R420
```

---

## ⚡ QUICK START COMMAND SEQUENCE

```bash
# 1. Init
npx create-next-app@latest . --typescript --tailwind --eslint --app
npx shadcn@latest init
npm i framer-motion @supabase/supabase-js next-themes

# 2. Copy assets
cp -r assets/* public/images/

# 3. Configure tokens
# Edit tailwind.config.ts with DOPE token system above
# Edit app/globals.css with CSS variables above

# 4. Build components in order:
# Navbar → HeroSection → MarqueeBanner → ServiceCards →
# GalleryGrid → HoursContact → Footer → Effects layer

# 5. Push to git
git add . && git commit -m "feat: DOPE website prototype"
git push origin main

# 6. Deploy
vercel --prod
```

---

## 🎯 DEFINITION OF DONE

A component is DONE when:
- [ ] It applies DOPE brand tokens (no hardcoded hex)
- [ ] Mobile-first responsive (test at 375px, 768px, 1440px)
- [ ] Keyboard navigable + focus states visible
- [ ] UX heuristics score: 10/10
- [ ] No AI-slop aesthetic patterns (checked against frontend-design anti-slop list)
- [ ] Framer Motion animation present and uses `prefers-reduced-motion`
- [ ] TypeScript types defined (no `any`)
- [ ] Pushed to git with descriptive commit message
