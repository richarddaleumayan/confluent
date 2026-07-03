---
name: confluence-docs
description: Generate bare-HTML, no-CSS documentation of a codebase (or a part of it) that copy-pastes cleanly into a Confluence page, and keep a committed version history in a confluent-docs/ folder. Use whenever the user wants to "document this codebase for Confluence", produce Confluence-ready HTML, refresh/re-version the docs after code changes, or create paste-able wiki/HTML documentation of a project, module, or directory.
argument-hint: [path or module to document — defaults to the whole repo]
allowed-tools: Read, Write, Glob, Grep, Bash(git *), Bash(ls:*), Bash(find:*), Bash(cat:*), Bash(date:*), Bash(mkdir:*)
---

# Confluence-ready codebase documentation

Produce clean, semantic, **bare HTML with no CSS** that a user will copy and paste
straight into a Confluence page. The single most important outcome: the final HTML
must survive Confluence's paste/import intact and render as a well-structured page.

Target for this run: `$ARGUMENTS` — if empty, document the entire repository in the
current working directory.

## Step 1 — Understand the codebase before writing a word

Do not invent structure. Inspect the actual project first:

- Identify the repo root and list top-level directories. Prefer `git ls-files` to
  enumerate tracked files (falls back to `find` / `ls` if not a git repo).
- Read the manifest(s) to learn name, purpose, language, and dependencies:
  `package.json`, `pyproject.toml`/`setup.cfg`, `go.mod`, `Cargo.toml`, `pom.xml`,
  `build.gradle`, `composer.json`, `Gemfile`, `*.csproj`, etc.
- Read the existing `README`, and any `docs/`, to reuse accurate wording.
- Identify entry points (main/index/app/cmd), the build/run/test commands, and the
  major modules (usually top-level source directories or packages).
- For each major module, skim its key files to learn its responsibility and its
  **public interface** (exported functions/classes, routes/endpoints, CLI commands,
  config it owns). Read enough to be correct; you do not need every file.

If the user pointed at a specific `path or module`, scope everything to that subtree
but still give a short whole-project context paragraph so the page stands alone.

## Step 2 — Structure: Overview + per-module

Generate the document in this order:

1. **`<h1>` Title** — project name + one-sentence purpose.
2. **Overview** (`<h2>`) — what it is and does, the tech stack, and a short
   high-level architecture description (a few sentences + a bullet list of the
   major moving parts). Keep it skimmable.
3. **Getting started** (`<h2>`) — prerequisites, install, build, run, and test
   commands, only if you can determine them from the repo. Use a `<table>` or a
   `<pre><code>` block for commands. Omit anything you cannot verify.
4. **Modules** (`<h2>`) — then one `<h3>` per major module/directory. For each:
   - One-line responsibility.
   - **Key files** as a two-column `<table>` (File → What it does).
   - **Public interface** — exported functions/classes/endpoints/CLI/config, as a
     table or list. Include signatures where cheap and useful.
   - Notable dependencies or cross-module relationships, if relevant.
5. **Optional sections** when the codebase warrants them: Configuration &
   environment variables (table), Data flow / request lifecycle (ordered list),
   Directory map (a single `<pre>` tree), Glossary.

Be accurate over exhaustive. Prefer tables and short paragraphs over walls of prose.
Do not paste large source files; describe and reference them.

## Step 3 — HTML rules that make Confluence paste cleanly

Confluence strips styling and mangles anything clever. Follow these rules exactly:

**Allowed / preferred tags:** `<h1>`–`<h4>`, `<p>`, `<ul>`/`<ol>`/`<li>`,
`<table>`/`<thead>`/`<tbody>`/`<tr>`/`<th>`/`<td>`, `<pre>`, `<code>`,
`<strong>`, `<em>`, `<a href="…">`, `<br>`, `<hr>`, `<blockquote>`.

**Never emit:**
- No `<!DOCTYPE>`, `<html>`, `<head>`, `<body>`, `<meta>`, `<script>`, or `<style>`.
  Output **body-level content only**.
- No `class`, `id`, `style`, or any inline CSS — Confluence discards them, and they
  add noise. No CSS anywhere. No web fonts, colors, or width attributes.
- No `colspan` / `rowspan` and **no nested tables** — Confluence corrupts them.
  Keep every table a simple rectangular grid with a `<thead>` header row.
