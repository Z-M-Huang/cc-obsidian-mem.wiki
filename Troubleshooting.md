# Troubleshooting

Solutions to common problems with cc-obsidian-mem.

---

## Installation Issues

### "Plugin not found" when installing

**Problem:** `/plugin install cc-obsidian-mem` says the plugin wasn't found.

**Solution:** Add the marketplace first:
```
/plugin marketplace add z-m-huang/cc-obsidian-mem
/plugin install cc-obsidian-mem
```

---

### "Bun not found" error

**Problem:** Setup fails because Bun isn't installed.

**Solution:** Install Bun:

**macOS/Linux:**
```bash
curl -fsSL https://bun.sh/install | bash
```

**Windows:**
```powershell
powershell -c "irm bun.sh/install.ps1 | iex"
```

After installing, **restart your terminal** before running setup again.

---

### "Cannot find config file"

**Problem:** Plugin complains about missing configuration.

**Solution:** Run the setup wizard:
```bash
cd ~/.claude/plugins/cc-obsidian-mem/plugin
bun run setup
```

Or create the config manually at `~/.cc-obsidian-mem/config.json`:
```json
{
  "vault": {
    "path": "/path/to/your/obsidian/vault"
  }
}
```

---

### "Permission denied" on macOS/Linux

**Problem:** Can't write to plugin or config directories.

**Solution:**
```bash
chmod -R u+rw ~/.cc-obsidian-mem
chmod -R u+rw ~/.claude/plugins/cc-obsidian-mem
```

---

### Claude freezes on startup

**Problem:** Claude Code hangs before showing the input prompt when the plugin is enabled.

**This is fixed in v1.0.6.** Update the plugin:
```
/plugin update cc-obsidian-mem
```

If updating doesn't help, reinstall:
```
/plugin uninstall cc-obsidian-mem
/plugin install cc-obsidian-mem
```

---

### Claude freezes with `--continue`

**Problem:** `claude --continue` hangs before showing the input prompt.

**This is a Claude Code bug**, not caused by cc-obsidian-mem. The freeze occurs even with the plugin uninstalled. It is a race condition in Claude Code's `--continue` startup path where the REPL input never mounts.

**Workaround:** Use `claude` (fresh start) instead of `claude --continue`.

