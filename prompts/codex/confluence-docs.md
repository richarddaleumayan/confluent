---
description: Generate bare-HTML, no-CSS documentation of a codebase that copy-pastes cleanly into a Confluence page.
argument-hint: [path or module to document — defaults to the whole repo]
---

# Confluence-ready codebase documentation

Produce clean, semantic, **bare HTML with no CSS** that the user will copy and paste
straight into a Confluence page. The final HTML must survive Confluence's paste
intact and render as a well-structured page.

Target for this run: `$ARGUMENTS` — if empty, document the entire repository in the
current working directory.

## Step 1 — Understand the codebase first
- Enumerate files (`git ls-files`, else `find`/`ls`) and read the manifest(s)
  (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, etc.) to
  learn name, purpose, language, and dependencies.
- Read the existing README and `docs/` to reuse accurate wording.
- Identify entry points, build/run/test commands, and the major modules (top-level
  source dirs/packages). For each module, skim key files for its responsibility and
  its public interface (exports, endpoints, CLI, config). Be correct, not exhaustive.
- If a specific path/module was given, scope to that subtree but still give a short
  whole-project context paragraph.

## Step 2 — Structure: Overview + per-module
1. `<h1>` Title — project name + one-sentence purpose.
2. **Overview** (`<h2>`) — what it is/does, tech stack, short architecture summary
   (a few sentences + a bullet list of major parts).
3. **Getting started** (`<h2>`) — prerequisites, install, build, run, test commands,
   only if verifiable from the repo (use a table or `<pre><code>`).
4. **Modules** (`<h2>`), then one `<h3>` per major module: one-line responsibility;
   **Key files** as a two-column `<table>` (File → What it does); **Public interface**
   (exports/endpoints/CLI/config) as a table or list; notable cross-module relations.
5. Optional when warranted: Configuration & env vars (table), Data flow (ordered
   list), Directory map (single `<pre>` tree), Glossary.

Prefer tables and short paragraphs. Do not paste large source files; describe them.

## Step 3 — Confluence-safe HTML rules
**Allowed:** `<h1>`–`<h4>`, `<p>`, `<ul>`/`<ol>`/`<li>`, `<table>`/`<thead>`/`<tbody>`/
`<tr>`/`<th>`/`<td>`, `<pre>`, `<code>`, `<strong>`, `<em>`, `<a href>`, `<br>`,
`<hr>`, `<blockquote>`.

**Never emit:**
- No `<!DOCTYPE>`, `<html>`, `<head>`, `<body>`, `<meta>`, `<script>`, `<style>` —
  body-level content only.
- No `class`, `id`, `style`, inline CSS, colors, fonts, or width attributes.
- No `colspan`/`rowspan` and no nested tables (Confluence corrupts them). Keep every
  table a simple rectangular grid with a `<thead>` header row.
- No images/data URIs (use a `<pre>` ASCII diagram if needed), no Markdown syntax
  leaking into the output.

**Specifics:** code/commands in `<pre><code>…</code></pre>` with `<`, `>`, `&`
HTML-escaped; plain-text headings (Confluence makes its own anchors/TOC); external
links via `<a href>`, avoid intra-page `#anchor` links.

## Step 4 — Deliver copy-paste ready
Output the finished documentation as **one single fenced ```html code block**
containing only body-level HTML — no commentary inside the block. After the block,
add a brief note: in Confluence, use the editor's **`+` → HTML macro** (or `/html`)
and paste there for guaranteed fidelity, and optionally add a **Table of Contents**
macro at the top for navigation.
