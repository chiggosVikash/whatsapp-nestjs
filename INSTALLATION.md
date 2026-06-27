# Installation Guide

How to install the `whatsapp-nestjs` skill across different AI coding editors and Claude environments.

---

## Quick Install (All Editors)

```bash
git clone https://github.com/chiggosVikash/whatsapp-nestjs.git
```

Then follow the editor-specific steps below.

---

## Google Antigravity

Antigravity is Google's agent-first IDE. It natively supports the `SKILL.md` format — no conversion needed. Skills can be installed at two scopes:

### Option A — Project scope (this project only)

```bash
mkdir -p <your-project-root>/.agent/skills
cp -r whatsapp-nestjs <your-project-root>/.agent/skills/
```

### Option B — Global scope (all projects)

```bash
mkdir -p ~/.gemini/antigravity-cli/skills
cp -r whatsapp-nestjs ~/.gemini/antigravity-cli/skills/
```

### Option C — Via `npx skills` (Vercel Labs CLI)

`npx skills` is a package manager for agent skills that works with Antigravity, Claude Code, Cursor, and others.

```bash
# Install the npx skills CLI globally
npm install -g skills-cli

# Install directly from the GitHub repo
npx skills install https://github.com/chiggosVikash/whatsapp-nestjs
```

> **Note:** `npx skills` installs into `~/.agents/skills/`. The **Antigravity GUI** picks this up automatically, but the **Antigravity CLI** (`agy`) does not. For the CLI, copy manually to `~/.gemini/antigravity-cli/skills/` after running `npx skills install`.

### Verify installation

Open a conversation in Antigravity and ask:

```
What skills do you have available?
```

It should list `whatsapp-nestjs`. Then trigger it naturally:

```
Add WhatsApp OTP messaging to my NestJS backend
```

Antigravity will load `SKILL.md` and begin implementing the `WhatsappModule`.

### AGENTS.md integration (optional)

