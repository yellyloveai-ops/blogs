# CLAUDE.md

Instructions and context for Claude Code working in this repository.

## Project Overview

This is a **technical blog repository** for the yellyloveai-ops project. All content is published as Markdown files in the repo root. There is no build system, no package.json, no CI/CD — just well-structured articles.

Articles cover: AI agent runtime design, scheduling, self-spawning agents, privilege management, prompt marketplaces, and the broader yelly-time / YellyRock ecosystem.

## Repository Structure

```
/
├── AGENTS.md                    # Contributor guidelines (all agents should read this)
├── CLAUDE.md                    # This file
├── LICENSE                      # Apache 2.0 — do not modify
├── Evolve Me.md                 # Blog post (legacy filename with spaces)
├── yelly-abstraction.md         # Blog post
├── yelly-calendar.md            # Blog post
├── yelly-calendar-assisant.md   # Blog post (filename has a typo — do not rename)
├── yelly-self-schedule.md       # Blog post
├── yelly-spawn.md               # Blog post
├── yelly_evolve.md              # Blog post (duplicate of Evolve Me.md — do not delete)
├── yelly_market.md              # Blog post
├── yelly_runtime.md             # Blog post
└── yelly_yolo.md                # Blog post
```

All blog posts live flat in the root. Do not create subdirectories.

## Development Branch

Current feature branch: `claude/claude-md-docs-adBl7`

Always develop on this branch. Push with:
```
git push -u origin claude/claude-md-docs-adBl7
```

## Content Conventions

### Structure of every post

```markdown
# Post Title

*N min read · team*

Opening paragraph — state the problem directly.

---

## Section Heading

Body content. Use concrete examples over abstract descriptions.

---

## Key Takeaways / What This Means

Clear closing — one actionable takeaway or call to action.
```

- Byline format: `*N min read · team*` (typically `5 min read · YellyRock team` or `yelly-time community`)
- Use `---` horizontal rules as section separators between major sections
- Posts target 500–1,000 words
- Lead with the problem, then the solution — no preamble fluff
- Tone: concise, technical, practitioner-focused

### File naming

| Situation | Convention | Example |
|-----------|-----------|---------|
| New post | kebab-case | `yelly-new-topic.md` |
| Existing files with underscores | Leave as-is | `yelly_runtime.md` |
| Existing files with spaces | Leave as-is | `Evolve Me.md` |

**Never rename existing files** — external links and history depend on them.

### Voice and style

- Write for practitioners who are already building AI pipelines
- Assume technical readers — do not over-explain fundamentals
- Use "you" and "your" to address the reader directly
- Short sentences and paragraphs; no walls of text
- Code blocks and inline `code` for commands, file paths, and API names
- Tables and bullet lists for comparisons and feature sets

## Existing Post Summaries

Read at least two posts before drafting a new one to calibrate voice.

| File | Core topic |
|------|-----------|
| `yelly_runtime.md` | Why repeating tasks on a schedule beats one-shot agent runs |
| `yelly_yolo.md` | Auto-fix loops, privilege analysis, error resilience |
| `yelly-spawn.md` | Agents spawning child agents for parallelism (max 5 children) |
| `yelly-self-schedule.md` | Natural-language task scheduling without cron syntax |
| `yelly_market.md` | Prompt/skill distribution via JSON catalogs and BYOS |
| `yelly-abstraction.md` | Abstracting the AI CLI runtime (Claude Code, codex, kiro) |
| `yelly-calendar.md` | Calendar view for managing AI agent workloads |
| `yelly-calendar-assisant.md` | AI-managed scheduling optimization with human review |
| `yelly_evolve.md` / `Evolve Me.md` | AI-assisted feature requests via PR (duplicate files) |

## Terminology Glossary

| Term | Meaning |
|------|---------|
| **yelly-time** | The scheduling / agent runtime server — primary subject of the blog |
| **YellyRock** | Browser extension / skill distribution tool |
| **YellyClaw** | Server manager UI for yelly-time |
| **session** | A running Claude Code agent instance managed by yelly-time |
| **child session** | A sub-agent spawned by a parent session (max 5 per parent) |
| **BYOS** | Bring Your Own Skills — user-supplied prompt catalogs |
| **privilege analysis** | Examining which tools/permissions a scheduled task actually needs |

## What Claude Should NOT Do

- Do not modify `LICENSE`
- Do not delete or rename any existing `.md` file
- Do not add build systems, `package.json`, `tsconfig.json`, or CI configs unless explicitly requested
- Do not reformat existing posts (whitespace, heading levels, etc.)
- Do not create subdirectories
- Do not add front-matter YAML (`---` at the top) to posts — the repo does not use a static site generator

## Git Workflow

This repo has no test suite and no linter. Commits are straightforward:

```bash
# Stage and commit
git add <specific-files>
git commit -m "Descriptive message"

# Push to feature branch
git push -u origin claude/claude-md-docs-adBl7
```

Prefer specific file staging over `git add -A` to avoid accidentally committing unintended files.

## Notes on Current State

- `Evolve Me.md` and `yelly_evolve.md` are **identical duplicates** — this is a known historical artifact; do not delete either without explicit instruction
- `yelly-calendar-assisant.md` has a typo in the filename (`assisant` instead of `assistant`) — do not rename it
- No `README.md` exists; `AGENTS.md` serves as the primary contributor reference
