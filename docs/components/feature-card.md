---
name: feature-card
status: stable
layouts: [shared]
group: collections
tokens:
  - border.focus.offset
  - border.focus.width
  - border.width.hairline
  - color.border.default
  - color.border.strong
  - color.focus.ring
  - color.surface.raised
  - color.surface.selected
  - color.text.accent
  - color.text.muted
  - color.text.primary
  - color.text.secondary
  - font.family.mono
  - font.line-height.heading
  - font.size.heading-4
  - font.size.label
  - font.size.small
  - font.tracking.heading
  - font.tracking.label
  - font.weight.heading
  - font.weight.strong
  - motion.duration.fast
  - motion.easing.standard
  - size.column.sidebar
  - size.icon.lg
  - size.measure.caption
  - size.target.control
  - space.gutter.grid
  - space.inline.lg
  - space.inline.md
  - space.inline.xs
  - space.inset.lg
  - space.stack.sm
  - space.stack.xs
---

# Feature card

A short block for one idea or one destination: an optional mark, a title, a sentence or two, and a link or the card's own actions, in a set of cards side by side.

## When to use

- To set out a few ideas side by side, such as what a product does, each with a link to the page that says more.
- For steps in order, numbered, each linking to its guide.
- For the ways into a site's sections, or a few choices that each have their own call to action.

## When not to use

- For a project or a post; that's a project card (`project-card.md`) or a post list item (`post-list-item.md`), which carry an image, a catalogue number and a date.
- For one idea on its own, or a long list. A set reads best with two to six cards; a longer list is a list.
- For anything the reader has to act on now; that's a callout (`callout.md`) or an alert (`alert.md`).

## Markup

A set is a list of cards. A linked card has one link, which covers the whole card, its border included: a line at its foot that names where it goes, or its title.

```html {preview=true}
<ul class="cx-features" role="list">
  <li class="cx-feature">
    <div class="cx-feature__head">
      <span class="cx-feature__mark"><svg class="cx-icon" aria-hidden="true" focusable="false"><use href="#cx-icon-palette"></use></svg></span>
    </div>
    <h3 class="cx-feature__title">A complete design language</h3>
    <p class="cx-feature__text">Colour, type, space and motion as tokens, each with a stated use, and every component built from them.</p>
    <a class="cx-feature__link cx-feature__more" href="/foundations/">Foundations<svg class="cx-icon cx-icon--sm" aria-hidden="true" focusable="false"><use href="#cx-icon-arrow-forward"></use></svg></a>
  </li>
  <li class="cx-feature">
    <div class="cx-feature__head">
      <span class="cx-feature__mark"><svg class="cx-icon" aria-hidden="true" focusable="false"><use href="#cx-icon-verified"></use></svg></span>
    </div>
    <h3 class="cx-feature__title">Checked before it ships</h3>
    <p class="cx-feature__text">The checker catches raw colours and invented classes, against the release a project pins.</p>
    <a class="cx-feature__link cx-feature__more" href="/guide/checking/">Checking a project<svg class="cx-icon cx-icon--sm" aria-hidden="true" focusable="false"><use href="#cx-icon-arrow-forward"></use></svg></a>
  </li>
</ul>
```

Steps in order are an `ol`, each numbered, with the title as the link. A label beside the mark says what the step involves:

```html {preview=true}
<ol class="cx-features" role="list">
  <li class="cx-feature">
    <div class="cx-feature__head"><span class="cx-feature__mark" aria-hidden="true">01</span><span class="cx-feature__label">Hugo, npm or MCP</span></div>
    <h3 class="cx-feature__title"><a class="cx-feature__link" href="/guide/getting-started/">Install it</a></h3>
    <p class="cx-feature__text">As a Hugo module or an npm package, or connect an assistant to the MCP server.</p>
  </li>
  <li class="cx-feature">
    <div class="cx-feature__head"><span class="cx-feature__mark" aria-hidden="true">02</span><span class="cx-feature__label">Four layouts</span></div>
    <h3 class="cx-feature__title"><a class="cx-feature__link" href="/guide/choosing-a-layout/">Choose a layout</a></h3>
    <p class="cx-feature__text">The kind of site you're building decides its shell, templates and components.</p>
  </li>
</ol>
```

A card with its own call to action has actions at its foot, and no link that covers it:

```html {preview=true}
<ul class="cx-features" role="list">
  <li class="cx-feature">
    <h3 class="cx-feature__title">An npm package</h3>
    <p class="cx-feature__text">The CSS, scripts, fonts and icons, for a site that isn't built with Hugo.</p>
    <div class="cx-feature__actions">
      <a class="cx-button cx-button--primary" href="/guide/getting-started/">Install from npm <svg class="cx-icon cx-button__arrow" aria-hidden="true" focusable="false"><use href="#cx-icon-arrow-forward"></use></svg></a>
      <a class="cx-link" href="https://www.npmjs.com/package/@aitrien/motifspec">The package on npm<svg class="cx-icon cx-icon--sm" aria-hidden="true" focusable="false"><use href="#cx-icon-arrow-outward"></use></svg></a>
    </div>
  </li>
</ul>
```