If your project has an `AGENTS.md` file (Antigravity's equivalent of `CLAUDE.md`), add a pointer to the skill:

```markdown
## Available Skills

- **whatsapp-nestjs** — Use when integrating WhatsApp via ParivartanX. Skill located at `.agent/skills/whatsapp-nestjs/`.
```

---

## Claude Code (Anthropic CLI)

Claude Code reads skills from a `.claude/skills/` directory in your project root or home directory.

```bash
# Option A — Project-level (only available in this project)
mkdir -p /your-project/.claude/skills
cp -r whatsapp-nestjs /your-project/.claude/skills/

# Option B — Global (available in all projects)
mkdir -p ~/.claude/skills
cp -r whatsapp-nestjs ~/.claude/skills/
```

Claude Code will automatically detect and load SKILL.md files on the next session start.

**Verify installation:**
```bash
claude skills list
# Should show: whatsapp-nestjs
```

---

## Cursor

Cursor uses `.cursor/rules/` for persistent AI instructions. Since Cursor doesn't natively load multi-file skills, we embed the skill as a Cursor Rule.

```bash
mkdir -p /your-project/.cursor/rules
```

Create `.cursor/rules/whatsapp-nestjs.mdc`:

```markdown
---
description: WhatsApp NestJS integration via ParivartanX. Apply when user mentions WhatsApp, send template, OTP via WhatsApp, webhook, or BullMQ queue for messaging.
globs: ["src/**/*.ts", "modules/whatsapp/**"]
alwaysApply: false
---

[Paste the full contents of SKILL.md here]
```

**Or use the automated copy:**
```bash
cat whatsapp-nestjs/SKILL.md > /your-project/.cursor/rules/whatsapp-nestjs.mdc
```

Then prepend the frontmatter manually in Cursor's Rules editor (`Cmd+Shift+P` → "Open Cursor Rules").

---

## Windsurf (Codeium)

Windsurf uses `.windsurf/rules/` or the global `~/.codeium/windsurf/memories/` directory.

```bash
# Project-level
mkdir -p /your-project/.windsurf/rules
cp whatsapp-nestjs/SKILL.md /your-project/.windsurf/rules/whatsapp-nestjs.md

# Also copy reference files so Windsurf's context window can access them
cp -r whatsapp-nestjs/references /your-project/.windsurf/rules/whatsapp-nestjs-references
```

In Windsurf, open **Memories & Rules** panel → **Add Rule** → point to `whatsapp-nestjs.md`.

---

## GitHub Copilot (VS Code)

Copilot uses `.github/copilot-instructions.md` for custom instructions.

```bash
mkdir -p /your-project/.github
cat whatsapp-nestjs/SKILL.md >> /your-project/.github/copilot-instructions.md
```

Or create a dedicated file and reference it:

```bash
cp whatsapp-nestjs/SKILL.md /your-project/.github/whatsapp-nestjs-instructions.md
```

Then in VS Code settings (`settings.json`):
```json
{
  "github.copilot.chat.codeGeneration.instructions": [
    { "file": ".github/whatsapp-nestjs-instructions.md" }
  ]
}
```

---

## Zed Editor

Zed uses `.zed/settings.json` for AI context rules.

```bash
mkdir -p /your-project/.zed
cp whatsapp-nestjs/SKILL.md /your-project/.zed/whatsapp-nestjs.md
```

In `.zed/settings.json`:
```json
{
  "assistant": {
    "default_model": { "provider": "anthropic", "model": "claude-sonnet-4-5" },
    "context_files": [".zed/whatsapp-nestjs.md"]
  }
}
```

---

## Aider

Aider reads from a `.aider.conf.yml` or can be passed files directly via `--read`.

```bash
# Pass skill as read-only context on startup
aider --read whatsapp-nestjs/SKILL.md --read whatsapp-nestjs/references/parivartanx-payload.md

# Or add to your .aider.conf.yml for persistent use
echo "read: [whatsapp-nestjs/SKILL.md]" >> .aider.conf.yml
```

---

## Continue.dev (VS Code / JetBrains)

Continue uses `.continue/config.json` for custom docs and context.

```bash
mkdir -p /your-project/.continue
```

In `.continue/config.json`:
```json
{
  "docs": [
    {
      "title": "WhatsApp NestJS Skill",
      "startUrl": "https://github.com/chiggosVikash/whatsapp-nestjs/blob/main/SKILL.md",
      "rootUrl": "https://github.com/chiggosVikash/whatsapp-nestjs"
    }
  ],
  "contextProviders": [
    {
      "name": "file",
      "params": {
        "patterns": ["whatsapp-nestjs/**/*.md"]
      }
    }
  ]
}
```

---

## JetBrains AI Assistant (IntelliJ, WebStorm, etc.)

JetBrains AI Assistant supports custom prompt files via `.idea/ai-prompts/`.

```bash
mkdir -p /your-project/.idea/ai-prompts
cp whatsapp-nestjs/SKILL.md /your-project/.idea/ai-prompts/whatsapp-nestjs.md
```

In JetBrains: **Settings** → **Tools** → **AI Assistant** → **Prompt Library** → **Add** → select the file.

---

## Claude.ai (Web / Desktop)

For use directly in Claude.ai Projects:

1. Create a **Project** in Claude.ai
2. Go to **Project Instructions**
3. Paste the contents of `SKILL.md` into the instructions field
4. Upload `references/parivartanx-payload.md`, `references/env-template.md`, and `references/testing-examples.md` as **Project Knowledge** files

The skill will be active for all conversations in that project.

---

## Universal Fallback (Any Editor)

For editors not listed above, create a single merged file and add it as context:

```bash
# Merge all skill files into one context file
cat whatsapp-nestjs/SKILL.md > whatsapp-nestjs-full.md
echo "\n\n---\n" >> whatsapp-nestjs-full.md
cat whatsapp-nestjs/references/parivartanx-payload.md >> whatsapp-nestjs-full.md
echo "\n\n---\n" >> whatsapp-nestjs-full.md
cat whatsapp-nestjs/references/env-template.md >> whatsapp-nestjs-full.md
echo "\n\n---\n" >> whatsapp-nestjs-full.md
cat whatsapp-nestjs/references/testing-examples.md >> whatsapp-nestjs-full.md
```

Then drag `whatsapp-nestjs-full.md` into your editor's chat / context window.

---

## File Reference

| File | Purpose |
|------|---------|
| `SKILL.md` | Core skill — architecture, 10 implementation steps, pitfalls |
| `references/parivartanx-payload.md` | Inbound/outbound payload shapes + signature headers |
| `references/env-template.md` | `.env` template + validation checklist |
| `references/testing-examples.md` | Jest unit tests (AAA pattern) |
