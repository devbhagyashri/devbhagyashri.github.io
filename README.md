# devbhagyashri.github.io

My personal portfolio: **https://devbhagyashri.github.io/**

A single, hand-built page with no framework and no build step:

- Semantic, accessible HTML (skip link, landmarks, visible focus, reduced-motion support)
- Light and dark themes that follow the system, with a manual toggle that's remembered
- Responsive layout in plain CSS (grid, `clamp()` type scale, `color-mix()`), with a mobile menu
- A little vanilla JavaScript for the mobile menu, scroll reveal and the active section in the nav
- SEO: Open Graph and Twitter cards, canonical URL, JSON-LD (`Person`, `ProfessionalService`, `WebSite`), `robots.txt` and `sitemap.xml`

Served by GitHub Pages from the `main` branch. To preview it locally, open `index.html` or run `npx serve .`.

## Updating content

- **Project screenshot:** put the image in `img/` and add
  `<img src="img/name.webp" alt="" width="1200" height="750" loading="lazy" decoding="async">`
  as the first child of that project's `.card__visual`. The coloured label hides itself.
  Only publish screenshots you have permission to share.
- **Recommendation:** copy the `<figure class="quote">` block from the comment in the
  Recommendations section into `.quotes`. Use the person's exact words, with their permission.
  The quote grid stays hidden while it is empty.
- After a content change, update `<lastmod>` in `sitemap.xml`.