<!-- caption: Feature card parts -->
| Class | What it is |
|---|---|
| `cx-features` | The set: a `ul`, or an `ol` for steps in order, with `role="list"`. Cards are at least `size.column.sidebar` wide and fill the row. |
| `cx-feature` | One card |
| `cx-feature__head` | The mark and the label, on one line; left out when the card has neither |
| `cx-feature__mark` | An icon that names the card's subject, or the card's number in a sequence, on `color.surface.selected` |
| `cx-feature__label` | A word or two beside the mark: the kind of thing the card is about |
| `cx-feature__title` | The title, an `h3` under the section's `h2`; it holds the link when there's no line at the foot |
| `cx-feature__text` | A sentence or two |
| `cx-feature__link` | The card's one link, which covers the card; with `cx-feature__more`, the line at its foot that names where it goes |
| `cx-feature__actions` | Instead of a covering link: a primary button and at most one other link |

In Hugo, `motifspec/feature-card.html` writes one (`docs/hugo.md`).

## Do

- Give every card in a set the same parts: all icons, all numbers or no mark; a label on all or none; a link on all or actions on all.
- Use an icon only when it names the card's subject, from the icons listed for feature cards in `icons/manifest.json`. If there isn't a fitting one for every card, leave the marks out.
- Number cards only when they're steps the reader takes in order.
- Write the label as what the title can't say: the part of the product, or what a step involves. Leave it out rather than repeat the title.
- Keep the text to a sentence or two. The card says enough to choose it; the page it links to says the rest.

## Don't

- Don't give a card both a covering link and actions; the covering link would take every click meant for the buttons.
- Don't put more than one primary button in a card, or more than one other link.
- Don't use a number to order ideas that have no order, or an icon as decoration.
- Don't mix cards with and without marks in one set.

## Accessibility

- The covering link is the card's only link, so the card is one tab stop and its name is the link's text: the line at the foot ("Foundations") or the title. The focus ring goes around the whole card.
- The covering link reaches over the card's border, so the border is part of what can be hovered and clicked.
- A card with actions has no covering link; its button and link each take focus and clicks of their own.
- The mark's icon is `aria-hidden="true"`, and a number is too: an `ol` already gives each card its place.
- Each card's title is an `h3`, under the `h2` of the section that holds the set.
- Pairs: `color.text.accent` on `color.surface.selected` for the mark (4.5:1, so a number reads as text); `color.text.primary`, `color.text.secondary` and `color.text.muted` on `color.surface.raised`; `color.border.default`, and `color.border.strong` on hover.

## Specimens

```html {specimen="Icon"}
<ul class="cx-features" role="list">
  <li class="cx-feature">
    <div class="cx-feature__head"><span class="cx-feature__mark"><svg class="cx-icon" aria-hidden="true" focusable="false"><use href="#cx-icon-stacks"></use></svg></span></div>
    <h3 class="cx-feature__title">Rules in layers</h3>
    <p class="cx-feature__text">An assistant asks for only the layout, components and tokens its task needs.</p>
    <a class="cx-feature__link cx-feature__more" href="/guide/rules/">Rules for AI assistants<svg class="cx-icon cx-icon--sm" aria-hidden="true" focusable="false"><use href="#cx-icon-arrow-forward"></use></svg></a>
  </li>
</ul>
```

```html {specimen="Number and label"}
<ol class="cx-features" role="list">
  <li class="cx-feature">
    <div class="cx-feature__head"><span class="cx-feature__mark" aria-hidden="true">03</span><span class="cx-feature__label">CLI or MCP</span></div>
    <h3 class="cx-feature__title"><a class="cx-feature__link" href="/guide/checking/">Check what you build</a></h3>
    <p class="cx-feature__text">Run the checker on your templates, or ask your assistant to.</p>
  </li>
</ol>
```

```html {specimen="Actions"}
<ul class="cx-features" role="list">
  <li class="cx-feature">
    <h3 class="cx-feature__title">The MCP server</h3>
    <p class="cx-feature__text">Connect an assistant, and it reads the rules it needs as it works.</p>
    <div class="cx-feature__actions">
      <a class="cx-button cx-button--primary" href="/guide/getting-started/">Connect an assistant <svg class="cx-icon cx-button__arrow" aria-hidden="true" focusable="false"><use href="#cx-icon-arrow-forward"></use></svg></a>
      <a class="cx-link" href="/reference/mcp-server/">MCP tools</a>
    </div>
  </li>
</ul>
```

```html {specimen="No mark"}
<ul class="cx-features" role="list">
  <li class="cx-feature">
    <h3 class="cx-feature__title"><a class="cx-feature__link" href="/reference/">Reference</a></h3>
    <p class="cx-feature__text">Tokens, checker rules, the MCP server and every release.</p>
  </li>
</ul>
```
