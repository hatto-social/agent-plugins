# agent-plugins

A plugin marketplace for AI coding agents. It ships one plugin, `hatto`.

## hatto

Agent skills for Hatto Social: build and check Anki-compatible decks with the hatto-card CLI. One plugin for Pi, Claude Code, Codex and Cursor.

```sh
/plugin marketplace add hatto-social/agent-plugins   # Claude Code
/plugin install hatto@agent-plugins

codex plugin marketplace add hatto-social/agent-plugins   # Codex
codex plugin add hatto@agent-plugins
```

| Skill | What it does |
|---|---|
| `hatto-card` | Make, extend, validate, export, or inspect a Hatto deck with the hatto-card CLI |

## Develop

The plugin is developed with [plugsmith](https://github.com/jaeyeol-yee/calliopi/tree/main/packages/plugsmith). The directory is its own marketplace for Claude Code (`.claude-plugin/marketplace.json`) and Codex (`.agents/plugins/marketplace.json`).

```bash
plugsmith lint                 # check every client's manifest and the skills
plugsmith install --yes        # install this working copy in Pi, Claude Code, Codex and Cursor
plugsmith reload               # after edits: copy again where a client copies, reload Pi
plugsmith status               # what each client has installed
plugsmith uninstall --yes      # put back what install replaced
```
