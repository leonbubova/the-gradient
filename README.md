# The Gradient

Landing page for **The Gradient** — a WhatsApp channel and growing network for creatives in Cologne (Köln) who use AI tools in their daily work.

The Gradient shares curated tool finds, workflows, and ideas for people who treat AI as material, not a trend — designers, marketers, builders, and anyone making things with tools like Claude, Midjourney, Cursor, Runway, and more. The long-term goal is real-life meetups and a local network, but it starts with good content on a channel.

## Tech Stack

- **Server:** Zero-dependency Node.js (v22) HTTP server using only `node:http`, `node:fs`, and `node:path`. No framework — just `server.js`.
- **Frontend:** Static HTML + CSS, no build step. Served from the `public/` directory.
- **Hosting:** [Fly.io](https://fly.io) — Frankfurt region (`fra`), Docker-based deploy, auto-suspend/start machines for fast resume.

## Project Structure

```
server.js              — Static file server with clean URLs, MIME handling, health check
public/
  index.html           — Main landing page (single-page, all sections inline)
  style.css            — All styles (custom properties, animations, responsive)
  impressum.html       — Legal: Impressum (noindex)
  datenschutz.html     — Legal: Datenschutzerklärung (noindex)
Dockerfile             — Alpine-based, non-root user, built-in healthcheck
fly.toml               — Fly.io config (shared CPU, 256MB, auto-suspend/start)
```

## Server Details

- Serves static files from `public/` with appropriate MIME types and cache headers
- Clean URL routing: `/impressum` resolves to `/impressum.html`
- Directory traversal protection
- Health endpoint at `GET /healthz`
- HTML responses are served with `no-cache`, all other assets with 24h cache
- Security headers: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`

## Frontend Details

- **Fonts:** Outfit (sans, body) + Lora (serif, headings) via Google Fonts
- **Design system:** CSS custom properties for colors, type scale, and spacing — all defined in `:root`
- **Layout:** Single-page with four content sections, each numbered (`01`–`04`)
- **Visual effects:** Animated gradient mesh blobs in the hero (CSS `@keyframes` with staggered `animation-delay`), scroll-triggered reveal animations via `IntersectionObserver`, animated gradient text on the title, gradient-bordered CTA buttons
- **Responsive:** Fluid typography via `clamp()`, breakpoints at 768px and 480px
- **Accessibility:** `prefers-reduced-motion` support disables all animations
- **Inline JS only** — scroll reveal observer + email form submit handler (no backend wired up yet)

## Running Locally

```sh
node server.js
# → http://localhost:3000
```

No `npm install` needed — there are zero dependencies.

## Deploying

```sh
fly deploy
```
