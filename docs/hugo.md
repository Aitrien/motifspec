# Using MotifSpec in Hugo

The module ships the components as Hugo partials and the Markdown render hooks that turn content into them, so a site writes its page templates and content and nothing else. The partials follow `docs/components/*.md`; when a partial and its doc disagree, the doc is the contract and the partial is the bug.

## Setup

```toml
[module]
  [[module.imports]]
    path = "github.com/aitrien/motifspec"

[markup.highlight]
  noClasses = false

[markup.goldmark.parser]
  wrapStandAloneImageWithinParagraph = false   # standalone images reach render-image.html, so they can become figures
  [markup.goldmark.parser.attribute]
    block = true                              # {caption="…"} on tables, {file="…"} on code, {width="prose"} on figures
```

Pin a release with `hugo mod get github.com/aitrien/motifspec@vX.Y.Z`. The module mounts `dist/` at `assets/motifspec`, `fonts/` at `static/fonts` and `layouts/` at `layouts`. The shell partials publish the stylesheet and scripts at `/cx/`: one level below the site root, because the stylesheet's font URLs are `../fonts/…`, and not `/motifspec/`, which on GitHub Pages belongs to the motifspec repository's own Pages site.

## The page shell

```go-html-template
<!doctype html>
<html lang="{{ site.Language.LanguageCode }}">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  {{ partial "motifspec/head.html" . }}
  {{ partial "motifspec/favicon.html" . }}
  {{/* the site's own <title> and meta description */}}
</head>
<body class="cx-backdrop-page">
  {{ partial "motifspec/body-start.html" . }}
  {{ partial "motifspec/site-header.html" . }}
  <main id="main" tabindex="-1">{{ block "main" . }}{{ end }}</main>
  {{/* the site's footer (site-footer.md) */}}
  {{ partial "motifspec/body-end.html" . }}
</body>
</html>
```

