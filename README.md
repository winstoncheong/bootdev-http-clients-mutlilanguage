# Boot.dev — Learn HTTP Clients, three languages

Notes and per-lesson reports from completing all three versions of Boot.dev's
**Learn HTTP Clients** course:

- **Learn HTTP Clients in Python** — 52/52 lessons complete
- **Learn HTTP Clients in Go** — 55/55 lessons complete
- **Learn HTTP Clients in TypeScript** — 53/53 lessons complete

The reports are a small [Astro](https://astro.build) static site. Every coding
lesson gets an exercise summary plus a [Pierre Diffs](https://www.npmjs.com/package/@pierre/diffs)
(`@pierre/diffs`) unified diff of starter code → submitted solution.

## Pages

| Route | Contents |
|---|---|
| `/` | Landing page with links to each course report |
| `/python/` | Chapters 1–9 · 27 coding-lesson diffs (pyfetch / asyncio) |
| `/go/` | Chapters 1–10 · 26 coding-lesson diffs (net/http, incl. the cURL CLI chapter) |
| `/typescript/` | Chapters 1–10 · 28 coding-lesson diffs (fetch API, incl. Runtime Validation with Zod) |
| `/comparison/` | Coding exercises compared across languages: basically-the-same vs meaningfully-different vs only-in-one-course, aligned by concept rather than chapter number |
| `/mcq-differences/` | How the multiple-choice quizzes differ between the three versions |

## Development

```bash
npm ci            # or: npm install
npm run build     # static build into dist/
npm run preview   # serve dist/ (default port 4322)
npm run dev       # Astro dev server with HMR
```

## Structure & notes

- `src/pages/` — one `.astro` page per report (`python`, `go`, `typescript`,
  `comparison`, `mcq-differences`, plus the landing `index`).
- `src/layouts/ReportLayout.astro` — shared layout (sticky top header,
  footer, Pierre client script).
- `src/styles/global.css` — all report styling (Astro-default-inspired dark
  theme, gradient headings, verdict tags, chapter pills).
- `public/diffs.json` — old/new file contents for all 81 Pierre diffs,
  keyed by lesson (e.g. `py1l1`, `go1l1`, `ts10l3`). Pierre
  renders from raw code here, so contents must **not** be HTML-escaped
  (`<`, `>`, `&`, `=>` as-is).
- Pierre rendering is **lazy**: the layout script is a ~4 KB
  `IntersectionObserver` loader that downloads Pierre + `diffs.json` only on
  pages containing diffs, and only tokenizes/renders a diff when it scrolls
  within ~900 px of the viewport (one render per animation frame). Until
  then, each diff shows a lightweight plain-`<pre>` fallback. Each rendered
  diff also gets a small toolbar — split/unified view, wrap/scroll, and
  expand/collapse all context — which re-renders it with new Pierre options
  via `FileDiff.setOptions()` + `rerender()`. The toolbar uses shadcn/ui
  Button/ToggleGroup styling (design-token CSS port) with Lucide icons.
- Python Chapters 1–6 were completed interactively before this report
  existed, so their diffs are reconstructed from the Boot.dev starter files
  by applying the required fix (verified against each lesson's tests /
  expected output where runnable locally). Python Chapters 7–9, and all Go
  and TypeScript diffs, come from the original browser runs.
- To update content: edit the `.astro` page(s) and/or `public/diffs.json`,
  then run `npm run build` and refresh the preview.
