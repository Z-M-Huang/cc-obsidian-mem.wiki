# Getting Started

This guide will help you install and set up cc-obsidian-mem from scratch. No prior experience required!

---

## What You'll Need

Before starting, make sure you have these installed:

### 1. Claude Code

Claude Code is Anthropic's command-line tool for coding with Claude AI.

**Check if installed:**
```bash
claude --version
```

**If not installed:** Download from [claude.ai/download](https://claude.ai/download)

### 2. Bun

Bun is a fast JavaScript runtime that the plugin uses.

**Check if installed:**
```bash
bun --version
```

**If not installed:**

- **macOS/Linux:**
  ```bash
  curl -fsSL https://bun.sh/install | bash
  ```

- **Windows:**
  ```powershell
  powershell -c "irm bun.sh/install.ps1 | iex"
  ```

### 3. Obsidian

Obsidian is a powerful note-taking app where your knowledge base will live.

**If not installed:** Download from [obsidian.md](https://obsidian.md/)

### 4. An Obsidian Vault

You need an existing Obsidian vault. If you don't have one:

1. Open Obsidian
2. Click "Create new vault"
3. Choose a name and location
4. Click "Create"

**Remember the vault location!** You'll need it during setup.

---

## Step 1: Install the Plugin

Open your terminal and start Claude Code:

```bash
claude
```

Once Claude Code is running, type these commands:

```
/plugin marketplace add z-m-huang/cc-obsidian-mem
```

Wait for it to complete, then:

```
/plugin install cc-obsidian-mem
```

You should see a success message.

---

## Step 2: Run the Setup Wizard

The setup wizard will configure the plugin for you.

**Find the plugin directory:**

- **macOS/Linux:** `~/.claude/plugins/cc-obsidian-mem/plugin`
- **Windows:** `%USERPROFILE%\.claude\plugins\cc-obsidian-mem\plugin`

**Run the setup:**

```bash
cd ~/.claude/plugins/cc-obsidian-mem/plugin
bun run setup
```

The wizard will ask you:

1. **Vault path** - Enter the full path to your Obsidian vault
   - Example (macOS): `/Users/yourname/Documents/MyVault`
   - Example (Windows): `C:\Users\yourname\Documents\MyVault`

2. **Memory folder name** - Press Enter to use the default (`_claude-mem`)

The wizard will create a configuration file at `~/.cc-obsidian-mem/config.json`.

---

## Step 3: Restart Claude Code

For the plugin to take effect, you need to restart Claude Code:

1. Exit Claude Code (type `exit` or press Ctrl+C)
2. Start Claude Code again: `claude`

---

## Step 4: Verify Installation

Check that the plugin is loaded:

```
/plugin list
```

You should see `cc-obsidian-mem` in the list.

---

## Step 5: Enable Proactive Memory Use (Important!)

By default, Claude won't automatically use the memory tools. You need to tell it to!

### Option A: Add to Your Project (Recommended)

Create or edit a file called `CLAUDE.md` in your project root and add:

```markdown
## Memory System (cc-obsidian-mem)

You have access to a persistent memory system via MCP tools. Use it proactively.

### When to Search Memory

Search memory (`mem_search`) when:
- Starting work on this codebase
- Encountering an error
- Making architectural decisions
- I ask "how did we..." or "why did we..."

### When to Save to Memory

Save to memory (`mem_write`) when:
- Making significant decisions
- Solving tricky bugs
- Discovering important patterns
```

### Option B: Add Globally

To enable memory for ALL your projects, add the above to:

- **macOS/Linux:** `~/.claude/CLAUDE.md`
- **Windows:** `%USERPROFILE%\.claude\CLAUDE.md`

---

## Step 6: Start Using It!

Now you're ready to go! Here are some things to try:

### Search Your Memory
```
/mem-search authentication
```

### Save Something Important
```
/mem-save decision: We chose PostgreSQL for the database because of its JSON support
```

### Check Memory Status
```
/mem-status
```

### Ask Claude to Use Memory
Just ask naturally:
- "Search memory for how we handled rate limiting"
- "Save this as a pattern for future reference"
- "What decisions have we made about the API?"

---

## What Happens Automatically

Once installed, the plugin automatically:

1. **Tracks your sessions** - Every time you use Claude Code
2. **Captures tool usage** - Files read, edited, commands run
3. **Extracts knowledge** - When you run `/compact` or end a session
4. **Saves to vault** - Decisions, errors, patterns, learnings

You don't need to do anything special—just code normally!

---

## Next Steps

- [[Configuration]] - Customize how the plugin works
- [[MCP-Tools]] - Learn about all available tools
- [[Skills]] - Master the slash commands
- [[Vault-Structure]] - Understand how knowledge is organized

---

## Need Help?

If something isn't working:

1. Check [[Troubleshooting]] for common issues
2. Look at [[FAQ]] for answers
3. [Open an issue](https://github.com/Z-M-Huang/cc-obsidian-mem/issues) on GitHub
