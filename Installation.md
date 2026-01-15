# Installation

This page provides detailed installation instructions for different scenarios.

---

## Installation Methods

### Method 1: From GitHub Marketplace (Recommended)

This is the easiest way to install the plugin.

```bash
# Start Claude Code
claude

# Add the marketplace repository
/plugin marketplace add z-m-huang/cc-obsidian-mem

# Install the plugin
/plugin install cc-obsidian-mem
```

### Method 2: From Local Clone

Use this if you want to modify the plugin or contribute to development.

```bash
# Clone the repository
git clone https://github.com/Z-M-Huang/cc-obsidian-mem.git

# Navigate to the plugin directory
cd cc-obsidian-mem/plugin

# Install dependencies
bun install

# In Claude Code, install from local path
/plugin marketplace add /path/to/cc-obsidian-mem
/plugin install cc-obsidian-mem
```

---

## Configuration

After installation, you need to configure the plugin to know where your Obsidian vault is.

### Option A: Setup Wizard (Recommended)

The interactive setup wizard will guide you through configuration:

```bash
# Navigate to the plugin directory
cd ~/.claude/plugins/cc-obsidian-mem/plugin

# Run the setup wizard
bun run setup
```

The wizard will ask for:
1. Your Obsidian vault path
2. The folder name for memory storage (default: `_claude-mem`)

### Option B: Manual Configuration

Create the config file manually at `~/.cc-obsidian-mem/config.json`:

```json
{
  "vault": {
    "path": "/path/to/your/obsidian/vault",
    "memFolder": "_claude-mem"
  }
}
```

**Path examples:**

| OS | Example Path |
|----|--------------|
| macOS | `/Users/yourname/Documents/MyVault` |
| Linux | `/home/yourname/Documents/MyVault` |
| Windows | `C:\\Users\\yourname\\Documents\\MyVault` |

> **Note for Windows:** Use double backslashes (`\\`) in the JSON file, or use forward slashes (`/`).

---

## Verifying Installation

After installation and configuration:

### 1. Restart Claude Code

```bash
# Exit Claude Code
exit

# Start it again
claude
```

### 2. Check Plugin List

```
/plugin list
```

You should see `cc-obsidian-mem` in the output.

### 3. Check Memory Status

```
/mem-status
```

This should show your vault path and configuration.

### 4. Check Your Vault

Open Obsidian and look for a `_claude-mem` folder. If it doesn't exist yet, it will be created when you first save something.

---

## Updating the Plugin

To update to the latest version:

```
/plugin update cc-obsidian-mem
```

Then restart Claude Code.

---

## Uninstalling

To remove the plugin:

```
/plugin uninstall cc-obsidian-mem
```

This removes the plugin but keeps your:
- Configuration file (`~/.cc-obsidian-mem/config.json`)
- Knowledge base in your Obsidian vault
- Session database (`~/.cc-obsidian-mem/sessions.db`)

To completely remove everything:

```bash
# Remove config and database
rm -rf ~/.cc-obsidian-mem

# Remove the memory folder from your vault (optional)
# Only do this if you want to delete all saved knowledge!
rm -rf /path/to/vault/_claude-mem
```

---

## Platform-Specific Notes

### macOS

No special considerations. Everything should work out of the box.

### Linux

Ensure Bun is in your PATH. If you installed Bun with the default installer, add to your `~/.bashrc` or `~/.zshrc`:

```bash
export BUN_INSTALL="$HOME/.bun"
export PATH="$BUN_INSTALL/bin:$PATH"
```

### Windows

1. **Use PowerShell** - The plugin works best with PowerShell, not Command Prompt

2. **Path format** - In `config.json`, you can use either:
   - Forward slashes: `"path": "C:/Users/yourname/Documents/MyVault"`
   - Double backslashes: `"path": "C:\\Users\\yourname\\Documents\\MyVault"`

3. **Long paths** - If your vault path is very long, you might need to enable long paths in Windows:
   - Open Registry Editor
   - Navigate to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem`
   - Set `LongPathsEnabled` to `1`

---

## Troubleshooting Installation

### "Plugin not found"

Make sure you've added the marketplace first:
```
/plugin marketplace add z-m-huang/cc-obsidian-mem
```

### "Bun not found"

Install Bun first:
```bash
# macOS/Linux
curl -fsSL https://bun.sh/install | bash

# Windows
powershell -c "irm bun.sh/install.ps1 | iex"
```

Then restart your terminal.

### "Cannot find vault"

Double-check the path in your config file. Make sure:
1. The path exists
2. You have read/write permissions
3. The path is absolute (not relative)

### "Permission denied"

On macOS/Linux:
```bash
chmod -R u+rw ~/.cc-obsidian-mem
chmod -R u+rw ~/.claude/plugins/cc-obsidian-mem
```

---

## Next Steps

- [[Configuration]] - Customize plugin settings
- [[Getting-Started]] - Start using the plugin
