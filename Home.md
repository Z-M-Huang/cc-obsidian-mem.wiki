# cc-obsidian-mem

**Persistent memory for Claude Code, powered by Obsidian.**

cc-obsidian-mem automatically captures your coding sessions—decisions, errors, patterns, and learnings—into a browsable, searchable knowledge base in your Obsidian vault. Never lose track of why you made a decision or how you solved a tricky bug again.

---

## What Does It Do?

When you work with Claude Code, this plugin:

1. **Remembers your sessions** - Tracks what files you edited, commands you ran, and errors you encountered
2. **Extracts knowledge** - Uses AI to identify important decisions, patterns, and learnings from your conversations
3. **Organizes everything** - Stores knowledge in your Obsidian vault with proper linking and tagging
4. **Helps you recall** - Search and retrieve past knowledge directly from Claude Code

---

## Quick Links

| Page | Description |
|------|-------------|
| [[Getting-Started]] | **Start here!** Prerequisites, installation, and first-time setup |
| [[Installation]] | Detailed installation instructions with screenshots |
| [[Configuration]] | All configuration options explained |
| [[MCP-Tools]] | Available tools Claude can use (search, write, etc.) |
| [[Skills]] | Slash commands you can use (`/mem-search`, `/mem-save`, etc.) |
| [[Vault-Structure]] | How your knowledge base is organized |
| [[Troubleshooting]] | Common issues and how to fix them |
| [[FAQ]] | Frequently asked questions |

---

## Requirements

Before installing, make sure you have:

- **[Claude Code](https://claude.ai/download)** - Anthropic's CLI tool for coding with Claude
- **[Bun](https://bun.sh/)** - JavaScript runtime (used by the plugin)
- **[Obsidian](https://obsidian.md/)** - Where your knowledge base lives
- **An existing Obsidian vault** - The plugin won't create one for you

---

## 5-Minute Quick Start

```bash
# 1. Install the plugin from marketplace
claude
> /plugin marketplace add z-m-huang/cc-obsidian-mem
> /plugin install cc-obsidian-mem

# 2. Run the setup wizard
cd ~/.claude/plugins/cc-obsidian-mem/plugin
bun run setup

# 3. Restart Claude Code
# Exit and reopen Claude Code to load the plugin

# 4. Start coding!
# The plugin now automatically tracks your sessions
```

For detailed instructions, see [[Getting-Started]].

---

## How It Works (Simple Version)

```
You use Claude Code
        ↓
Plugin captures what happens (edits, commands, errors)
        ↓
AI extracts important knowledge
        ↓
Knowledge saved to your Obsidian vault
        ↓
You can search/browse anytime
```

---

## Example Use Cases

### "How did I fix that authentication bug last week?"
```
/mem-search authentication bug fix
```

### "What was our decision about the database schema?"
```
/mem-search database schema decision
```

### "Save this pattern for future reference"
```
/mem-save pattern: Always validate user input before database queries
```

---

## Support

- **Issues**: [GitHub Issues](https://github.com/Z-M-Huang/cc-obsidian-mem/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Z-M-Huang/cc-obsidian-mem/discussions)

---

## License

MIT License - free to use, modify, and distribute.
