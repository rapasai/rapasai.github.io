# RapasAI Lab — English Website Production Rules

This file governs additions to `en/`. It is an internal maintenance document, not a public article.

## Authoritative template

- Use `en/data-center/environment-agreement/index.html` (Data Center Noise and Waste Heat in Japan) as the existing article HTML and CSS template. **Use the shared external CSS files described below; do not copy the CSS into each HTML.** Do not independently change fonts, colors, sizes, margins, widths, layout, article shell, header, sidebar, citation panel, or footer.
- Reproduce the English article as one HTML page even when the source manuscript contains several chapters. Keep chapter and subsection headings in manuscript order. Do not create separate chapter, table-of-contents, or revision-history pages unless explicitly instructed.
- Preserve the original manuscript's words, tables, figures and references; do not add summaries or captions without authorization. Insert illustrations only at source-designated positions, retaining original files.
- Do not copy the Japanese website's HTML structure to English articles. Japanese and English article layouts differ.

## Shared CSS maintenance

- All English pages reference `en/assets/common.css` first. Home and Contact then reference `home.css` and `contact.css` respectively; Home retains its existing page-specific overrides.
- English research articles reference `article-common.css` next, followed by `data-center-article.css` or `dsn-article.css` according to the series. Preserve the existing order of rules and approved page-specific overrides (including the related-research cards in the thriving-city article). Do not merge differing layouts or alter the existing visual design.
- Additions must reuse the appropriate shared stylesheets; add only necessary page-specific rules. Any shared CSS changes must be tested against every affected page at desktop and mobile sizes.
- Consultation is a service page, not a research article. Place its entry under Data Center & Digital Infrastructure alongside the Japan and International shelves, without including it in research counts or Newly Added Articles. Use the existing English design and the approved copy and image; omit research-only sidebar, citation and publication information. Link to the existing English Contact page without altering its content or form.

## References and right sidebar

- Include `References — Chapter N` for each chapter at its original reference-list location. Use distinct anchors `references-N`; show **every** reference heading in the right-side `ON THIS PAGE` navigation.
- Each chapter and subsection must have a unique HTML ID and corresponding sidebar link. Recheck all IDs and links after conversion.
- The entire manuscript's tables must remain real selectable HTML tables; do not convert tables to images.

## Article identity and navigation

- Preserve the existing English article's `Author & Citation` block and format. Update article title, Japanese publication date, original Japanese URL, canonical English URL and image URL to the new article. The English publication date must not be invented.
- Use the English homepage shelf hierarchy for breadcrumbs: Home > Research Library > Data Center & Digital Infrastructure > Research on Japan > [GX shelf if relevant] > Research Article. Only add links to real destinations.
- The English homepage's accordion shelves are HTML `<details>`. A breadcrumb pointing to a shelf uses `../../index.html#SHELF-ID`. The homepage must open the target shelf and its ancestor shelves and scroll to it on arrival; ordinary default open/closed states must be preserved.
- `Newly Added Articles` must show all English articles included in the current addition batch; do not silently restrict the count. Also list each article in its appropriate Research Library shelf. Do not add unpublished future articles.

## Language versions and hreflang (site-wide)

- For equivalent Japanese and English pages hosted on this website, set `<html lang="ja">` or `<html lang="en">` as appropriate. Add `<link rel="alternate" hreflang="ja" href="...">` and `<link rel="alternate" hreflang="en" href="...">` to the HTML head of both pages, including self-reference and reciprocal reference.
- Use absolute HTTPS URLs matching each target page's canonical URL exactly. Each language version retains its own self-referencing canonical. Keep the XML sitemaps consistent with the canonical URLs and any language alternate annotations already maintained there.
- Apply this rule to equivalent home, contact, service and article pages. Do not pair unrelated pages or individual chapters with a full translated report unless they are equivalent. For an English full report corresponding to a Japanese report split into chapters, use the Japanese report's main entry page as the report-level counterpart, not its individual chapters or revision history.
- If no corresponding language page exists, omit hreflang. Where the Japanese original exists only on note and reciprocal annotations cannot be maintained, omit hreflang for that pair and retain the ordinary source link.
- When adding, translating, moving or revising pages, verify both versions, the language codes, self-reference, reciprocal references, canonical URL agreement, target existence, indexability and sitemap consistency. Include all necessary changes in the cumulative delivery ZIPs. Do not change visible content or design merely to implement language metadata. Disclose any live checks not performed.

## URLs and packaging

- Use a dedicated `en/data-center/<article-slug>/index.html` and an `assets/` directory with stable relative URLs to title and body figures. Use absolute HTTPS URLs for canonical and OGP.
- Add each new article to the existing root `sitemap.xml`, preserving existing URLs. Avoid `noindex` on public pages.
- Deliver two ZIPs: (1) complete current HP and (2) only files different from the provided baseline HP. Each package must stand on its own without relying on earlier, unuploaded patches.
- Preserve Japanese filenames. Some legacy ZIPs may contain CP437-decoded UTF-8 (mojibake) member names; normalize them to the intended UTF-8 filename when packaging, without editing the file bytes. Reject filename collisions. Do not rename files arbitrarily.
- Ensure data-center research articles reference the same shared CSS files in the same order as the canonical English template; retain only approved page-specific CSS. Validate all local images, anchors, title/metadata, reference headings and sidebar links, ZIP CRC and baseline differences. Test navigation in a browser where available; disclose any checks that could not be performed.
- Never change existing articles or styling outside the specifically approved scope.
