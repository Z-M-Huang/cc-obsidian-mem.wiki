# Frequently Asked Questions

Common questions about cc-obsidian-mem.

---

## General Questions

### What is cc-obsidian-mem?

cc-obsidian-mem is a plugin for Claude Code that automatically captures and organizes knowledge from your coding sessions into an Obsidian vault. It remembers decisions you make, errors you solve, and patterns you discover.

---

### Do I need to pay for this?

No, cc-obsidian-mem is free and open source (MIT license).

However, the AI-powered knowledge extraction uses your Claude Code subscription—there's no additional cost beyond your existing Claude usage.

---

### Does this work with the Claude web interface?

No, cc-obsidian-mem only works with **Claude Code** (the command-line tool), not the web interface at claude.ai.

---

### What's the difference between this and just taking notes?

cc-obsidian-mem:
- **Automatically captures** knowledge (you don't have to remember to save things)
- **Extracts insights** using AI (identifies decisions, patterns, errors)
- **Organizes everything** with proper linking and tagging
- **Integrates with Claude** so it can recall past knowledge

Manual notes require you to remember to write things down and won't automatically integrate with Claude.

---

## Installation Questions

### Where does the plugin store data?

Two locations:

1. **Configuration & database:** `~/.cc-obsidian-mem/`
   - `config.json` - Your settings
   - `sessions.db` - Session database

2. **Knowledge base:** Your Obsidian vault
   - Default folder: `_claude-mem/`
   - All notes, canvases, and indexes

---

### Can I use a vault on cloud storage (Dropbox, iCloud, etc.)?

Yes, as long as the vault path is accessible as a regular folder on your file system. The plugin doesn't care where the folder actually lives.

**Tip:** Avoid syncing the SQLite database (`~/.cc-obsidian-mem/sessions.db`) across devices—it can cause conflicts.

---

### Can I change the memory folder name?

Yes, in your config:

```json
"vault": {
  "path": "/path/to/vault",
  "memFolder": "my-custom-folder"
}
```

---

## Usage Questions

### How do I get Claude to use memory automatically?

Add instructions to your project's `CLAUDE.md` file. See [[Getting-Started#Step 5]] for the recommended instructions.

---

### When does knowledge get saved?

Knowledge is extracted:

1. **When you run `/compact`** - Manual trigger
2. **When a session ends** - Automatic (if you exit gracefully)
3. **When you explicitly save** - Using `/mem-save` or asking Claude

For best results, run `/compact` periodically during long sessions.

---

### Can I edit notes in Obsidian?

Yes! The notes are regular Markdown files. You can:
- Edit content
- Add tags
- Create links to other notes
- Reorganize files

**Caution:** Don't rename or move category index files (like `decisions.md`)—the plugin expects them in specific locations.

---

### How do I save something manually?

Use the `/mem-save` command:

```
/mem-save decision: We chose React for the frontend

/mem-save pattern: Always use TypeScript strict mode

/mem-save learning: This API requires OAuth2
```

Or ask Claude naturally: "Save this as a decision for future reference"

---

### Can I delete notes?

Yes, you can delete notes from Obsidian like any other file. The plugin will handle missing notes gracefully.

To bulk clean up, use `/mem-consolidate` to merge duplicates and archive old versions.

---

## Privacy & Security Questions

### Is my data sent anywhere?

Your knowledge stays in your local Obsidian vault. The only external communication is:

1. **Claude API calls** - When extracting knowledge (same as normal Claude usage)
2. **Plugin updates** - When you update via the marketplace

No data is sent to third-party servers.

---

### Can I disable certain captures?

Yes, in your config:

```json
"capture": {
  "fileEdits": true,      // Disable to stop tracking edits
  "bashCommands": true,   // Disable to stop tracking commands
  "bashOutput": {
    "enabled": false      // Disable to stop capturing output
  }
}
```

---

### Are API keys or secrets captured?

The plugin tries to avoid capturing sensitive data, but it's not foolproof. Best practices:

1. **Use environment variables** for secrets (not hardcoded)
2. **Disable bash output capture** if you run sensitive commands
3. **Review saved notes** periodically

---

## Performance Questions

### Does this slow down Claude Code?

Minimally. The plugin:
- Captures data asynchronously
- Uses efficient SQLite storage
- Processes knowledge in the background

Most operations complete in milliseconds.

---

### How much disk space does it use?

Depends on usage, but typically:
- **Database:** 1-10 MB
- **Knowledge base:** 10-100 MB for active use

Notes are plain text, so they're very space-efficient.

---

### Can I use this with large projects?

Yes. The plugin uses:
- Indexed JSON files for fast search
- SQLite for efficient session storage
- Topic-based deduplication to prevent bloat

---

## Troubleshooting Questions

### Why does `--continue` pick up the wrong session?

If Claude's `--continue` command picks up an agent session instead of your actual conversation, this is caused by polluted session files from cc-obsidian-mem's background processes.

**This was fixed in v1.0.4+** by using the `--no-session-persistence` flag.

If you upgraded from an older version, you have two cleanup options:

**Option 1: Delete all session history (simplest)**

This removes all Claude Code session history. You won't be able to `--continue` any previous sessions.

- **Windows:** Delete all contents in `%USERPROFILE%\.claude\projects`
- **macOS/Linux:** `rm -rf ~/.claude/projects/*`

**Option 2: Targeted cleanup (preserves other sessions)**

Only removes sessions polluted by cc-obsidian-mem:

**Windows (PowerShell):**
```powershell
Get-ChildItem "$env:USERPROFILE\.claude\projects" -Recurse -Filter "*.jsonl" |
  Where-Object { (Get-Content $_.FullName -Raw) -match "cc-mem-agent|cc-obsidian-mem-" } |
  Remove-Item -Force
Get-ChildItem "$env:USERPROFILE\.claude\projects" -Recurse -Filter "sessions-index.json" |
  Remove-Item -Force
```

**macOS/Linux:**
```bash
grep -rl "cc-mem-agent\|cc-obsidian-mem-" ~/.claude/projects --include="*.jsonl" | xargs rm -f
find ~/.claude/projects -name "sessions-index.json" -delete
```

See [[Troubleshooting]] for more details.

---

### Why isn't Claude using the memory tools?

Claude needs to be told to use them. Add the memory instructions to your `CLAUDE.md` file. See [[Getting-Started#Step 5]].

---

### Why are there duplicate notes?

If you upgraded from an older version, you might have both:
- Date-prefixed files: `2024-01-15_topic.md`
- Topic-based files: `topic.md`

Run `/mem-consolidate` to merge them.

---

### Why is my canvas empty?

Canvases are generated from existing notes. If you have no notes in a project, the canvas will be empty.

Save some knowledge first, then regenerate the canvas.

---

### How do I reset everything?

To start fresh:

```bash
# Remove database (keeps vault knowledge)
rm ~/.cc-obsidian-mem/sessions.db

# Remove all config and data
rm -rf ~/.cc-obsidian-mem

# Remove vault knowledge (careful!)
rm -rf /path/to/vault/_claude-mem
```

Then run setup again.

---

## Feature Questions

### Can I use this across multiple computers?

The knowledge base (in your Obsidian vault) can be synced across computers.

However:
- Don't sync `sessions.db` (it's computer-specific)
- Run setup on each computer
- Each computer needs Claude Code and the plugin installed

---

### Does this work with VS Code / other editors?

The plugin works with Claude Code, which can be used alongside any editor. Claude Code itself has VS Code and JetBrains integrations.

The knowledge base in Obsidian is independent of which editor you use.

---

### Can I export my knowledge?

Yes! Your knowledge is stored as plain Markdown files. You can:
- Copy files anywhere
- Convert to other formats
- Use Obsidian's export features
- Process with any Markdown tool

---

### Are there plans for X feature?

Check the [GitHub Issues](https://github.com/Z-M-Huang/cc-obsidian-mem/issues) for planned features and to request new ones.

---

## Getting More Help

- [[Troubleshooting]] - Detailed problem solutions
- [[Configuration]] - All settings explained
- [GitHub Discussions](https://github.com/Z-M-Huang/cc-obsidian-mem/discussions) - Community Q&A
- [GitHub Issues](https://github.com/Z-M-Huang/cc-obsidian-mem/issues) - Bug reports