**Tracking:** Report or upvote this issue at [Claude Code GitHub Issues](https://github.com/anthropics/claude-code/issues).

---

## Plugin Not Working

### Plugin doesn't appear in `/plugin list`

**Possible causes:**

1. **Plugin not installed** - Run `/plugin install cc-obsidian-mem`
2. **Claude Code not restarted** - Exit and restart Claude Code
3. **Installation failed** - Check for error messages during install

**Debugging:**
```bash
# Check if plugin files exist
ls ~/.claude/plugins/cc-obsidian-mem
```

---

### Memory tools not available

**Problem:** Claude says it doesn't have memory tools.

**Solutions:**

1. **Restart Claude Code** - Tools load at startup
2. **Check MCP config** - Look at `~/.claude/plugins/cc-obsidian-mem/plugin/.mcp.json`
3. **Enable verbose logging** and check logs for errors

---

### Nothing being captured

**Problem:** Using Claude Code but nothing appears in vault.

**Checklist:**

1. ✓ Config file exists at `~/.cc-obsidian-mem/config.json`
2. ✓ Vault path in config is correct and writable
3. ✓ You've used `/compact` or ended a session (knowledge is extracted then)
4. ✓ Capture settings are enabled in config

**Quick test:**
```
/mem-save decision: Test note to verify saving works
```

Then check your vault for the new note.

---

## Knowledge Extraction Issues

### AI summaries not working

**Problem:** Sessions end but no knowledge is extracted.

**Solutions:**

1. **Check summarization is enabled:**
   ```json
   "summarization": {
     "enabled": true
   }
   ```

2. **Verify Claude CLI works:**
   ```bash
   claude --version
   ```

3. **Check timeout isn't too short:**
   ```json
   "summarization": {
     "timeout": 180000
   }
   ```

4. **Enable verbose logging** and check for errors:
   ```json
   "logging": {
     "verbose": true
   }
   ```

---

### "Claude CLI returning conversational responses"

**Problem:** Instead of extracting knowledge, Claude responds conversationally.

**This is a known issue** that has been fixed in v1.0.0. Make sure you're running the latest version:
```
/plugin update cc-obsidian-mem
```

---

## Search Issues

### Search returns no results

**Possible causes:**

1. **No knowledge saved yet** - Use `/mem-save` to add something
2. **Wrong project** - Search defaults to current project
3. **Typo in query** - Try broader search terms

**Try:**
```
/mem-search *
```
This searches for everything.

---

### Search is slow

**Solutions:**

1. **Check JSON indexes exist** - Look for `_index.json` files in project folders
2. **Rebuild indexes** - Delete `_index.json` files; they'll regenerate
3. **Reduce vault size** - Archive old projects you're not using

---

## Canvas Issues

### Canvases not generating

**Problem:** No canvas files appear in the vault.

**Solutions:**

1. **Enable canvas generation:**
   ```json
   "canvas": {
     "enabled": true,
     "autoGenerate": true
   }
   ```

2. **Manually trigger:**
   Ask Claude: "Generate canvases for this project"

3. **Check for errors** in verbose logs

---

### Canvas shows in wrong location

**Problem:** Canvas nodes are overlapping or positioned badly.

**Solution:** Delete the canvas and regenerate:
1. Delete the `.canvas` file from your vault
2. Ask Claude to regenerate canvases
3. Or set `"updateStrategy": "always"` to overwrite

---

## Database Issues

### "Database locked" error

**Problem:** Multiple processes trying to access the database.

**Solution:**
1. Exit all Claude Code sessions
2. Wait a few seconds
3. Start a new session

If persistent:
```bash
# Remove the lock file (if it exists)
rm ~/.cc-obsidian-mem/sessions.db-lock
```

---

### "Database corrupted" or schema errors

**Problem:** Database is in a bad state.

**Solution:** Delete and recreate:
```bash
rm ~/.cc-obsidian-mem/sessions.db
```

The database will be recreated on next session. Note: This only affects session data, not your saved knowledge (that's in the vault).

---

## Windows-Specific Issues

### Paths not working

**Problem:** Plugin can't find vault or config.

**Solutions:**

1. **Use forward slashes** in config:
   ```json
   "vault": {
     "path": "C:/Users/yourname/Documents/MyVault"
   }
   ```

2. **Or use double backslashes:**
   ```json
   "vault": {
     "path": "C:\\Users\\yourname\\Documents\\MyVault"
   }
   ```

---

### Command popup windows

**Problem:** Brief command windows flash on screen.

**This is fixed in v1.0.0.** Update the plugin:
```
/plugin update cc-obsidian-mem
```

---

### Long path issues

**Problem:** Errors about paths being too long.

**Solution:** Enable long paths in Windows:
1. Open Registry Editor (`regedit`)
2. Navigate to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem`
3. Set `LongPathsEnabled` to `1`
4. Restart Windows

---

## Getting Help

### Enable Verbose Logging

Add to your config:
```json
"logging": {
  "verbose": true
}
```

Then view logs:
```bash
# macOS/Linux
tail -f /tmp/cc-obsidian-mem-*.log

# Windows (PowerShell)
Get-Content $env:TEMP\cc-obsidian-mem-*.log -Wait
```

### Collect Information for Bug Reports

When reporting issues, include:

1. **Operating system** and version
2. **Claude Code version:** `claude --version`
3. **Plugin version:** Check `~/.claude/plugins/cc-obsidian-mem/plugin/package.json`
4. **Relevant log excerpts** (with verbose logging enabled)
5. **Steps to reproduce** the issue

### Where to Get Help

- **GitHub Issues:** [Report bugs](https://github.com/Z-M-Huang/cc-obsidian-mem/issues)
- **GitHub Discussions:** [Ask questions](https://github.com/Z-M-Huang/cc-obsidian-mem/discussions)

---

## Related Pages

- [[FAQ]] - Frequently asked questions
- [[Configuration]] - All configuration options
- [[Installation]] - Setup instructions
