# claude-skills

Personal Claude Code skills, packaged as a plugin marketplace. Skills are grouped into plugins by area, and each plugin is installed separately.

## Plugins

| Plugin | Skills | What it does |
|---|---|---|
| `obsidian` | `/obsidian:save`, `/obsidian:recall` | Saves a conversation to the Obsidian vault at `~/Obsidian/ClaudeVault` as a session note plus linked topic notes, and looks things up in it later. |

## Layout

```
.claude-plugin/marketplace.json     lists every plugin in this repo
plugins/<plugin>/
  .claude-plugin/plugin.json        the plugin's name, version, description
  skills/<skill>/SKILL.md           one folder per skill
```

A skill's command is `/<plugin>:<skill>`, taken from the folder names.

## Install

```sh
claude plugin marketplace add ~/code/claude-skills
claude plugin install obsidian@claude-skills
```

On another machine, add the marketplace from its Git remote instead of the local path.

## Changing a skill

Installed plugins are copies, so an edit here does nothing until the plugin is updated:

1. Edit the skill and bump `version` in the plugin's `plugin.json`.
2. Run `claude plugin validate .` from the repo root.
3. Run `claude plugin marketplace update claude-skills`, then `claude plugin update obsidian@claude-skills`.
4. Restart Claude Code.

## Adding a plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` and `plugins/<name>/skills/<skill>/SKILL.md`.
2. Add an entry for it to `.claude-plugin/marketplace.json`.
3. Validate, update the marketplace, and `claude plugin install <name>@claude-skills`.
