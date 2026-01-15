# MCP Tools

MCP (Model Context Protocol) tools are functions that Claude can use to interact with your memory system. These work behind the scenes—you don't call them directly, but Claude uses them when appropriate.

---

## What Are MCP Tools?

When you ask Claude something like "search my memory for authentication bugs," Claude uses MCP tools to actually perform that search. Think of them as Claude's hands for working with your knowledge base.

---

## Available Tools

### mem_search

**Purpose:** Search your knowledge base

**When Claude uses it:**
- You ask to find something
- Starting work on a project (if context injection is enabled)
- Looking for related past work

**Example prompts that trigger this:**
- "Search memory for authentication"
- "What did we decide about the database?"
- "Find errors related to API calls"

**What it searches:**
- Note titles
- Note content
- Tags
- Project names

---

### mem_read

**Purpose:** Read the full content of a specific note

**When Claude uses it:**
- After finding something with search
- When you ask for details about a specific topic
- When referencing a known note

**Example prompts:**
- "Show me the full details of that authentication decision"
- "Read the database schema pattern"

---

### mem_write

**Purpose:** Save decisions, patterns, or learnings to your knowledge base

**When Claude uses it:**
- You explicitly ask to save something
- A significant decision is made
- A pattern is identified

**What it can save:**

| Type | Description | Example |
|------|-------------|---------|
| `decision` | Architectural or design choices | "Use PostgreSQL for JSON support" |
| `pattern` | Reusable code patterns | "Always validate input before DB queries" |
| `error` | Error patterns and solutions | "Fix for TypeScript import error" |
| `learning` | Things learned during development | "This API has rate limits" |

**Example prompts:**
- "Save this as a decision"
- "Remember this pattern for the future"
- "Record this error and how we fixed it"

---

### mem_write_knowledge

**Purpose:** Save Q&A, explanations, and research notes

**When Claude uses it:**
- Saving answers to questions
- Recording explanations of complex topics
- Documenting research findings

**What it can save:**

| Type | Description |
|------|-------------|
| `qa` | Questions and answers |
| `explanation` | How something works |
| `research` | External findings |
| `learning` | Insights gained |

**Example prompts:**
- "Save this explanation for future reference"
- "Record this as Q&A"
- "Save this research"

---

### mem_supersede

**Purpose:** Replace outdated information with new information

**When Claude uses it:**
- A previous decision is being changed
- Updating outdated patterns
- Correcting old information

**How it works:**
1. Creates a new note with updated information
2. Links the old note to the new one
3. Links the new note back to the old one
4. Marks the old note as superseded

**Example prompts:**
- "Update our decision about the database - we're now using MySQL instead"
- "This pattern is outdated, replace it with..."

---

### mem_project_context

**Purpose:** Get a summary of everything about a project

**When Claude uses it:**
- At the start of a session
- When you switch to a different project
- When you ask for project overview

**What it returns:**
- Recent decisions
- Unresolved errors
- Active patterns
- Recent session history

**Example prompts:**
- "What do you know about this project?"
- "Give me context on this codebase"
- "What have we been working on?"

---

### mem_list_projects

**Purpose:** Show all projects in the knowledge base

**When Claude uses it:**
- You ask what projects exist
- Deciding where to save something
- Understanding your knowledge base

**Example prompts:**
- "What projects do I have in memory?"
- "List all tracked projects"

---

### mem_generate_canvas

**Purpose:** Create visual Obsidian canvases for a project

**When Claude uses it:**
- You ask for a visualization
- After significant knowledge is added
- When exploring a project's knowledge

**Canvas types:**

| Type | Description |
|------|-------------|
| `dashboard` | Grid layout grouped by category |
| `timeline` | Decisions in chronological order |
| `graph` | Radial knowledge graph |

**Example prompts:**
- "Generate canvases for this project"
- "Create a visual dashboard of our decisions"

---

### mem_file_ops

**Purpose:** Manage files in the knowledge base

**When Claude uses it:**
- Cleaning up duplicate notes
- Reorganizing knowledge
- Archiving old content

**Operations:**

| Action | Description |
|--------|-------------|
| `delete` | Remove a file |
| `move` | Relocate a file |
| `mkdir` | Create a folder |

**Safety features:**
- Cannot delete category index files
- Validates all paths
- Prevents operations outside the vault

---

## Enabling Proactive Tool Use

By default, Claude won't use these tools unless you ask. To enable proactive use, add instructions to your `CLAUDE.md`:

```markdown
## Memory System

You have access to memory tools. Use them proactively:

- Search memory at session start
- Save important decisions automatically
- Check for related errors when debugging
```

See [[Getting-Started]] for the full recommended instructions.

---

## Tool Usage Examples

### Example 1: Finding Past Work

**You say:** "Did we make any decisions about authentication?"

**Claude does:**
1. Uses `mem_search` with query "authentication" and type "decision"
2. Uses `mem_read` to get full details of results
3. Summarizes findings for you

### Example 2: Saving a Decision

**You say:** "Let's use JWT tokens. Save this decision."

**Claude does:**
1. Uses `mem_write` with type "decision"
2. Includes context from the conversation
3. Confirms the note was saved

### Example 3: Starting a New Session

**Claude automatically:**
1. Uses `mem_project_context` to get recent history
2. Mentions relevant past decisions or errors
3. Provides better context-aware assistance

---

## Related Pages

- [[Skills]] - Slash commands for direct memory access
- [[Configuration]] - Configure tool behavior
- [[Vault-Structure]] - Where tools save things
