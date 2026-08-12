# EmmyWeb Design Agency — Premium Website

A world-class, conversion-focused marketing website for **EmmyWeb Design Agency**.

## Tech Stack

- **React 19** + **TypeScript**
- **Vite 8**
- **Tailwind CSS v4**
- **Framer Motion** (premium animations)
- **Lucide React** (icons)

## Features

- Sticky, intelligent navbar (transparent → solid on scroll)
- Breathtaking hero with continuous morphing visual (blob → logo → globe → laptop → floating UI)
- Fully animated service cards, portfolio grid, process timeline
- Animated statistics counters
- Testimonial carousel
- Highlighted pricing cards
- Smooth FAQ accordion
- Contact form with loading & success states
- Mobile-first responsive design
- SEO-optimized meta tags
- Accessibility-conscious markup
- Production-ready code structure

## Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Project Structure

```
src/
├── components/
│   ├── Navbar.tsx
│   ├── Hero.tsx
│   ├── HeroVisual.tsx      # Interactive morphing animation
│   ├── Services.tsx
│   ├── Portfolio.tsx
│   ├── WhyUs.tsx
│   ├── Process.tsx
│   ├── Testimonials.tsx
│   ├── Pricing.tsx
│   ├── FAQ.tsx
│   ├── Contact.tsx
│   └── Footer.tsx
├── App.tsx
├── main.tsx
└── index.css               # Tailwind + custom theme
```

## Design System

| Token          | Value     |
|----------------|-----------|
| Primary Blue   | `#2563EB` |
| Black          | `#0A0A0A` |
| Light Gray     | `#F8F9FB` |
| Accent Yellow  | `#F4C542` |
| White          | `#FFFFFF` |

Typography: Inter (Google Fonts)

## Deployment

The production build (`npm run build`) outputs to `dist/`.  
Deploy easily to Vercel, Netlify, Cloudflare Pages, or any static host.

---

Built to impress international clients from the US, UK, Canada, Australia & Europe.
