# AlirezaRg — Game Play

A modern, cinematic 3D-animated gaming website built with React, TypeScript, GSAP, and Tailwind CSS.

## What it does

- Full-viewport hero video sequence with a cinematic click-to-play transition
- Scroll-triggered GSAP animations across every section
- Interactive product/feature cards with tilt and hover effects
- Story section with animated typography
- Contact section linking out to [codeiish.ir](https://www.codeiish.ir)

## Tech Stack

- React + TypeScript
- Vite
- Tailwind CSS
- GSAP (ScrollTrigger)

## Getting Started

Install dependencies and run the dev server:

```bash
npm install --legacy-peer-deps
npm run dev
```

Open [http://localhost:5175](http://localhost:5175) to view it.

## Project Structure

```
src/
  components/     # Navbar, Hero, About, Features, Story, Contact, Button
  constants/      # Nav items, social links, video sources
  lib/            # Utilities
public/
  img/            # Images
  videos/         # Hero and feature videos
  fonts/          # Custom fonts
```

## Editing Content

- **Hero copy** — `src/components/hero.tsx`
- **Contact section & CTA link** — `src/components/contact.tsx`
- **Navbar links & socials** — `src/constants/index.ts`, `src/components/navbar.tsx`
- **Favicon / branding** — `public/favicon.ico`, `public/icon1.png`, `public/icon2.png`, `public/apple-icon.png`

## License

MIT — see [LICENSE](LICENSE). Built on top of an MIT-licensed open-source template.
