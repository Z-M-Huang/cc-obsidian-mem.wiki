# Skills (Slash Commands)

Skills are slash commands you can type directly in Claude Code. Unlike MCP tools (which Claude uses), skills are commands YOU use.

---

## Available Skills

### /mem-search

Search your knowledge base for past decisions, errors, patterns, and learnings.

**Usage:**
```
/mem-search <query>
```

**Examples:**
```
/mem-search authentication
/mem-search database error
/mem-search API rate limiting
/mem-search TypeError fix
```

**What it searches:**
- Note titles and content
- All note types (decisions, errors, patterns, etc.)
- All projects (or filter by project)

**Tips:**
- Use specific keywords for better results
- Combine terms: `authentication JWT decision`
- Results show title, type, and preview

---

### /mem-save

Explicitly save something to your knowledge base.

**Usage:**
```
/mem-save <type>: <content>
```

**Types you can save:**

| Type | Use For |
|------|---------|
| `decision` | Architectural or design choices |
| `pattern` | Reusable code patterns |
| `learning` | Things you learned |
| `error` | Error solutions |

**Examples:**
```
/mem-save decision: We chose PostgreSQL because of its excellent JSON support

/mem-save pattern: Always validate user input before database operations

/mem-save learning: The GitHub API rate limits at 5000 requests per hour

/mem-save error: "Cannot read property of undefined" - caused by async timing issue
```

**Tips:**
- Be descriptive! Future you will thank you
- Include the "why" not just the "what"
- Add context that will help you remember

---

### /mem-status

Check the status of your memory system.

**Usage:**
```
/mem-status
```

**What it shows:**
- Vault path and status
- Number of tracked projects
- Recent activity
- Configuration status

**When to use:**
- After installation to verify setup
- When troubleshooting issues
- To see what projects exist

---

### /mem-consolidate

Interactively merge duplicate notes in your knowledge base.

**Usage:**
```
/mem-consolidate
/mem-consolidate project:my-project
```

**What it does:**
1. Scans for notes with similar topics
2. Shows you potential duplicates
3. Lets you decide: merge, keep separate, or skip
4. Archives original files after merging

**When to use:**
- After upgrading from an older version
- When you notice duplicate notes
- Periodic cleanup of your knowledge base

**Options during consolidation:**

| Choice | What Happens |
|--------|--------------|
| Merge all | Combines duplicates into one note |
| Keep separate | Leaves notes as-is (they're different topics) |
| Rename one | Change a note's topic name |
| Skip | Decide later |

---

### /mem-audit

Scan your knowledge base for structural issues.

**Usage:**
```
/mem-audit
/mem-audit project:my-project
```

**What it checks:**
- Broken links between notes
- Orphan notes (no connections)
- Missing index files
- Structural inconsistencies

**Output:**
- List of issues found
- Suggested fixes
- Summary statistics

---

### /mem-fix

Fix issues detected by `/mem-audit`.

**Usage:**
```
/mem-fix
/mem-fix dryRun:true
```

**Options:**

| Option | Description |
|--------|-------------|
| `dryRun:true` | Preview changes without applying |
| `dryRun:false` | Apply fixes (default) |

**What it can fix:**
- Recreate missing index files
- Fix broken parent links
- Clean up orphan notes

**Tip:** Always run with `dryRun:true` first to preview changes!

---

### /mem-validate

AI-powered validation of your knowledge against the actual codebase.

**Usage:**
```
/mem-validate
/mem-validate project:my-project
```

**What it does:**
1. Reads your documented knowledge
2. Compares against current code
3. Identifies outdated or stale information

**Example findings:**
- "Decision about using Express.js may be outdated - codebase now uses Fastify"
- "Pattern documented at line 50 no longer exists in file"

**When to use:**
- Before major refactoring
- When returning to an old project
- Periodic knowledge maintenance

---

## Quick Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `/mem-search` | Find knowledge | `/mem-search auth bug` |
| `/mem-save` | Save knowledge | `/mem-save decision: Use Redis for caching` |
| `/mem-status` | Check system | `/mem-status` |
| `/mem-consolidate` | Merge duplicates | `/mem-consolidate` |
| `/mem-audit` | Find issues | `/mem-audit` |
| `/mem-fix` | Fix issues | `/mem-fix dryRun:true` |
| `/mem-validate` | Check freshness | `/mem-validate` |

---

## Skills vs. Natural Language

You can often accomplish the same thing by asking Claude naturally:

| Skill Command | Natural Language Equivalent |
|---------------|----------------------------|
| `/mem-search auth` | "Search memory for authentication" |
| `/mem-save decision: Use JWT` | "Save a decision that we're using JWT" |
| `/mem-status` | "What's the status of the memory system?" |

**When to use skills:**
- Quick, one-off actions
- When you know exactly what you want
- Faster than typing a full sentence

**When to use natural language:**
- Complex queries
- When you need Claude to interpret your intent
- Conversational interactions

---

## Common Workflows

### Starting a New Project

```
/mem-status                    # Check system is working
/mem-search similar-project    # Look for related work
```

### During Development

```
# Save important decisions as you make them
/mem-save decision: Chose Prisma ORM for type safety

# Save patterns you discover
/mem-save pattern: Use middleware for auth checks
```

### Debugging

```
# Search for past errors
/mem-search TypeError
/mem-search database connection error
```

### Periodic Maintenance

```
/mem-audit                     # Find issues
/mem-fix dryRun:true          # Preview fixes
/mem-fix                       # Apply fixes
/mem-consolidate              # Merge duplicates
/mem-validate                 # Check for stale info
```

---

## Related Pages

- [[MCP-Tools]] - Tools Claude uses behind the scenes
- [[Getting-Started]] - Initial setup
- [[Vault-Structure]] - Where knowledge is stored
