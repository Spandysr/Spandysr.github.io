# Spandana S R — Portfolio

A recruiter-focused portfolio for AI/ML, GenAI, and cybersecurity roles, built with React, TypeScript, and Vite, and deployed publicly at [https://spandanasr.me](https://spandanasr.me) via GitHub Pages.

Project and profile content is maintained in [`src/data/portfolio.ts`](src/data/portfolio.ts), and the canonical site URL (`SITE_URL`) is defined in [`src/config/site.ts`](src/config/site.ts).

## Local development

```bash
npm ci
npm run dev
```

## Checks

```bash
npm run build
npm run lint
npm run preview
```

## Deploy to GitHub Pages

1. In **Settings → Pages**, set **Source** to **GitHub Actions**.
2. Confirm the custom domain is set to `spandanasr.me` and **Enforce HTTPS** is enabled once DNS verification completes.
3. Push or merge changes to `main`. The [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) workflow builds `dist/` with Node 24 and publishes it to GitHub Pages.

The site is a fully static Vite build (`base: "/"`). No server runtime, API keys, or environment variables are required. Vite copies `public/CNAME`, `public/robots.txt`, `public/sitemap.xml`, `public/og-image.svg`, and the downloadable resume (`public/Spandana_S_R_Resume_Website.pdf`) into `dist/`.

## Content and assets

- Update profile, projects, experience, education, skills, certifications, and contact information in `src/data/portfolio.ts`.
- The website resume is `public/Spandana_S_R_Resume_Website.pdf`.
- The canonical domain `https://spandanasr.me` is hardcoded in `src/config/site.ts`, `public/CNAME`, `index.html`, `public/sitemap.xml`, `public/robots.txt`, and `public/og-image.svg`.
- Project cards only render code links for repositories that were checked. No live demo URLs are currently listed.
- The hero uses `/hero-clean.webp` as its base and reveals `/hero-ai.webp` through a soft, cursor-driven mask. The source PNGs are kept in `public/hero-clear.png` and `public/hear-ai.png`.
- The reveal follows mouse, pen, and touch input, and the “Reveal AI mode” control provides a keyboard-accessible persistent reveal. Touch gestures preserve vertical page scrolling, and reduced-motion preferences disable continuous blob morphing.
- Project cards and the Contact section include one-shot viewport reveal animations that honor reduced-motion preferences.

The original MIT license and its copyright notice are preserved in [`LICENSE`](LICENSE).
