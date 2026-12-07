---
name: table-of-contents
status: stable
layouts: [portfolio, documentation]
group: navigation
tokens:
  - border.focus.offset
  - border.focus.width
  - border.width.emphasis
  - border.width.hairline
  - color.accent.border
  - color.border.default
  - color.border.strong
  - color.focus.ring
  - color.text.muted
  - color.text.primary
  - color.text.secondary
  - font.family.mono
  - font.line-height.ui
  - font.size.label
  - font.size.small
  - font.tracking.label
  - font.weight.ui
  - motion.duration.base
  - motion.easing.standard
  - size.column.sidebar
  - size.target.min
  - size.target.touch
  - space.inline.sm
  - space.inset.md
  - space.inset.xs
  - space.section.md
  - space.section.sm
  - space.stack.xl
---

# Table of contents

A numbered list of an article's sections, beside the text on wide screens and above it on narrow ones.

## When to use

- On posts with three or more `<h2>` sections, and on every case study.
- Inside the `cx-article` layout, before `cx-article__main` in the DOM.

## When not to use

- On short posts (fewer than three sections).
- For site navigation; use `site-header`.

## Markup

```html {preview=true}
<div class="cx-article">
  <nav class="cx-toc" aria-labelledby="toc-title">
    <details open>
      <summary id="toc-title">On this page<svg class="cx-icon cx-icon--sm cx-toc__chevron" aria-hidden="true" focusable="false"><use href="#cx-icon-expand"></use></svg></summary>
      <ol>
        <li><a href="#why"><span class="cx-toc__no">01</span>Why tokens need rules</a></li>
        <li><a href="#pairs"><span class="cx-toc__no">02</span>The pairs contract</a>
          <ol><li><a href="#fail"><span class="cx-toc__no">2.1</span>Failure modes</a></li></ol>
        </li>
      </ol>
    </details>
  </nav>
  <div class="cx-article__main cx-prose"><!-- content with matching ids --></div>
</div>
```

## Do

- Number sections because the order is real; nest `<h3>` entries one level only.
- Ship `<details open>` so it works without script. Readers can collapse it on phones; the chevron rotates with `motion.duration.base`. On a documentation site it is hidden below `size.breakpoint.lg`, where the header has "On this page" (`site-header.md`).
- Let the script add `is-docked` (sticky) only when the TOC sits beside the text, and set `aria-current="true"` on the visible section.

## Don't

- Don't make the TOC sticky in CSS alone; when wrapped above the text it would cover content.
- Don't list more than about eight entries.

## Accessibility

- `<nav aria-labelledby>` points at the summary text.
- The active entry is announced through `aria-current`, not colour alone (it also gets the accent rule).
- Entries are at least 24px tall.
- Pairs: `color.text.secondary` on `color.surface.base` (7:1); active rule `color.accent.border` (3:1).

## Behaviour

`dist/codex.js` adds this; an app that renders the table of contents itself does the same.

- **Docking:** when the article is wide enough for the table of contents to sit beside the text, it gets `is-docked` and sticks below the header (`--_header-height`). It's checked again on resize.
- **Current section:** as the reader scrolls, the link to the section that enters the top 30% of the view gets `aria-current="true"` and the others `"false"` (an IntersectionObserver with a bottom margin of -70%).
- Without script, the table of contents is a plain open list, and its `<details>` opens and closes natively.

## Specimens

For the Components page: each variant at a glance. Ids start "sp-"; `wide=true` takes a whole row, `live=true` keeps it interactive.

```html {specimen="On this page"}
<nav class="cx-toc" aria-labelledby="sp-toc-title">
  <details open>
    <summary id="sp-toc-title">On this page<svg class="cx-icon cx-icon--sm cx-toc__chevron" aria-hidden="true" focusable="false"><use href="#cx-icon-expand"></use></svg></summary>
    <ol>
      <li><a href="/foundations/colour/"><span class="cx-toc__no">01</span>Colour</a></li>
      <li><a href="/foundations/type/"><span class="cx-toc__no">02</span>Type</a>
        <ol><li><a href="/foundations/space-and-size/"><span class="cx-toc__no">2.1</span>Space and size</a></li></ol>
      </li>
    </ol>
  </details>
</nav>
```
