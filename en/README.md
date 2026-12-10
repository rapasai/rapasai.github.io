# RapasAI Lab — English Website Production Rules

This file governs additions to `en/`. It is an internal maintenance document, not a public article.

## Authoritative template

- Use `en/data-center/environment-agreement/index.html` (Data Center Noise and Waste Heat in Japan) as the existing article HTML and CSS template. **Copy its existing CSS verbatim**. Do not independently change fonts, colors, sizes, margins, widths, layout, article shell, header, sidebar, citation panel, or footer.
- Reproduce the English article as one HTML page even when the source manuscript contains several chapters. Keep chapter and subsection headings in manuscript order. Do not create separate chapter, table-of-contents, or revision-history pages unless explicitly instructed.
- Preserve the original manuscript's words, tables, figures and references; do not add summaries or captions without authorization. Insert illustrations only at source-designated positions, retaining original files.
- Do not copy the Japanese website's HTML structure to English articles. Japanese and English article layouts differ.

## References and right sidebar

- Include `References — Chapter N` for each chapter at its original reference-list location. Use distinct anchors `references-N`; show **every** reference heading in the right-side `ON THIS PAGE` navigation.
- Each chapter and subsection must have a unique HTML ID and corresponding sidebar link. Recheck all IDs and links after conversion.
- The entire manuscript's tables must remain real selectable HTML tables; do not convert tables to images.

## Article identity and navigation

- Preserve the existing English article's `Author & Citation` block and format. Update article title, Japanese publication date, original Japanese URL, canonical English URL and image URL to the new article. The English publication date must not be invented.
- Use the English homepage shelf hierarchy for breadcrumbs: Home > Research Library > Data Center & Digital Infrastructure > Research on Japan > [GX shelf if relevant] > Research Article. Only add links to real destinations.
- The English homepage's accordion shelves are HTML `<details>`. A breadcrumb pointing to a shelf uses `../../index.html#SHELF-ID`. The homepage must open the target shelf and its ancestor shelves and scroll to it on arrival; ordinary default open/closed states must be preserved.
- `Newly Added Articles` must show all English articles included in the current addition batch; do not silently restrict the count. Also list each article in its appropriate Research Library shelf. Do not add unpublished future articles.

## URLs and packaging

- Use a dedicated `en/data-center/<article-slug>/index.html` and an `assets/` directory with stable relative URLs to title and body figures. Use absolute HTTPS URLs for canonical and OGP.
- Add each new article to the existing root `sitemap.xml`, preserving existing URLs. Avoid `noindex` on public pages.
- Deliver two ZIPs: (1) complete current HP and (2) only files different from the provided baseline HP. Each package must stand on its own without relying on earlier, unuploaded patches.
- Preserve Japanese filenames. Some legacy ZIPs may contain CP437-decoded UTF-8 (mojibake) member names; normalize them to the intended UTF-8 filename when packaging, without editing the file bytes. Reject filename collisions. Do not rename files arbitrarily.
- Compare each article's CSS directly with the canonical English template; ensure it is **identical**. Validate all local images, anchors, title/metadata, reference headings and sidebar links, ZIP CRC and baseline differences. Test navigation in a browser where available; disclose any checks that could not be performed.
- Never change existing articles or styling outside the specifically approved scope.
