# Konveksi Misju

Company profile and product catalog website for **Konveksi Misju**, a garment and bag manufacturing business.

The site presents the workshop's story, product gallery, and partner information, and is intended as a single-page marketing presence for prospective clients.

## Features

- **Hero section** with brand imagery
- **Product gallery** covering ten bag and garment products
- **About section** describing the workshop
- **Partners section** for client and collaborator logos
- **Responsive layout** with smooth section scrolling

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | React 19 |
| Build tool | Vite |
| Styling | Tailwind CSS |
| Linting | ESLint |

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:5173 in your browser.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project structure

```
src/
  components/    # Navbar, Hero, Hero_Bottom, About, Gallery, Partners, Footer
  assets/        # Product and brand images
  App.jsx        # Page composition
  index.css      # Tailwind entry point
public/          # Static assets (logo)
```

## Deployment

The production build is a static bundle in `dist/`, deployable to any static host such as Vercel, Netlify, or Cloudflare Pages.