- No embedded images or data URIs. If a diagram matters, describe it or use a
  `<pre>` ASCII tree/box diagram instead.
- No emoji-as-structure and no Markdown syntax leaking into the HTML (no `**`, `#`,
  or triple backticks in the output — use real tags).

**Formatting specifics:**
- Code and commands go in `<pre><code>…</code></pre>`. HTML-escape `<`, `>`, and `&`
  inside code so they render literally.
- Every heading is plain text (no anchors needed) — Confluence generates its own
  heading anchors and can auto-build a Table of Contents from them.
- Links to external URLs use `<a href>`. Avoid intra-page `#anchor` links; instead
  tell the user (once, outside the HTML) they can drop a Confluence "Table of
  Contents" macro at the top if they want navigation.
- Keep the HTML tidy and indented so it is human-readable if pasted into source view.

## Step 4 — Save a versioned copy to `confluent-docs/`

Keep a running history at the repo root in `confluent-docs/` so each run produces a
new, comparable version instead of overwriting the last. Do this before printing the
result.

1. **Read state.** If `confluent-docs/manifest.json` exists, read it for the latest
   version number `N` and the `gitRef` recorded for that version. If it is missing,
   this is version 1 — create `confluent-docs/` and `confluent-docs/versions/`.
2. **Stamp this run.** Get the date with `date +%Y-%m-%d`. If this is a git repo, get
   the current short commit with `git rev-parse --short HEAD` and check for uncommitted
   changes with `git status --porcelain` (append `-dirty` to the ref if the tree is
   dirty). If it is not a git repo, use `nogit` as the ref.
3. **Summarize what changed** (this is the point of versioning):
   - Version 1 → summary is "Initial documentation."
   - Version > 1 in a git repo → diff the previous recorded `gitRef` against now:
     `git log --oneline <prevRef>..HEAD` and `git diff --stat <prevRef>..HEAD`. Turn
     that into a short human bullet list ("Added billing module", "Reworked auth
     flow", "New /reports endpoint"). If nothing changed since `<prevRef>`, say
     "No code changes since v<N>."
   - Not a git repo → "Changes not tracked (no git repository)."
4. **Write the artifact.** Save the full generated HTML to
   `confluent-docs/versions/v<N+1>-<date>-<ref>.html`, and copy the same content to
   `confluent-docs/latest.html`. End the HTML body with a plain version footer:
   `<hr><p><em>confluent-docs v<N+1> — generated <date> · commit <ref></em></p>`.
5. **Update the ledger.**
   - Prepend a new entry to `confluent-docs/history.md` (newest first):

     ```
     ## v<N+1> — <date> · commit <ref>
     Changes since v<N> (<prevRef> → <ref>):
     - <bullet summary from step 3>

     File: versions/v<N+1>-<date>-<ref>.html
     ```
   - Update `confluent-docs/manifest.json` to the shape:

     ```json
     {
       "tool": "confluent",
       "latest": <N+1>,
       "versions": [
         { "version": <N+1>, "date": "<date>", "gitRef": "<ref>",
           "file": "versions/v<N+1>-<date>-<ref>.html" }
       ]
     }
     ```
     (append the new record to the existing `versions` array; do not drop old ones).
   - On first run only, also write `confluent-docs/README.md` explaining that this
     folder is generated by the `confluent` skill, that `latest.html` is the newest
     doc, and that re-running `/confluent:confluence-docs` adds a new version.

Leave committing the `confluent-docs/` folder to the user (mention it), unless they
ask you to commit — keeping it in git is what makes the history durable.

## Step 5 — Deliver it copy-paste ready

Output the finished documentation as **one single fenced ```html code block** and
put **nothing** inside that block except the body-level HTML (including the version
footer) — no commentary, no leading/trailing prose. A one-click copy of that block
must be paste-ready.

Outside and after the code block, tell the user (a) the path of the version file you
wrote (`confluent-docs/versions/v<N+1>-…html`) and the one-line change summary, and
(b) how to paste: in Confluence, use the page editor's **`+` → Other macros → HTML**
macro (or **`/html`**) and paste there for guaranteed fidelity; alternatively paste
directly into the editor body, which handles well-formed semantic HTML like the
above. Mention they can add a **Table of Contents** macro at the top for navigation.
