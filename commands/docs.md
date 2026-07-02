---
description: Generate Confluence-ready bare-HTML documentation of the codebase (short alias for the confluence-docs skill).
argument-hint: [path or module to document — defaults to the whole repo]
---

Use the **confluence-docs** skill to generate bare-HTML, no-CSS documentation that
copy-pastes cleanly into a Confluence page.

Target: $ARGUMENTS (if empty, document the entire repository).

Follow the confluence-docs skill exactly: inspect the codebase first, structure the
page as Overview + per-module, obey the Confluence-safe HTML rules (no CSS, no
`<html>`/`<head>`/`<body>`, no nested tables, semantic tags only), and deliver the
result as a single copy-paste-ready fenced ```html block.
