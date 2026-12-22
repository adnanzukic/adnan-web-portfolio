
# Adnan Web Portfolio (`adnanweb.space`)

A modern, responsive web portfolio and freelance service website built for showcasing web design and frontend development services tailored to small local businesses.

**Live Demo:** [adnanweb.space](https://adnanweb.space)

---

## Features

- **Multi-page Architecture:** Dedicated pages for Home, About, Services, Portfolio, and Contact (plus a custom 404 page).
- **Interactive Demo Previews:** Includes standalone live demo sites embedded directly in the project:
  - **Brijačnica "Oštra Britva"** (Barbershop demo)
  - **Salon "Pramen"** (Hair salon demo)
- **Portfolio Showcase:** Categorized project previews covering various niches (E-commerce, Gym, Law Firm, Restaurant, Barbershop, Hair Salon).
- **Responsive UI & Animations:** Smooth scroll-based section animations (`AnimatedSection`) and mobile-friendly navigation.
- **Accessible UI Components:** Built using reusable, accessible components from shadcn/ui and styled with Tailwind CSS.
- **Testing Setup:** Configured with Vitest for unit and component testing.

---

## Tech Stack

- **Core:** React, TypeScript, Vite
- **Styling:** Tailwind CSS, PostCSS
- **UI Library:** shadcn/ui (Radix UI primitives)
- **Testing:** Vitest
- **Linting:** ESLint
- **Deployment:** Vercel (`vercel.json`)

---

## Project Structure

```text
adnan-web-portfolio-main/
├── public/
│   ├── demo/
│   │   ├── brijacnica-ostra-britva/   # Standalone barbershop demo site
│   │   └── salon-pramen/              # Standalone hair salon demo site
│   └── slike/                         # Portfolio showcase images
├── src/
│   ├── assets/                        # Static assets (hero bg, project thumbnails)
│   ├── components/
│   │   ├── ui/                        # shadcn/ui reusable components
│   │   ├── AnimatedSection.tsx        # Scroll animation wrapper
│   │   ├── Footer.tsx
│   │   ├── Header.tsx
│   │   └── NavLink.tsx
│   ├── hooks/                         # Custom React hooks (use-mobile, use-toast)
│   ├── lib/                           # Utility functions and contact logic
│   ├── pages/                         # Route pages (Index, About, Services, Portfolio, Contact, NotFound)
│   └── test/                          # Vitest setup and test files
├── index.html
├── package.json
├── tailwind.config.ts
├── tsconfig.json
├── vercel.json
└── vite.config.ts
