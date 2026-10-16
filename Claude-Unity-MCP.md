# Claude and the Unity MCP

The project includes **MCP for Unity** (CoplayDev, v10.3.0), so Claude (Claude Code / the Claude desktop app) can work inside the open editor: inspect and edit scenes, run menu items, enter Play mode, read the console, run C# in the editor and take screenshots.

## What's in the repo
| File | Purpose |
|---|---|
| `Packages/manifest.json` | `com.coplaydev.unity-mcp` pinned to `#v10.3.0` (Unity side) |
| `.mcp.json` (project root) | Tells Claude to start the server: `uvx --from mcpforunityserver==10.3.0 mcp-for-unity --transport stdio` |

## Setup (once per machine)
1. Install **uv**: `winget install --id=astral-sh.uv` (or see the uv docs). Check that `uvx --version` works in a new terminal.
2. Open the project in Unity 2022.3.62f1; the package installs automatically.
3. In Unity: **Window → MCP for Unity → Transport: Stdio → Start Session**. The transport setting is per machine; it defaults to HTTP.
4. Start a Claude session in the project folder and **approve the `unityMCP` server** when asked.

## Tips
- If Claude reports *"No Unity Editor instances found"*, the session in Unity isn't running: click **Start Session** again (needed after every Unity restart).
- Claude can run the [[Editor Tools|Editor-Tools]] menus directly (for example regenerating The Descent).
- Screenshots taken through the MCP land in `Assets/Screenshots/`. Delete them; don't commit them.
- Avoid MCP screenshots *while a scene is loading* in Play mode: they trigger a script reload that resets static data mid-play (a test artifact, not a game bug).
