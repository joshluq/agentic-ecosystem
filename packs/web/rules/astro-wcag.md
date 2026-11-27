---
trigger: glob
globs: "**/*.astro, **/*.mdx, **/*.css"
---

# Astro SSG, Tailwind & WCAG 2.1 AA Rules (Web)

All pages and legal compliance portals in **Kilomenos Web** compile to zero-bloat static HTML (`output: 'static'`).

## 1. Static Architecture & Legal Content Collections
- Author pages in `src/pages/*.astro` and reusable semantic layouts in `src/layouts/*.astro`.
- Store legal documents (Terms, Privacy Policy, Cookies) as typed Markdown/MDX collections in `src/content/legal/*.md` with strict frontmatter (`title`, `effectiveDate`, `version`).
- Maintain a public `/account-deletion` (or `/eliminar-cuenta`) route with explicit 30-day deletion SLA to satisfy Google Play and App Store policies without requiring app login.

## 2. Performance & Accessibility Invariants
- **Core Web Vitals**: Target `>= 98` Performance (`LCP <= 1.2s`, `INP <= 200ms`, `CLS <= 0.05`) and `100/100` Accessibility, Best Practices, and SEO.
- **Zero Unnecessary Client JS**: Do not hydrate static legal or marketing content with client-side framework bundles.
- **WCAG 2.1 AA**: Enforce `>= 4.5:1` normal text contrast, sequential heading hierarchy (`h1` -> `h2` -> `h3`), visible keyboard focus rings, and semantic HTML landmarks (`<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`).
