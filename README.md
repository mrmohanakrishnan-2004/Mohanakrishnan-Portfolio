# Mohanakrishnan — Full Stack Developer Portfolio

Responsive personal portfolio built with **React**, **Vite**, and **Tailwind CSS**, featuring dark/light themes, an interactive welcome screen, project showcases, a downloadable resume, and direct email/WhatsApp contact links.

- **Live Site:** https://mohanakrishnan-portfolio.mrmohanakrishnan2004.workers.dev/
- **Repository:** https://github.com/mrmohanakrishnan-2004/Mohanakrishnan-Portfolio

---

## Tech Stack

- **Frontend:** React 19, Vite
- **Styling & Animations:** Tailwind CSS v4 (`@tailwindcss/vite`), Framer Motion, AOS (`aos`)
- **Linting:** ESLint

---

## Project Structure

```text
.
├── public/         # Static assets (resume, media, icons)
├── src/            # React components, styles, and portfolio data
├── index.html      # App entry HTML
├── vite.config.js  # Vite configuration
└── package.json
```

---

## Getting Started

### Install & Run Locally

```powershell
npm ci
npm run dev
```

### Build & Preview Production

```powershell
npm run build
npm run preview
```

The production build outputs to `dist/` and can be deployed to Cloudflare Workers / Pages or any static host.

### Lint

```powershell
npm run lint
```
