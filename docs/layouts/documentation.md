# Documentation layout

For product and system documentation: guides, reference pages and a changelog. motifspec.com will be its first site. Declare it with `layout = "documentation"` (see `README.md`, Layouts).

## Status

Complete since 1.19.0: the docs shell with its page navigation (`docs-shell.md`), search (`search.md`) and the version and repository link in the header (`site-header.md`), page actions (`page-actions.md`), the page footer with previous and next (`page-footer.md`), a Markdown copy of each page, and the component preview (`component-preview.md`), with every shared component, including steps, tabs, disclosures and keyboard keys, plus the table of contents, heading anchors and the ornaments.

Since 1.20.0, the token table (`token-table.md`) for reference pages generated from a design system's tokens. Don't write classes for anything MotifSpec doesn't define; the checker fails on them.

## Shell

Every page is in the wide container, `cx-container--wide` (`size.container.wide`, 90rem), not the page container the other layouts use: the header, the landing page, the docs shell and the footer, so their edges line up. It leaves room for three columns a section's space apart (`space.section.md`). The prose still stops at `size.measure.prose`; the extra width goes to specimens, previews and the space between the columns. In Hugo, `site-header.html` adds it to the header; add it to the site's own containers.

The site header and footer, and between them, on every page but the landing page, the docs shell (`docs-shell.md`): grouped page navigation on the left, the page in the middle and "On this page" (the table of contents) on the right when there is room. Below `size.breakpoint.lg` both move into the header (`site-header.md`): the page navigation into its menu, with the external links, the changelog and the theme toggle, and "On this page" into a panel that appears once the page scrolls. In Hugo, see `docs/hugo.md` (A documentation page).

## Page templates

<!-- caption: Page templates -->
| Template | Order | Dominant | Secondary |
|---|---|---|---|
| **Landing** | Header → statement (`cx-page-head--landing`: display h1, lede, a primary button to Getting started and a secondary one, and an optional `cx-page-head__note` such as the product's status) on the frost → why the product exists, in a sentence or two and a set of feature cards (`feature-card.md`) → entry points to each section, as feature cards → footer. Full width, outside the docs shell. | The statement and its call to action | Why, entry points, the backdrop |
| **Article** | Header → breadcrumb, title and lede → any alerts about the page, such as a deprecation (`alert.md`) → TOC + prose with figures, code blocks, callouts and tables → edit link and last updated → previous and next → footer | The prose column | TOC, page actions |
| **Reference table** | Header → title and one-line intro → the table (tokens, icons, rules) → footer | The table | Intro |
| **Changelog** | Header → title → releases, newest first, each with its version, date and changes → footer | The releases | Dates |
| **404** | Header → h1 "Page not found" → links to the docs home and search → footer | Heading and the routes out | |

## Components

Every shared component, plus the components whose doc lists `documentation` under `layouts:`. Catalogue numbers, accession labels, project cards and post rows belong to the portfolio.

## Decoration

- The landing page: the head of the backdrop behind the statement and the foot behind the footer, as on a portfolio's home page (`backdrop.md`).
- Every page in the docs shell: the side of the backdrop, down the left edge behind the navigation, fading out before the article. Below `size.breakpoint.lg`, the foot behind the footer instead.
- No ornaments: no end mark, and no ornament glyphs in articles.

## Headings

- One `<h1>` per page.
- Every `<h2>` in an article has an id and a heading anchor; `<h3>`s in long pages may have one too (`heading-anchor.md`).

## Choosing a stack

<!-- caption: Choosing a stack -->
| The project | Use |
|---|---|
| Already has a stack | Keep it. MotifSpec adapts to the project, not the reverse. |
| A new documentation site | Hugo with the module (`docs/hugo.md`). |
| Documentation inside an app | The app's own framework, with `@aitrien/motifspec` from npm and the components' markup. |
