# Vault Structure

This page explains how cc-obsidian-mem organizes knowledge in your Obsidian vault.

---

## Overview

All memory content is stored in a single folder inside your vault (default: `_claude-mem`). This keeps your coding knowledge separate from your other notes.

```
your-vault/
├── _claude-mem/           ← Memory system root
│   ├── index.md           ← Dashboard with Dataview queries
│   ├── projects/          ← Project-specific knowledge
│   │   └── my-project/
│   │       ├── my-project.md
│   │       ├── decisions/
│   │       ├── errors/
│   │       ├── patterns/
│   │       ├── research/
│   │       ├── sessions/
│   │       └── canvases/
│   ├── global/            ← Cross-project knowledge
│   └── templates/         ← Note templates
├── your-other-notes/      ← Your regular Obsidian notes
└── ...
```

---

## Folder Structure Explained

### Project Folders

Each project you work on gets its own folder:

```
_claude-mem/projects/my-project/
├── my-project.md          ← Project overview/index
├── _index.json            ← Search index (auto-generated)
├── decisions/
│   ├── decisions.md       ← Category index
│   └── use-postgresql.md  ← Individual decisions
├── errors/
│   ├── errors.md
│   └── auth-bug-fix.md
├── patterns/
│   ├── patterns.md
│   └── input-validation.md
├── research/
│   ├── research.md
│   └── api-rate-limits.md
├── sessions/
│   └── 2024-01-15_abc123.md
└── canvases/
    ├── dashboard.canvas
    ├── timeline.canvas
    └── graph.canvas
```

### Category Explanations

| Folder | Contains | Example |
|--------|----------|---------|
| `decisions/` | Architectural and design choices | "Use PostgreSQL for JSON support" |
| `errors/` | Errors and their solutions | "Fix for auth token expiration" |
| `patterns/` | Reusable code patterns | "Always validate input before DB" |
| `research/` | Q&A, explanations, external research | "How does OAuth2 work?" |
| `sessions/` | Session summaries (auto-generated) | Summary of what you did |
| `canvases/` | Visual Obsidian canvases | Dashboard, timeline, graph |

---

## File Naming

### Topic-Based Naming

Files are named by topic, not by date:

```
✓ authentication-bug.md
✓ use-postgresql-for-json.md
✓ api-rate-limiting-pattern.md

✗ 2024-01-15_authentication-bug.md    (old format)
```

**Why topic-based?**
- Easier to find files
- Duplicate topics automatically merge
- Cleaner file listing

### Automatic Deduplication

If you save knowledge about the same topic twice, the content is **merged** instead of creating duplicates:

```markdown
# authentication-bug.md

## Entry: 2024-01-15 10:30
First discovery of the bug...

## Entry: 2024-01-16 14:22
Additional findings and final fix...
```

---

## Note Structure

### Frontmatter

Every note has YAML frontmatter with metadata:

```yaml
---
type: "decision"
title: "Use PostgreSQL for JSON support"
project: "my-project"
created: "2024-01-15T10:30:00.000Z"
updated: "2024-01-16T14:22:00.000Z"
tags: ["database", "postgresql", "json"]
status: "active"
parent: "[[_claude-mem/projects/my-project/decisions/decisions]]"
entry_count: 2
---
```

| Field | Description |
|-------|-------------|
| `type` | Note category (decision, error, pattern, etc.) |
| `title` | Human-readable title |
| `project` | Which project this belongs to |
| `created` | When first created |
| `updated` | When last modified |
| `tags` | Searchable tags |
| `status` | `active` or `superseded` |
| `parent` | Link to category index |
| `entry_count` | Number of entries (for merged notes) |

### Note Content

After the frontmatter, the actual content:

```markdown
---
(frontmatter here)
---

Brief summary of the decision/error/pattern.

## Entry: 2024-01-15 10:30

Detailed content from the first entry...

## Entry: 2024-01-16 14:22

Additional content added later...
```

---

## Linking System

Notes are connected using Obsidian wikilinks:

### Parent Links

Every note links to its category index:

```
auth-bug.md → errors.md → my-project.md
```

This creates a nice hierarchy in Obsidian's graph view.

### Superseding Links

When a decision is updated:

```markdown
# old-decision.md
---
status: "superseded"
superseded_by: "[[new-decision]]"
---

# new-decision.md
---
supersedes: "[[old-decision]]"
---
```

---

## Canvas Files

Canvases are visual representations you can view in Obsidian:

### dashboard.canvas

Grid layout grouping notes by category:

```
┌─────────────┬─────────────┬─────────────┐
│  Decisions  │   Errors    │  Patterns   │
├─────────────┼─────────────┼─────────────┤
│ • Use PG    │ • Auth bug  │ • Validate  │
│ • Use JWT   │ • DB error  │ • Logging   │
└─────────────┴─────────────┴─────────────┘
```

### timeline.canvas

Decisions in chronological order:

```
Jan 15 ──→ Jan 20 ──→ Jan 25 ──→ Feb 1
  │          │          │          │
Use PG    Use JWT    Add cache   ...
```

### graph.canvas

Radial knowledge graph centered on the project:

```
           decisions
              ↑
    errors ← PROJECT → patterns
              ↓
           research
```

---

## Session Files

Session summaries are auto-generated:

```
sessions/
├── 2024-01-15_abc123.md
├── 2024-01-16_def456.md
└── 2024-01-17_ghi789.md
```

Each contains:
- Session duration
- Files explored
- Commands run
- Key decisions made
- Errors encountered

---

## Index Files

### Category Indexes

Each category has an index file (`decisions.md`, `errors.md`, etc.) that:
- Lists all notes in that category
- Provides Dataview queries for dynamic listing
- Acts as the parent for all notes

### JSON Indexes

`_index.json` files are auto-generated for fast searching:

```json
{
  "notes": [
    {
      "path": "decisions/use-postgresql.md",
      "title": "Use PostgreSQL",
      "type": "decision",
      "tags": ["database"]
    }
  ]
}
```

You don't need to edit these—they're managed automatically.

---

## Global Folder

Cross-project knowledge goes here:

```
_claude-mem/global/
├── patterns/
│   └── general-validation.md
└── knowledge/
    └── oauth2-explained.md
```

Use for patterns and knowledge that apply to ALL your projects.

---

## Viewing in Obsidian

### Graph View

Open Obsidian's graph view to see how notes connect:
1. Click the graph icon in the left sidebar
2. Or press `Ctrl/Cmd + G`

Filter to just memory notes by searching `path:_claude-mem`

### Dataview Queries

If you have the Dataview plugin, the index files include dynamic queries:

```dataview
TABLE type, created
FROM "_claude-mem/projects/my-project"
SORT created DESC
```

### Canvas View

Open `.canvas` files to see visual layouts:
1. Navigate to `canvases/` folder
2. Click on `dashboard.canvas`
3. Explore the visual layout

---

## Archive Folder

When notes are consolidated or cleaned up, originals go to `.archive/`:

```
decisions/
├── decisions.md
├── use-postgresql.md
└── .archive/
    └── 2024-01-15_old-decision.md
```

The archive preserves history while keeping your main folders clean.

---

## Related Pages

- [[Configuration]] - Change the memory folder name
- [[MCP-Tools]] - Tools that read/write to the vault
- [[Skills]] - Commands for vault maintenance
