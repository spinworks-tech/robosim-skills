# RoboSim skills

The `robosim-studio` skill teaches an AI agent how to work in [RoboSim Studio](https://robosim-studio.spinworks.tech) through its MCP server: build and publish environments, make tasks, add and clone robots, and use the rest of the Studio.

## 1. Connect the MCP server

Make a token in the Studio under [Account > Access tokens](https://robosim-studio.spinworks.tech/studio/account/ai-keys). A read token can only look; a write token can also change things. In Claude Code:

```bash
claude mcp add --transport http robosim https://robosim-mcp.spinworks.tech/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

In another app, add an HTTP MCP server with the same address and header.

## 2. Install the skill

Claude Code:

```bash
claude plugin marketplace add spinworks-tech/robosim-skills && claude plugin install robosim-studio@robosim
```

Codex, Cursor and other agents:

```bash
npx skills add spinworks-tech/robosim-skills --global
```

Or download [robosim-studio.zip](https://github.com/spinworks-tech/robosim-skills/releases/latest/download/robosim-studio.zip) and add it in your app's settings.

## Update

```bash
claude plugin marketplace update robosim && claude plugin update robosim-studio@robosim
```
