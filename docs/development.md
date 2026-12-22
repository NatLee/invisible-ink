[Back to the README](../README.md)

# Development

You need [Node.js](https://nodejs.org/) 22 (CI uses 22).

```bash
git clone https://github.com/NatLee/invisible-ink.git
cd invisible-ink
npm ci
npm run dev
```

Then open <http://localhost:3000/invisible-ink/>. The app lives under `/invisible-ink/` even locally,
because that is its path on GitHub Pages (`basePath` in [`next.config.mjs`](../next.config.mjs)), so
`http://localhost:3000/` gives a 404.

Before sending a change, run the same checks as CI:

```bash
npm run lint        # ESLint 10 (eslint .)
npm run typecheck   # tsc --noEmit
npm test            # Vitest unit tests for lib/
npm run build       # static export to out/
```

The text tools are plain functions in `lib/` with no React in them, so they are easy to test:

| File | What it does |
|---|---|
| `lib/injector.ts` | `injectZeroWidth()` and the Debug view helpers |
| `lib/homoglyph.ts` | `applyHomoglyph()` and the lookalike table |
| `lib/shuffle.ts` | `shuffleFragments()` |
| `lib/text.ts` | shared helpers: split into whole characters, safe URI encoding |
| `app/page.tsx` | the page; `components/` holds the panels and controls |

The README images are made from `docs/images/src/` (HTML rendered with a headless browser, plus a
screenshot script); the comments at the top of each file say how.

## Deployment

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs lint, type check, tests and the build on every
pull request. On a push to `main` it also uploads `out/` and deploys it to GitHub Pages. For that, the
repository's **Settings → Pages → Build and deployment → Source** has to be **GitHub Actions**.

If you fork it under another name, change `basePath` in `next.config.mjs` to `/<your-repo-name>`.
