# confluent

**Turn any codebase into Confluence-ready documentation — one command, no cleanup.**

`confluent` gives your AI coding assistant a reusable instruction set that produces
**bare, semantic HTML with no CSS** and copy-pastes cleanly into a Confluence page.
No more re-typing *"make me plain HTML with no styling that I can paste into
Confluence"* every time.

It knows the things that make Confluence mangle a paste and avoids them: no
`<html>`/`<head>`/`<body>` wrapper, no CSS or inline styles, no nested tables, no
`colspan`/`rowspan`, no images — just clean headings, paragraphs, lists, tables, and
code blocks. Documentation is structured as **Overview + per-module**.

Ships in three formats so you can use it with your tool of choice:

| Tool | Format | Invoke |
|---|---|---|
| **Claude Code** | Plugin (Skill + `/docs` command) | `/confluent:confluence-docs` (or just ask) |
| **OpenAI Codex CLI** | Custom prompt | `/prompts:confluence-docs` |
| **GitHub Copilot** (VS Code / Visual Studio / JetBrains) | Prompt file | `/confluence-docs` |

---

## Claude Code

**Install from the marketplace (recommended):**

```
/plugin marketplace add richarddaleumayan/confluent
/plugin install confluent@confluent
```

Then generate docs by either just asking (the skill auto-triggers) or invoking it
explicitly:

```
/confluent:confluence-docs                 # document the whole repo
/confluent:confluence-docs src/payments    # scope to a module
/confluent:docs                            # short alias
```

**Manual install (no marketplace):** copy the skill into your Claude config —

```bash
# macOS / Linux / WSL
git clone https://github.com/richarddaleumayan/confluent.git
mkdir -p ~/.claude/skills
cp -r confluent/skills/confluence-docs ~/.claude/skills/
```

```powershell
# Windows (PowerShell)
git clone https://github.com/richarddaleumayan/confluent.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse confluent\skills\confluence-docs "$HOME\.claude\skills\"
```

Works in Claude Code on the CLI, desktop app, and IDE extensions.

---

## OpenAI Codex CLI

Copy the prompt into your Codex prompts folder:

```bash
# macOS / Linux / WSL
mkdir -p ~/.codex/prompts
curl -fsSL https://raw.githubusercontent.com/richarddaleumayan/confluent/main/prompts/codex/confluence-docs.md \
  -o ~/.codex/prompts/confluence-docs.md
```

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$HOME\.codex\prompts" | Out-Null
Invoke-WebRequest `
  https://raw.githubusercontent.com/richarddaleumayan/confluent/main/prompts/codex/confluence-docs.md `
  -OutFile "$HOME\.codex\prompts\confluence-docs.md"
```

Restart your Codex session, then run:

```
/prompts:confluence-docs                 # whole repo
/prompts:confluence-docs src/payments    # scope to a module
```

> **Note:** Codex custom prompts are being superseded by Codex **Skills**. This file
> still works today; if you prefer the newer path, drop the same content into a Codex
> skill. The `~/.codex` location can be relocated with the `CODEX_HOME` env var
> (prompts then live under `$CODEX_HOME/prompts/`).

---

## GitHub Copilot (VS Code / Visual Studio / JetBrains)

Copilot **prompt files** live in your workspace. Add ours and enable them:

```bash
# from your project root — macOS / Linux / WSL
mkdir -p .github/prompts
curl -fsSL https://raw.githubusercontent.com/richarddaleumayan/confluent/main/prompts/copilot/confluence-docs.prompt.md \
  -o .github/prompts/confluence-docs.prompt.md
```

```powershell
# from your project root — Windows (PowerShell)
New-Item -ItemType Directory -Force ".github\prompts" | Out-Null
Invoke-WebRequest `
  https://raw.githubusercontent.com/richarddaleumayan/confluent/main/prompts/copilot/confluence-docs.prompt.md `
  -OutFile ".github\prompts\confluence-docs.prompt.md"
```

Enable prompt files in your VS Code `settings.json` (workspace or user):

```json
{
  "chat.promptFiles": true
}
```

Then in Copilot Chat:

```
/confluence-docs
```

Prefer a per-user prompt available in every workspace? Run the **“Chat: New Prompt
File”** command in VS Code, choose the user-profile location, and paste in the
contents of `prompts/copilot/confluence-docs.prompt.md`.

> **Copilot CLI is different:** the `copilot` CLI does **not** read `.prompt.md`
> files. For the CLI, save the same instructions as always-on custom instructions in
> `AGENTS.md` or `.github/copilot-instructions.md` at your repo root, or as a custom
> agent at `.github/agents/confluence-docs.agent.md` (invoked with `/agent`).

---

## Home-directory paths at a glance

| Platform | Claude skills | Codex prompts |
|---|---|---|
| macOS | `~/.claude/skills/` | `~/.codex/prompts/` |
| Linux / WSL | `~/.claude/skills/` | `~/.codex/prompts/` |
| Windows (PowerShell) | `%USERPROFILE%\.claude\skills\` | `%USERPROFILE%\.codex\prompts\` |

> On WSL, `~/.codex` inside your Linux distro is **separate** from the Windows
> `%USERPROFILE%\.codex` — a WSL-run and a Windows-run CLI read different folders.
> Install into whichever one you actually run the tool from.

---

## Versioned docs history

Every run writes a new, comparable version into a **`confluent-docs/`** folder at your
project root — so you can document today, change code, run it again, and get a fresh
version with a summary of *what changed*, instead of overwriting the last one.

```
confluent-docs/
├── README.md         what this folder is + how to regenerate
├── manifest.json     ledger: latest version + the git ref each was built from
├── history.md        human changelog, newest first
├── latest.html       convenience copy of the newest version
└── versions/
    ├── v1-2026-07-03-f0e1d2c.html      # version · date · git short-sha
    └── v2-2026-07-05-a1b2c3d.html
```

On each run the skill reads `manifest.json`, finds the git commit the previous version
was generated from, runs `git diff` from that commit to now, and records a bullet
summary of the changes in `history.md` (e.g. *"Added billing module, new /reports
endpoint"*). Each HTML version ends with a footer like
*"confluent-docs v2 — generated 2026-07-05 · commit a1b2c3d"*.

Commit `confluent-docs/` alongside your code and the documentation history travels
with the repo. In a non-git project it still versions by date, just without the
change summaries.

## Pasting into Confluence

1. Run the command; the assistant returns a single ` ```html ` block — copy it.
2. In the Confluence page editor, type `/html` (or **`+` → Other macros → HTML**) and
   paste into the **HTML macro** for guaranteed fidelity. Pasting well-formed
   semantic HTML directly into the editor body also works in most cases.
3. Optional: add a **Table of Contents** macro at the top of the page — Confluence
   builds it automatically from the headings.

---

## What's in this repo

```
confluent/
├── .claude-plugin/
│   ├── plugin.json          Claude Code plugin manifest
│   └── marketplace.json     makes this repo an installable marketplace
├── skills/
│   └── confluence-docs/
│       └── SKILL.md         the skill (Claude Code)
├── commands/
│   └── docs.md              /docs short-alias command (Claude Code)
└── prompts/
    ├── codex/confluence-docs.md            Codex CLI custom prompt
    └── copilot/confluence-docs.prompt.md   Copilot prompt file
```

All four entry points share the same instructions — inspect the codebase, structure
as Overview + per-module, and emit Confluence-safe HTML.

## License

MIT — see [LICENSE](LICENSE).
