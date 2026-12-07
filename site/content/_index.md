---
title: MotifSpec
statement: A design language AI assistants build to.
description: "An example of how a design language can be structured to give AI assistants reliable specifications and clear design constraints: tokens, components and layered rules, served through an MCP server and checked on every change."
status:
  label: In development
  text: MotifSpec ships with its own design language today, ready to use as it is. Bringing your own is the work in progress.
why:
  - icon: palette
    title: A complete design language
    text: Colour, type, space and motion as tokens, each with a stated use, and every component built from them.
    page: /foundations
  - icon: stacks
    title: Rules in layers
    text: An assistant asks for only the layout, components and tokens its task needs, not one long rules file.
    page: /guide/rules
  - icon: verified
    title: Checked before it ships
    text: The checker catches raw colours and invented classes, against the release a project pins.
    page: /guide/checking
  - icon: document
    title: Written once
    text: Each decision lives in one file. Every release builds the CSS, the docs, the package and the MCP server from it.
    page: /guide/releasing
steps:
  - title: Install it
    text: As a Hugo module or an npm package, or connect an assistant to the MCP server.
    page: /guide/getting-started
  - title: Choose a layout
    text: The kind of site you're building decides its shell, templates and components.
    page: /guide/choosing-a-layout
  - title: Check what you build
    text: Run the checker on your templates, or ask your assistant to.
    page: /guide/checking
---

Left to their defaults, AI assistants reach for the same few kits, so the products they build start to look alike. MotifSpec gives them a design language as specifications and constraints, so what they build looks like the brand it's for.
