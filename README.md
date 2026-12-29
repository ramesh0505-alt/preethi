# Preethi — Interactive Proposal Experience

A small interactive, scene-based web experience built with React and TypeScript. Its scenes guide a visitor through an animated introduction, a personalized name entry, a proposal, and celebration or ending states.

## Stack

- React 18 and TypeScript
- Vite
- Tailwind CSS
- Cloudflare Wrangler tooling for the configured deployment workflow

## Run locally

Requires Node.js 20.19 or newer.

```bash
npm install
npm run dev
```

Useful project commands:

```bash
npm run build
npm run lint
npm run typecheck
npm run preview
```

`npm run deploy` builds the app and invokes Wrangler. Configure and verify the Cloudflare account and target before deploying.

## Source layout

- `src/components/scenes/` — individual experience scenes
- `src/hooks/` — scene state and interaction hooks
- `src/utils/` — animation helpers
- `wrangler.jsonc` — Cloudflare project configuration

Review all names, messages, and media in the app before sharing a personalized deployment. The MIT license applies to original source code and documentation, not third-party content.
