# claude-config-starter

A ready-to-use [Claude Code](https://claude.com/claude-code) configuration: skills, agents, slash commands, hooks, plugin marketplaces, and settings. Clone it as your `~/.claude` and go.

## Quickstart

**Back up anything you already have**, then clone this repo directly into `~/.claude`:

```bash
# macOS / Linux
mv ~/.claude ~/.claude.bak 2>/dev/null   # only if you already have one
git clone https://github.com/Yazeed-Alotaibi/claude-config-starter.git ~/.claude

# Windows (PowerShell)
if (Test-Path "$env:USERPROFILE\.claude") { Rename-Item "$env:USERPROFILE\.claude" ".claude.bak" }
git clone https://github.com/Yazeed-Alotaibi/claude-config-starter.git "$env:USERPROFILE\.claude"
```

Then just run `claude` — plugins and skills load automatically from `settings.json`.

If you'd rather merge this into an existing `~/.claude` instead of replacing it, clone it elsewhere and copy over the pieces you want (`skills/`, `agents/`, `commands/`, `hooks/`, `settings.json`).

## What's in here

| Path | Purpose |
|---|---|
| `settings.json` | Plugin marketplaces, enabled plugins, hooks, permissions, model default |
| `skills/` | ~80 packaged skills (reviews, workflows, language/stack specialists) |
| `agents/`, `.agents/` | Custom subagents |
| `commands/` | Custom slash commands |
| `hooks/` | Hook scripts |
| `rules/` | Shared rules referenced by skills/agents |
| `mcp-configs/mcp-servers.json` | Template MCP server list — **fill in your own API keys/tokens**, this repo never contains real credentials |
| `coralline/` | Custom statusline (PowerShell) + themes |
| `CLAUDE.md`, `AGENTS.md` | Global instructions loaded into every session |
| `the-security-guide.md` | Security review reference |

## Platform notes

- **Statusline** (`statusLine` / `subagentStatusLine` in `settings.json`) runs a Windows PowerShell script (`coralline/statusline.ps1`). On macOS/Linux, either delete those two keys from `settings.json` or point `command` at a shell script instead — there's a Bash reference implementation in `statusline-command.sh`.
- **Hooks**: the ones left in `settings.json` (`Notification`, `SessionEnd`, `Stop`, `StopFailure`, `UserPromptSubmit`) call an optional third-party CLI called `paseo`. They're self-guarded (`if [ -n "$PASEO_TERMINAL_ID" ]`) and are silent no-ops if you don't have it installed — safe to leave as-is or delete the `hooks` block entirely if you don't want them.
- **MCP servers**: `mcp-configs/mcp-servers.json` is a template, not auto-loaded. Merge the servers you want into `~/.claude/settings.json` or your project `.mcp.json`, and fill in real values for every `YOUR_..._HERE` placeholder before use.
- **Model default**: `settings.json` sets `"model": "opus[1m]"` — change it in `/config` or the file directly if you want a different default.

## Config sync workflow (optional)

`CLAUDE.md` includes a "claude pull" / "claude push" convention for keeping `~/.claude` synced with its own git remote across your machines. After cloning, update the repo URL referenced in `CLAUDE.md`'s "Claude Config Sync" section to point at *your* fork so those commands push to your own repo, not this one.

---

Everything below this line is the original plugin-authoring note that shipped with the vendored ECC plugin bundled in this config.

### Plugin Manifest Gotchas

If you plan to edit `.claude-plugin/plugin.json`, be aware that the Claude plugin validator enforces several **undocumented but strict constraints** that can cause installs to fail with vague errors (for example, `agents: Invalid input`). In particular, component fields must be arrays, `agents` is not a supported manifest field and must not be included in plugin.json, and a `version` field is required for reliable validation and installation.

These constraints are not obvious from public examples and have caused repeated installation failures in the past. They are documented in detail in `PLUGIN_SCHEMA_NOTES.md`, which should be reviewed before making any changes to the plugin manifest.

### Custom Endpoints and Gateways

ECC does not override Claude Code transport settings. If Claude Code is configured to run through an official LLM gateway or a compatible custom endpoint, the plugin continues to work because hooks, skills, and any retained legacy command shims execute locally after the CLI starts successfully.

Use Claude Code's own environment/configuration for transport selection, for example:

```bash
export ANTHROPIC_BASE_URL=https://your-gateway.example.com
export ANTHROPIC_AUTH_TOKEN=your-token
claude
```