<!-- caption: Page shell partials -->
| Partial | What it writes |
|---|---|
| `motifspec/head.html` | The stored-theme snippet, font preloads, `codex.css` and `codex.js`, in that order. |
| `motifspec/favicon.html` | The mark, the acorn, as the site's favicon: `dist/favicon.svg`, published at `/cx/` and fingerprinted. It is `color.ornament.rest` in each theme. |
| `motifspec/body-start.html` | Call with the page. On the home page, the head of the backdrop (on a documentation site's other pages, the side); then the icon sprite and the skip link to `#main`. |
| `motifspec/site-header.html` | `site-header.md`: wordmark from `site.Title` and `site.Params.role`, nav from `site.Menus.main` and the theme toggle. A menu entry is current when its `identifier` is the page's section; one whose URL starts with `http` gets the outward arrow. With `params.motifspec.search = true`, search comes first (`search.md`); with `params.motifspec.version` (and `changelog`, a URL), the version comes before the theme toggle. With `params.motifspec.layout = "documentation"`, it adds "On this page" and the menu, which take over below `size.breakpoint.lg` (`site-header.md`, In a documentation site). |
| `motifspec/body-end.html` | The foot of the backdrop, behind the footer, and `plate.js`, which settles the home page's contours and lets the pointer warm them. |

The footer stays in the site: its columns are the site's own links and colophon. Use the markup in `site-footer.md`.

### A documentation page

A site using the documentation layout (`docs/layouts/documentation.md`) puts the docs shell inside `<main>`'s place, so the page shell above changes to:

```go-html-template
<body class="cx-backdrop-page cx-backdrop-page--side">
  {{ partial "motifspec/body-start.html" . }}
  {{ partial "motifspec/site-header.html" . }}
  <div class="cx-container cx-container--wide cx-docs">
    {{ partial "motifspec/docs-nav.html" . }}
    <main id="main" class="cx-docs__main" tabindex="-1" data-pagefind-body>{{ block "main" . }}{{ end }}</main>
  </div>
  {{/* the site's footer (site-footer.md) */}}
  {{ partial "motifspec/body-end.html" . }}
</body>
```

With `params.motifspec.layout = "documentation"`, `body-start.html` writes the side of the backdrop on every page but the home page, and `cx-backdrop-page--side` puts it down the left edge; below `size.breakpoint.lg` the foot shows instead (`backdrop.md`). The home page is the landing page: full width, outside the docs shell, with `<body class="cx-backdrop-page">` and the head of the backdrop, as in the page shell above.

An article page's `main` block, in order: the page head, with `breadcrumb.html` before the h1 and `page-actions.html` after the lede; any alerts (`alert.html`); `article.html`, `page-footer.html`, then `pagination-docs.html`.

### A Markdown copy of each page

The module defines a `markdown` output format that writes `index.md` beside each page's `index.html`: the title, the description and the page's Markdown source. Copy page and View as Markdown use it, and so can an AI assistant. A site turns it on for the kinds of page it wants:

```toml {file="hugo.toml"}
enableGitInfo = true  # Lastmod from Git, for "Last updated"

[outputs]
  home = ["html", "markdown"]
  page = ["html", "markdown"]
  section = ["html", "markdown"]

[params.motifspec]
  layout = "documentation"
  sourceURL = "https://github.com/owner/repo/blob/main/"
```

The templates are `layouts/page.markdown.md`, `section.markdown.md` and `home.markdown.md`; a site's own file at the same path wins.

### Steps from Markdown

Steps (`steps.md`) come from an ordered list with `{.cx-steps}` on the line after it, which needs Goldmark's block attributes:

```toml {file="hugo.toml"}
[markup.goldmark.parser.attribute]
  block = true
```

### Search

Search (`search.md`) reads a Pagefind index of the built site. Turn it on in the header with `params.motifspec.search = true`, and run Pagefind after Hugo, at an exact version, so the index and its script are written into the site:

```sh
hugo --gc --minify && npx pagefind@1.5.0 --site public
```

`data-pagefind-body` on the docs shell's `<main>` (above) tells Pagefind to index only the page's own content, so the header, navigation and site footer stay out of the results; the partials mark the table of contents, page actions, page footer and pagination `data-pagefind-ignore`. Pagefind then indexes only pages that have it, so give it to every page that should be found. Search needs script; without it the trigger stays hidden, and the navigation reaches every page.

## Component partials

Every partial below is called as `partial "motifspec/<name>.html" <context>`.

<!-- caption: Component partials -->
| Partial | Doc | Context |
|---|---|---|
| `article.html` | `prose.md`, `table-of-contents.md`, `ornament.md` | `dict "page" . "toc" "always"`, `"auto"` (the TOC at three or more h2s) or `"never"` (for a page such as a changelog, whose headings repeat). Ends the prose with the end mark, so the content must end with a paragraph; on a documentation site, no end mark (`docs/layouts/documentation.md`, Decoration). |
| `project-card.html` | `project-card.md` | `dict "page" . "level" 2` (the heading level that fits the page outline; default 3). |
| `post-list-item.html` | `post-list-item.md` | `dict "page" . "level" 3`. Writes an `<li>`, so put it in `<ol class="cx-posts">`. |
| `feature-card.html` | `feature-card.md` | `dict "title" "…"`, plus `"text"` (Markdown), `"icon"` (a key listed for feature cards) or `"number"` (`"01"`), `"label"`, `"level"` (default 3), and either `"href"` (on the title, or on a line at the foot named by `"more"`) or `"actions"`: a slice of `dict "text" "…" "href" "…"` with `"primary" true` or `"external" true`. Writes an `<li>`, so put it in `<ul class="cx-features" role="list">`, or an `<ol>` for steps. |
| `accession/label.html` | `accession-label.md` | `dict "page" . "variant" "lead"` above the title, or `"card"` after the article (shown on a phone). |
| `accession/id.html` | `accession-label.md` | A page. The compact number, date and reading time line. |
| `accession/status.html` | `accession-label.md` | `live`, `building` or `archived`. |
| `figure.html` | `figure.md` | `dict "image" <resource> "alt" "…" "caption" <HTML> "plate" 1`, plus `"eager" true` for the largest image above the fold and `"prose" true` to keep it to the text measure. |
| `specimen-plate.html` | `specimen-plate.md` | `dict "src" "illustrations/x.svg" "caption" "…"`, plus `"label"` for one a reader needs, `"poster"` for a video and `"wide" true` for 16:10. Inlines an `.svg` or `.html` asset (`"motifspec/plate.html"` is the contour survey) or plays an `.mp4` or `.webm`, in the frame with its pause control and "Plate 0" caption. |
| `table-of-contents.html` | `table-of-contents.md` | A page. `article.html` already calls it. |
| `tags.html` | `tag.md` | `dict "page" . "max" 3`. |
| `tag-filter.html` | `tag.md` | `dict "section" "work" "current" nil` on a section page, or `dict "section" "" "current" .` on a term page. |
| `filed-under.html` | `tag.md`, `docs/layouts/portfolio.md` | A page. "Filed under" and its tags, after an article. |
| `pagination-entries.html` | `pagination.md` | `dict "page" . "label" "Post navigation" "noun" "Post"`. Previous and next in the page's section, oldest first. |
| `pagination-pages.html` | `pagination.md` | `dict "pager" $pager "label" "Writing pages"`. Pages of a paginated list; nothing when it fits on one page. |
| `docs-nav.html` | `docs-shell.md` | A page. The documentation layout's navigation: top-level pages, then a group per top-level section in weight order. `docs_nav: false` in front matter leaves a page or section out. |
| `docs-nav-groups.html` | `docs-shell.md` | `dict "page" . "prefix" "menu"`. The navigation's groups, which `docs-nav.html` and the documentation header's menu both write; `prefix` keeps each copy's ids apart. |
| `catalogue-item.html` | `catalogue-grid.md` | `dict "variant" "Primary" "name" "Button and link" "href" "/components/button-and-link/" "specimen" "<a …>"`, or `"note"` in place of `"specimen"`; optional `"wide" true`, `"live" true`. One cell; wrap the cells in `cx-catalogue` and `cx-catalogue__list`. |
| `page-actions.html` | `page-actions.md` | A page. Copy page and View as Markdown, when the page has the markdown output format; nothing otherwise. |
| `page-footer.html` | `page-footer.md` | A page. Last updated (its `Lastmod`), Generated from (its `data` param) and View source, from `params.motifspec.sourceURL` (or Edit this page, from `editURL`) and, for a site in a folder of its repository, `params.motifspec.siteDir`. A page with no file of its own sets `source` and, for one section of a file, `sourceAnchor`. |
| `pagination-docs.html` | `pagination.md`, `page-footer.md` | A page. Previous and next in the order `docs-nav.html` lists the pages. |
| `search.html` | `search.md` | A page. The search trigger and dialog; `site-header.html` calls it when `params.motifspec.search` is true. |
| `theme-toggle.html` | `site-header.md` | A page. The theme toggle; `site-header.html` writes it in the bar and, on a documentation site, in the menu. |
| `back-link.html` | `button-and-link.md` | `dict "href" "…" "label" "All work"`. |
| `alert.html` | `alert.md` | `dict "kind" "warning" "title" "…" "text" "…"`: kind `info` (the default), `success`, `warning` or `danger`; text in Markdown; optional `"dismiss" true`, or a key to keep it dismissed on later pages. |
| `breadcrumb.html` | `breadcrumb.md` | A page. The trail from the home page to its parent, in a documentation site's page head; nothing when its parent is the home page. |
| `field.html` | `field.md`, `date-picker.md` | `dict "id" "…" "label" "…"`, plus `"type"` (`text` by default, `select` with `"options"`, `textarea`, `date-picker`, or any input type), `"value"`, `"placeholder"` (an example), `"hint"`, `"error"`, `"optional"`, `"required"`, `"disabled"`, `"mono"`, `"short"`, `"inputmode"`, `"autocomplete"`, and for a date picker `"choose"`, its button's name. |
| `section-heading.html` | `heading-anchor.md` | `dict "id" "work" "title" "Selected work"`, inside a `<section id="work" aria-labelledby="work-title">`. |
| `tokens.html` | | Call with `partialCached "motifspec/tokens.html" "tokens"`. A map from token name to its entry in `dist/tokens.json`, for templates that need a token's value at build time. |
| `h2s.html` | | A page. Its h2 headings with their h3 children; used by the article and the TOC. |

## Front matter the partials read

```yaml
title: Interactive WebGL globe
accession: LM-W-001
date: 2026-03-14
summary: A React app that renders live routes on a 3D globe.
role: Sole engineer
stack: [React, WebGL, Vite]
status: live        # live | building | archived
tags: [react, webgl, a11y]
hero: { src: hero.png, alt: "…", caption: "…" }
```

<!-- caption: Front matter -->
| Field | Used by | Notes |
|---|---|---|
| `summary` | cards, rows | The lede and the card or row summary. |
| `tags` | tags, filters | At most five, lowercase kebab-case; cards show three. |
| `accession` | accession label, cards, rows | The catalogue number. The site checks its own numbering scheme. |
| `status` | accession label, cards | `live`, `building` or `archived`. |
| `role`, `stack` | accession label | `stack` is a list. |
| `hero` | cards, figures | `src`, `alt` and `caption`. With a hero, the hero is Plate 1 and figures in the content start at Plate 2. |
| `thumb` | cards | Optional SVG for the card instead of the cropped hero, for line drawings whose strokes must stay one pixel wide. |

## Render hooks

These apply to all Markdown content once the module is imported.

<!-- caption: Render hooks -->
| Hook | Markdown | Doc |
|---|---|---|
| `render-heading.html` | Headings get ids; h2s get a `#` anchor. | `heading-anchor.md` |
| `render-image.html` | A standalone image is a numbered figure: `![alt](file.png "caption")`, image in the page bundle, alt and caption required. `{width="prose"}` on the next line keeps it to the text measure. Inline images stay plain. An `.svg` on its own line becomes a diagram figure, inlined so its `cx-diagram` classes follow the theme. | `figure.md` |
| `render-table.html` | `{caption="Title \| subtitle"}` on the line after a table is required. Numeric columns align right; more than four columns break out. | `data-table.md` |
| `render-codeblock.html` | Header bar with language, optional `{file="path"}` and copy button. Breaks out when a line is longer than the prose measure. An `html` fence with `{preview=true}` also shows the example live, above its code. | `code-block.md`, `component-preview.md` |
| `render-blockquote.html` | `> [!NOTE]`, `[!TIP]`, `[!WARNING]` and `[!CAUTION]` become callouts. A quotation must end with a line `— Name \| Source title`. | `callout.md`, `prose.md` |
| `render-link.html` | Internal links are resolved, and a broken one fails the build. External links get the outward arrow. | `icon.md` |

## Checking a site

Run `scripts/check.mjs` from the pinned module, so the site is checked against the release it uses. `hugo config mounts` prints one JSON object per module; MotifSpec's is the one that mounts `assets/motifspec` (under a local `HUGO_MODULE_REPLACEMENTS` too), and its `dir` is where the module is:

```js
// scripts/audit.mjs in the site
import { execFileSync } from 'node:child_process';
import { join } from 'node:path';

const mounts = execFileSync('hugo', ['config', 'mounts'], { encoding: 'utf8' });
const motifspec = mounts.split(/\n(?=\{)/).map((m) => JSON.parse(m)).find((m) => m.mounts?.some((x) => x.target === 'assets/motifspec'));
execFileSync('node', [join(motifspec.dir, 'scripts', 'check.mjs'), '.'], { stdio: 'inherit' });
```

It checks `layouts/` and `content/` for what the README's Commands section lists, against the layout the site declares in `[params.motifspec]` (see the README's Layouts section; portfolio when it declares none). In GitHub Actions each problem is also an annotation on the pull request; `--json` prints the problems as JSON. In CI, give the step the same `HUGO_CACHEDIR` and `HUGO_MODULE_PROXY` as the build, because `hugo config mounts` downloads the module if it isn't cached.

## Overriding

A file in the site at the same path wins over the module's. Override a partial only to change content, never markup or classes. If a component needs to change, change it here and release it, so every site gets the fix.
