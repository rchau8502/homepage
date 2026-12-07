# Rich Chau — portfolio

A hand-written portfolio, résumé, and project archive. No framework, no build step, no tracking.

**Live:** [rchau8502.github.io/HomePage](https://rchau8502.github.io/HomePage/)

[![Homepage screenshot](assets/home.webp)](https://rchau8502.github.io/HomePage/)

## Pages

| Page | What it holds |
| --- | --- |
| [`index.html`](index.html) | Hero, six selected projects, about, résumé snapshot, contact |
| [`work.html`](work.html) | Every project, grouped into live products, experiments, and works in progress |
| [`skill.html`](skill.html) | The tools I actually ship with, plus the practices behind the work |
| [`404.html`](404.html) | GitHub Pages fallback for broken links |

## Selected projects

| Project | What it is | Live |
| --- | --- | --- |
| [VoidLens](https://github.com/rchau8502/voidlens) | Chinese-first Warframe price check, relic planner, riven pricing, Windows OCR overlay | [voidlens.vercel.app](https://voidlens.vercel.app) |
| [AntTrail](https://github.com/rchau8502/AntTrail) | UC Irvine degree planner, Canvas client, 349 retrieval cards, 42 campus guides | [anttrail-six.vercel.app](https://anttrail-six.vercel.app) |
| [TimeFlowCodec](https://github.com/rchau8502/TimeFlowCodec) | Screen-content codec and 22.39× telemetry compression, C99 + WASM | [Playground](https://rchau8502.github.io/TimeFlowCodec/) |
| [Spot the Chibi](https://github.com/rchau8502/spot-the-chibi) | 57-card PG(2,7) game, verified across all 1,596 pairs, PWA + iOS | [spotthechibi.vercel.app](https://spotthechibi.vercel.app) |
| [All-In Bridge](https://github.com/rchau8502/all-in-bridge) | 35-lesson bilingual contract bridge bootcamp | [Play](https://rchau8502.github.io/all-in-bridge/) |
| [ZotFood](https://zotfood.vercel.app) | Dorm cooking and macros: iOS app, OCR, HealthKit, $2.50 meals | [zotfood.vercel.app](https://zotfood.vercel.app) |
| [ArtQuest](https://anime-dojo-mu.vercel.app) | iPad drawing atelier: PencilKit layers, time-lapse replay, AI critique | [anime-dojo-mu.vercel.app](https://anime-dojo-mu.vercel.app) |
| [Re:Story](https://github.com/rchau8502/re-story) | Local-first story writing with world memory and branches | [Re:Story](https://rchau8502.github.io/re-story/) |

## Stack

- Semantic HTML, one shared `styles.css`, and no JavaScript beyond a `<head>` flag that enables the hero animation.
- Type is [Newsreader](https://fonts.google.com/specimen/Newsreader) for display and [Manrope](https://fonts.google.com/specimen/Manrope) for text, loaded from Google Fonts with `display=swap`.
- Project screenshots are 1280×800 WebP files captured from the running apps.
- `assets/og-card.jpg` is the 1200×630 social card used by the main pages.

## Structure

```
.
├── index.html          # homepage
├── work.html           # project archive
├── skill.html          # tools and practice
├── 404.html            # Pages fallback
├── company.html        # old URL, redirects to work.html
├── styles.css          # the only stylesheet
├── assets/             # screenshots, avatar sizes, social card
├── sitemap.xml
├── robots.txt
├── .nojekyll           # serve files as-is, skip Jekyll
├── LICENSE
└── README.md
```

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

Any static server works — the pages have no runtime dependencies.

## Editing notes

- Change colours, spacing, and type in the tokens at the top of `styles.css`; pages only reference those variables.
- New project screenshots: 1280×800, WebP quality ~82, saved in `assets/`. Keep `width` and `height` on the `<img>` so the layout does not jump.
- Update `sitemap.xml` `lastmod` when a page's content changes.
- The social card is generated once with Pillow; regenerate or replace `assets/og-card.jpg` (1200×630) if the headline changes.

## Deploy

GitHub Pages serves `main` from the repository root. Push and wait for the Pages build:

```sh
git add -A
git commit -m "Rebuild the site around shipped work"
git push origin main
```

Pages takes a minute or two. `https://rchau8502.github.io/HomePage/` should show the new homepage, and `/work.html`, `/skill.html` should resolve directly.

## Accessibility and performance

- Skip link, visible focus rings, and AA-contrast text on the paper background.
- `prefers-reduced-motion` turns off the hero entrance; the animation is also skipped when JavaScript is unavailable.
- Images are lazy-loaded below the fold with explicit dimensions; fonts are preconnected.
- The résumé has a print stylesheet — `Cmd/Ctrl + P` gives a clean one-column document.

## Contact

- Email: [rich.chao288@gmail.com](mailto:rich.chao288@gmail.com)
- GitHub: [@rchau8502](https://github.com/rchau8502)
- Instagram: [@rchau8502](https://www.instagram.com/rchau8502/)

## License

[MIT](LICENSE) © 2026 Rich Chau
