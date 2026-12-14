# Daman Dogra — Portfolio

🌐 https://damandogra.github.io/

Personal portfolio covering geospatial data pipelines, point cloud processing, 3D city and subsurface models, and urban spatial analysis.

---

## Tech stack

- [Astro 5](https://astro.build) (static site, optimised images)
- [Tailwind CSS 4](https://tailwindcss.com)
- TypeScript
- IBM Plex Mono, self-hosted via `@fontsource`
- GitHub Pages and GitHub Actions for deployment

Features include a responsive layout with a mobile menu, an image lightbox, an "On this page" navigation on project pages, a sitemap, Open Graph/Twitter preview cards and a 404 page.

---

## File structure

```
├── public/                     ← served as-is (favicons, og.png, robots.txt)
├── src/
│   ├── assets/
│   │   ├── portrait.png        ← hero portrait
│   │   └── projects/<slug>/    ← project images (optimised at build time)
│   ├── components/             ← homepage sections and shared UI
│   ├── layouts/
│   │   ├── BaseLayout.astro    ← <head>, SEO tags, header and footer
│   │   └── ProjectLayout.astro ← single template for every project page
│   ├── lib/images.ts           ← resolves "/projects/..." paths to optimised images
│   ├── pages/
│   │   ├── index.astro         ← homepage
│   │   ├── 404.astro
│   │   └── projects/[slug].astro
│   ├── styles/global.css       ← colour tokens, fonts, base styles
│   └── config.ts               ← site content and project catalogue
└── astro.config.mjs
```

---

## Editing content

Shared content lives in **`src/config.ts`**: name, bio, skills, projects, experience and education. The GeoTOP narrative and figure values live in `src/components/GeoTopCaseStudy.astro`.

### Add a project

1. Put images in `src/assets/projects/<your-slug>/`.
2. Add an entry to `projects` in `src/config.ts`:

```ts
{
  name: "Project name",
  slug: "your-slug",                 // URL: /projects/your-slug/
  type: "tech",                      // "tech" | "thesis" | "web"
  description: "One-line summary for the card and SEO.",
  link: "https://github.com/...",
  linkLabel: "Source code",
  demo: "https://...",               // optional live demo / report
  demoLabel: "Open live map",
  skills: ["Python", "QGIS"],
  cover: "/projects/your-slug/cover.jpg",

  // Every section below is optional and only shows when filled in.
  summary: "…",
  context: "…",
  objective: "…",
  methodology: ["Step 1", "Step 2"],
  data: ["…"],
  process: ["…"],
  analysis: ["…"],
  results: ["…"],
  discussion: ["…"],

  // Visuals: an image path, or { src, caption }
  methodologyVisuals: [{ src: "/projects/your-slug/method.png", caption: "…" }],
  resultVisuals: [{ src: "/projects/your-slug/result.png", caption: "…" }],
  gallery: [{ src: "/projects/your-slug/extra.png", caption: "…" }],
}
```

Image paths are checked at build time. A typo fails the build with a clear message.

### GeoTOP case study

`/projects/geotop-3d/` uses `GeoTopCaseStudy.astro` through the existing dynamic project route. The shared `ProjectLayout.astro` provides the header, back link, lightbox, project navigation and footer; optional hero/body slots keep the narrative layout specific to GeoTOP. Other projects retain the default template.

The GeoTOP content comes from the November 2026 internship report, version 3, **GeoTOP in 3D on the Web**. Project prose is excerpted verbatim, removing only typesetting markup and report-internal cross-references; shared navigation and attribution remain website UI. Keep future copy aligned with that source rather than the earlier portfolio brief.

Source map:

- Cover metadata and abstract: project title, subtitle, dates, homepage description and About text.
- Introduction and methodology: research questions, contribution, region, pipeline and experimental setup.
- Results and conclusions: interpretation, limitations, recommendations and outcome.
- Appendix B: rule definitions and the 75-point height checks.
- Appendix C: route costs, L1 rule scores, three-build comparison and initial loading measurements (including the report's rounding).
- Personal reflection: closing excerpts.

Report illustration masters and optimised images live in `src/assets/projects/geotop-3d/`. The synthetic cover is contained, not cropped, in a 1,600 × 1,000 (8:5) image; `social.png` combines it with the report title in a 1,200 × 630 preview. Pipeline, route and harness diagrams retain the report's labels. The approved L2 comparison sheets are split at their panel dividers for a responsive grid. Each panel retains its original framing and credits, uses 20× vertical exaggeration, and is separate from the L1 chart measurements. HTML charts and tables expose their values as text and do not load a map or WebGL viewer. Captions, scope qualifications and attribution must stay with the figures. The report PDF and private implementation material are not distributed with the site.

`Figure.alt` optionally separates descriptive alternative text from a visible caption. Experience entries can link to a case study through `caseStudy: { href, label }`.

### Change colours

Edit the CSS variables at the top of `src/styles/global.css` (`--accent`, etc.).

---

## Development

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # production build in dist/
npm run preview   # serve the build locally
npm run check     # type-check
```

---

## Deployment

Deployed to GitHub Pages with GitHub Actions (`.github/workflows/deploy.yml`). Every push to `main` updates the site.

---

## Credits

Originally based on [devportfolio](https://github.com/RyanFitzgerald/devportfolio) by Ryan Fitzgerald, since redesigned and extended.

## License

MIT License. The original license is retained in `LICENSE.md`.
