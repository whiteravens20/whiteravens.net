# White Ravens Home Page

[![Website](https://img.shields.io/badge/🌐-whiteravens.net-black)](https://whiteravens.net)
[![Deploy](https://github.com/whiteravens20/whiteravens.net/actions/workflows/deploy.yml/badge.svg)](https://github.com/whiteravens20/whiteravens.net/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-red?logo=ko-fi)](https://ko-fi.com/whiteravens20)

Source of **[whiteravens.net](https://whiteravens.net)** — the home page of the White Ravens community.

An English-only promotional site built with [Astro](https://astro.build) — the home page plus a privacy policy and terms of use: static output, no UI framework, ~1 KB of client JavaScript (theme toggle, scroll reveals, the HUD's clock), all assets self-hosted.

## Editing content

Home page copy lives in **[`src/content/copy.yml`](src/content/copy.yml)**; the privacy policy and terms of use are Markdown in **[`src/content/privacy.md`](src/content/privacy.md)** and **[`src/content/terms.md`](src/content/terms.md)**, with White Ravens Publisher's own in [`privacy-youtube.md`](src/content/privacy-youtube.md) and [`terms-youtube.md`](src/content/terms-youtube.md). Layout and styling never need to be touched to change wording.

Facts (URLs, email, social handles, analytics endpoint) live in **[`src/config/site.ts`](src/config/site.ts)**.

## Development

```bash
npm install
npm run dev        # dev server at http://localhost:4321
npm run build      # type-check + production build to dist/
npm run preview    # serve the production build locally
```

## Project structure

```
public/            served as-is: CNAME, healthz, favicons, manifest, robots.txt
src/
  assets/          raven logo (optimized at build time)
  components/      Hero, Hud (the visor around the logo), Instrument (its rings, drawn at build time),
                   Pillars, LinksStrip, Footer, ThemeToggle, Seo
  config/site.ts   site facts
  content/         copy.yml (all home page copy), privacy.md, terms.md, privacy-youtube.md, terms-youtube.md
  icons/           local icons that keep their own colours (YouTube)
  layouts/         Base.astro (head, CSP, theme init), Document.astro (long-form pages)
  pages/           index.astro, privacy/ and terms/ (index.astro + youtube.astro each), 404.astro
  scripts/         reveal.ts (scroll-triggered reveals), hud.ts (the HUD's clock and frame counter)
  styles/          tokens.css (design tokens, dark + light), global.css
```

## Branch strategy

| Branch | Purpose                                          |
|--------|--------------------------------------------------|
| `main` | Production — automatic deploy to GitHub Pages    |
| `dev`  | Development — active work, tested locally first  |

Push to `main` triggers the [deploy workflow](.github/workflows/deploy.yml): `npm ci` → `npm run build` → GitHub Pages (OIDC, no tokens). `/healthz` serves `OK` for uptime monitoring.

## Security & privacy

- Strict `Content-Security-Policy` meta tag; the only other origin is our own visit counter ([GoatCounter](https://www.goatcounter.com/) on our own server).
- Fonts and icons are self-hosted/inlined — no CDN or Google Fonts requests.
- CI: least-privilege workflow permissions, actions pinned to commit SHAs and checked against their tags, `npm ci` from the committed lockfile, `npm audit` with a documented allowlist + signature verification on every push and weekly, zizmor's audit of the workflows, CodeQL, Dependabot.

See [SECURITY.md](SECURITY.md) for the policy and reporting instructions.

## Accessibility

Dark theme by default with a persistent light-theme toggle, `prefers-reduced-motion` disables all animation (the HUD's clock keeps time, its frame counter stops), skip-to-content link, AA contrast in both themes. The HUD's rings, tape and gauge are decorative and hidden from assistive technology; its readouts are plain lists.

## History

Until 2026 this site was built on Jekyll, based on [jekyll-theme-minimal-resume](https://github.com/murraco/jekyll-theme-minimal-resume) by [murraco](https://github.com/murraco) — thanks! The Astro rewrite shares no code with it.

## License

[MIT](LICENSE)
