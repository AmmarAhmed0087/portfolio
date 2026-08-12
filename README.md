# Premium Portfolio — Next.js 15 + React 19 + TypeScript

A production-ready, fully responsive personal portfolio website with an Awwwards-style visual
finish: glassmorphism, gradient accents, scroll-triggered motion, and a dark/light theme system.

## Tech Stack

- **Next.js 15** (App Router) + **React 19** + **TypeScript**
- **Tailwind CSS** for styling, with a custom design-token system (light + dark)
- **Framer Motion** for scroll reveals, page/section transitions, and micro-interactions
- **Radix UI primitives** (Dialog, Tabs) styled as shadcn/ui-style components
- **Lucide Icons**
- **next-themes** for dark/light mode
- **react-hook-form + zod** for contact form validation
- **sonner** for toast notifications

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project Structure

```
src/
  app/                  # Routes, layout, metadata, sitemap, robots
  components/
    layout/             # Navbar, Footer
    sections/           # Hero, About, Skills, Services, Portfolio, Experience,
                         # Testimonials, Certifications, Blog, Contact
    shared/              # Reusable primitives: Reveal, SectionHeading, TiltCard,
                         # StatCounter, SkillBar, ThemeToggle, LoadingScreen, etc.
    ui/                  # Base UI primitives (Button, Card, Badge, Input, Dialog, Tabs...)
  data/                  # All editable content lives here (site.ts, projects.ts, skills.ts, ...)
  hooks/                 # useScrollProgress, useTypingEffect, useCountUp, useActiveSection...
  lib/                   # cn() utility, zod validation schemas
```

## Customizing Content

Almost everything on the site is driven by plain data files in `src/data/`. You do **not** need
to touch component code to update content:

| File | Controls |
|---|---|
| `src/data/site.ts` | Name, title, bio, stats, social links, resume URL, SEO keywords |
| `src/data/skills.ts` | Skill categories and progress bar values |
| `src/data/services.ts` | Service cards |
| `src/data/projects.ts` | Portfolio grid, categories, and modal content |
| `src/data/experience.ts` | Work/education timeline and achievements |
| `src/data/testimonials.ts` | Testimonial slider content |
| `src/data/certifications.ts` | Certification cards and blog posts |

### Replacing images

Hero, About, project, testimonial, and certification images currently point to Unsplash URLs as
placeholders. Swap them for your own images — either host them in `/public/images` and reference
them with a root-relative path (e.g. `/images/profile.jpg`), or use another remote host (add the
domain to `images.remotePatterns` in `next.config.mjs`).

### Resume

Place your resume PDF at `public/resume/your-resume.pdf` and update `resumeUrl` in
`src/data/site.ts`.

### Contact form

The form in `src/components/sections/contact-form.tsx` currently simulates a submission. Wire the
`onSubmit` handler to your provider of choice:

- A Next.js Route Handler (`src/app/api/contact/route.ts`) that sends email via Resend/SendGrid
- A form backend like Formspree or Web3Forms
- A serverless function

### Google Map

The embed in `src/components/sections/contact.tsx` uses a keyless Google Maps embed URL. Update
the `q=` query parameter with your city/address.

## Dark / Light Mode

Handled by `next-themes`, defaulting to dark mode with system preference support. Toggle lives in
the navbar (`src/components/shared/theme-toggle.tsx`). Color tokens are defined as HSL CSS
variables in `src/app/globals.css` for both `:root` and `.dark`.

## Accessibility

- Semantic landmarks, skip-to-content link, visible focus rings
- `aria-label`s on icon-only buttons and social links
- Form fields with associated labels and `aria-invalid`/`aria-describedby` error wiring
- Respects `prefers-reduced-motion`

## SEO

- Per-page metadata via the Next.js Metadata API (`src/app/layout.tsx`)
- Open Graph + Twitter card tags (replace `/public/images/og-image.jpg` with a real 1200×630 image)
- JSON-LD `Person` structured data
- `sitemap.xml` and `robots.txt` generated via `src/app/sitemap.ts` and `src/app/robots.ts`

Before deploying, update `seo.url` in `src/data/site.ts` to your real domain.

## Deploying to Vercel

1. Push this repository to GitHub/GitLab/Bitbucket.
2. Import the repository in [Vercel](https://vercel.com/new).
3. No environment variables are required for the default build. Add any you introduce for a real
   contact-form backend (e.g. `RESEND_API_KEY`) in the Vercel project settings.
4. Deploy — Next.js is auto-detected, no additional configuration needed.

## Performance Notes

- All images use `next/image` with explicit `sizes` for responsive loading
- Fonts are loaded via `next/font/google` (self-hosted, no layout shift)
- Sections below the fold rely on Framer Motion's `whileInView` so animations don't run until
  needed
- `reactStrictMode` and compression are enabled in `next.config.mjs`

## License

Free to use and modify for your own portfolio.
