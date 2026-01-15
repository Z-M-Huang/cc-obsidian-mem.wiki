# Configuration

This page explains all the configuration options for cc-obsidian-mem.

---

## Configuration File Location

The configuration file is located at:

| OS | Path |
|----|------|
| macOS/Linux | `~/.cc-obsidian-mem/config.json` |
| Windows | `%USERPROFILE%\.cc-obsidian-mem\config.json` |

---

## Full Configuration Example

Here's a complete configuration file with all options:

```json
{
  "vault": {
    "path": "/path/to/your/obsidian/vault",
    "memFolder": "_claude-mem"
  },
  "logging": {
    "verbose": false,
    "logDir": "/tmp"
  },
  "capture": {
    "fileEdits": true,
    "bashCommands": true,
    "bashOutput": {
      "enabled": true,
      "maxLength": 5000
    },
    "errors": true,
    "decisions": true
  },
  "summarization": {
    "enabled": true,
    "model": "sonnet",
    "sessionSummary": true,
    "errorSummary": true,
    "timeout": 180000
  },
  "contextInjection": {
    "enabled": true,
    "maxTokens": 4000,
    "includeRelatedErrors": true,
    "includeProjectPatterns": true
  },
  "canvas": {
    "enabled": true,
    "autoGenerate": true,
    "updateStrategy": "always"
  },
  "processing": {
    "frequency": "compact-only",
    "periodicInterval": 10
  }
}
```

---

## Configuration Sections

### Vault Settings

```json
"vault": {
  "path": "/path/to/your/obsidian/vault",
  "memFolder": "_claude-mem"
}
```

| Option | Required | Description |
|--------|----------|-------------|
| `path` | Yes | Full path to your Obsidian vault |
| `memFolder` | No | Folder name for memory storage (default: `_claude-mem`) |

**Tips:**
- Use absolute paths, not relative paths
- The `memFolder` will be created inside your vault automatically
- Choose a folder name starting with `_` to keep it at the top in Obsidian

---

### Logging Settings

```json
"logging": {
  "verbose": false,
  "logDir": "/tmp"
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `verbose` | `false` | Enable detailed debug logging |
| `logDir` | System temp dir | Where to store log files |

**When to enable verbose logging:**
- Debugging issues
- Understanding what the plugin is doing
- Reporting bugs (logs help us help you!)

**Log file locations:**
- Hook logs: `{logDir}/cc-obsidian-mem-{session_id}.log`
- MCP server logs: `{logDir}/cc-obsidian-mem-mcp.log`

**Viewing logs:**
```bash
# macOS/Linux - watch logs in real-time
tail -f /tmp/cc-obsidian-mem-*.log

# Windows - in PowerShell
Get-Content $env:TEMP\cc-obsidian-mem-*.log -Wait
```

---

### Capture Settings

```json
"capture": {
  "fileEdits": true,
  "bashCommands": true,
  "bashOutput": {
    "enabled": true,
    "maxLength": 5000
  },
  "errors": true,
  "decisions": true
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `fileEdits` | `true` | Track which files you edit |
| `bashCommands` | `true` | Track bash commands you run |
| `bashOutput.enabled` | `true` | Capture command output |
| `bashOutput.maxLength` | `5000` | Max characters of output to capture |
| `errors` | `true` | Track errors encountered |
| `decisions` | `true` | Identify and save decisions |

**Tip:** Keep all captures enabled unless you have a specific reason to disable them.

---

### Summarization Settings

```json
"summarization": {
  "enabled": true,
  "model": "sonnet",
  "sessionSummary": true,
  "errorSummary": true,
  "timeout": 180000
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `true` | Enable AI-powered knowledge extraction |
| `model` | `"sonnet"` | Which Claude model to use (`sonnet`, `opus`, or `haiku`) |
| `sessionSummary` | `true` | Generate session summary notes |
| `errorSummary` | `true` | Extract learnings from errors |
| `timeout` | `180000` | Max time for summarization (milliseconds) |

**Model comparison:**

| Model | Speed | Quality | Cost |
|-------|-------|---------|------|
| `haiku` | Fastest | Good | Lowest |
| `sonnet` | Balanced | Better | Medium |
| `opus` | Slowest | Best | Highest |

**Recommendation:** Start with `sonnet` for a good balance.

---

### Context Injection Settings

```json
"contextInjection": {
  "enabled": true,
  "maxTokens": 4000,
  "includeRelatedErrors": true,
  "includeProjectPatterns": true
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `true` | Inject relevant memory context at session start |
| `maxTokens` | `4000` | Max tokens of context to inject |
| `includeRelatedErrors` | `true` | Include past errors related to current project |
| `includeProjectPatterns` | `true` | Include patterns from current project |

**What is context injection?**

When you start a session, the plugin can automatically tell Claude about relevant past knowledge. This helps Claude remember things without you having to ask!

---

### Canvas Settings

```json
"canvas": {
  "enabled": true,
  "autoGenerate": true,
  "updateStrategy": "always"
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `false` | Enable canvas visualization generation |
| `autoGenerate` | `true` | Auto-generate when project context is requested |
| `updateStrategy` | `"always"` | How to handle existing canvases |

**Update strategies:**
- `"always"` - Regenerate canvases, overwriting any changes
- `"skip"` - Don't regenerate if canvas already exists (preserves manual edits)

**Canvas types generated:**
- `dashboard.canvas` - Grid layout of all knowledge by category
- `timeline.canvas` - Decisions sorted by date
- `graph.canvas` - Visual knowledge graph

---

### Processing Settings

```json
"processing": {
  "frequency": "compact-only",
  "periodicInterval": 10
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `frequency` | `"compact-only"` | When to extract knowledge |
| `periodicInterval` | `10` | Minutes between extractions (if periodic) |

**Frequency options:**
- `"compact-only"` - Only extract when you run `/compact` (recommended)
- `"periodic"` - Extract every N minutes during active sessions

**Recommendation:** Use `"compact-only"` to avoid unnecessary API usage.

---

## Minimal Configuration

If you just want to get started, you only need:

```json
{
  "vault": {
    "path": "/path/to/your/obsidian/vault"
  }
}
```

All other options will use sensible defaults.

---

## Changing Configuration

After changing `config.json`:

1. Save the file
2. Restart Claude Code for changes to take effect

---

## Configuration Tips

### For Beginners

Start with the minimal configuration and add options as needed.

### For Power Users

Enable verbose logging during development to understand what's happening:

```json
"logging": {
  "verbose": true
}
```

### For Privacy-Conscious Users

Disable bash output capture if you run sensitive commands:

```json
"capture": {
  "bashOutput": {
    "enabled": false
  }
}
```

### For Large Projects

Increase context injection tokens if you have a lot of history:

```json
"contextInjection": {
  "maxTokens": 8000
}
```

---

## Related Pages

- [[Installation]] - Setup instructions
- [[Troubleshooting]] - Common configuration issues
