# Connect your AI app to the Builder

Your AI app can read and edit the design you have open in the Builder. You watch the changes appear, and you can undo each one.

## Before you start

1. Install Node.js 20 or newer.
2. In the Tastemaker folder, run `pnpm dev`.
3. Open http://localhost:5173/builder.html and keep that tab open. If you have several Builder tabs, changes go to the one you used last.

This works only on your own computer, with the dev server running. It does not work with the published website.

## The quick way

In the Builder, click an empty part of the canvas, then **Set up agents** at the bottom of the Design panel. Choose your app:

- **Claude Code and Codex**: press **Add it**, and the Builder runs the app's own command for you.
- **Cursor, VS Code and Kiro**: your browser asks to open the app, and the app asks before it adds anything.
- **Antigravity and other apps**: copy the ready-made text. It already has the right path in it.

## Add the design skill too (recommended)

There are two servers, and they work as a pair:

- `tastemaker-canvas` lets your AI app see and edit the open design.
- `siteshot-craft` gives it design references, 374 skills and a check of the design before it is built.

In the setup window, tick **Also add siteshot-craft to the steps below**, and the text you copy holds both. By hand it looks like this:

```json
{
  "mcpServers": {
    "tastemaker-canvas": {
      "command": "node",
      "args": ["C:/path/to/Tastemaker/server/canvas-mcp.mjs"]
    },
    "siteshot-craft": {
      "command": "node",
      "args": ["C:/path/to/AIsiteshot4agent/mcp-server/index.mjs"]
    }
  }
}
```

If you start Claude Code in the Tastemaker folder, it finds both by itself, as long as the AIsiteshot4agent folder is next to it.

## By hand

In the examples below, replace `C:/path/to/Tastemaker/server/canvas-mcp.mjs` with the real path on your computer. Use forward slashes, on Windows too. If a settings file already lists other servers, add only the `tastemaker-canvas` part next to them.

## Antigravity

1. In the agent panel, open the **…** menu, then **MCP Servers**, **Manage MCP Servers**, **View raw config**. This opens `~/.gemini/config/mcp_config.json`.
2. Add:

```json
{
  "mcpServers": {
    "tastemaker-canvas": {
      "command": "node",
      "args": ["C:/path/to/Tastemaker/server/canvas-mcp.mjs"]
    }
  }
}
```

3. Save, then refresh the list under Manage MCP Servers.

## Claude Code

Start `claude` in the Tastemaker folder and approve the `tastemaker-canvas` server when it asks. The project already contains the settings.

To use it from any folder, run:

```bash
claude mcp add --scope user tastemaker-canvas -- node "C:/path/to/Tastemaker/server/canvas-mcp.mjs"
```

Type `/mcp` in Claude Code to check the connection.

## Gemini CLI

```bash
gemini mcp add -s user tastemaker-canvas node "C:/path/to/Tastemaker/server/canvas-mcp.mjs"
```

Or add the same `mcpServers` block as for Antigravity to `~/.gemini/settings.json`. Check it with `gemini mcp list`.

## Codex

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.tastemaker-canvas]
command = "node"
args = ["C:/path/to/Tastemaker/server/canvas-mcp.mjs"]
```

Or run:

```bash
codex mcp add tastemaker-canvas -- node "C:/path/to/Tastemaker/server/canvas-mcp.mjs"
```

Type `/mcp` in Codex to check the connection.

## Cursor

Add the same `mcpServers` block as for Antigravity to `~/.cursor/mcp.json`. Then check in Cursor's MCP settings that `tastemaker-canvas` is on.

## VS Code

Press Ctrl+Shift+P (Cmd+Shift+P on a Mac), run **MCP: Open User Configuration** and add:

```json
{
  "servers": {
    "tastemaker-canvas": {
      "type": "stdio",
      "command": "node",
      "args": ["C:/path/to/Tastemaker/server/canvas-mcp.mjs"]
    }
  }
}
```

Check it with **MCP: List Servers**.

## Kiro

Add the same `mcpServers` block as for Antigravity to `~/.kiro/settings/mcp.json`.

## Claude Desktop

Open **Settings**, **Developer**, **Edit Config**. Add the same `mcpServers` block as for Antigravity, save, and start Claude Desktop again.

## OpenCode

```bash
opencode mcp add tastemaker-canvas --global -- node "C:/path/to/Tastemaker/server/canvas-mcp.mjs"
```

Check it with `opencode mcp list`.

## Other apps

Any app that can start a local (stdio) MCP server will work. The command is `node`, and its one argument is the path to `canvas-mcp.mjs`.

## Ollama, your own endpoint, or an API key

These are models, not apps, so there is nothing to connect here. Use the **Agent** panel inside the Builder instead. Open its **Models** tab and choose **Custom endpoint** for Ollama or any OpenAI-compatible address (for Ollama, `http://127.0.0.1:11434/v1`), or choose your provider and enter your key.

## Try it

Ask your AI app: "Look at my Tastemaker canvas and tell me what is on it." Then: "Add a pricing card next to it."

## If it does not work

- **"The dev server is not reachable"**: run `pnpm dev` in the Tastemaker folder.
- **"No Builder page is open"**: open http://localhost:5173/builder.html. If it is open, click the tab so the browser wakes it up.
- **The app does not list the tools**: check the path, then restart the app.
- **Your dev server uses another port**: set `TASTEMAKER_URL` in the server's `env` settings, for example `"env": {"TASTEMAKER_URL": "http://localhost:5180"}`.

Your AI app cannot save or open files, share the document, run plug-ins or change your preferences. You do that yourself. Your work is saved in the browser by itself, and **Recent** lists your designs.
