# GodotMCP

MCP server (Node/TypeScript, stdio) + C# EditorPlugin that lets AI agents control the Godot 4.6+ .NET editor over WebSocket (`localhost:6550`).
Public repo (MIT). Never commit private data: no IPs, hostnames, tokens, paths from private projects.

## Layout

```
mcp-server/        TypeScript MCP server
  src/server.ts    registerGodotTool(name, description, category, command, zodSchema)
  src/tools/*.ts   one file per category: project scene node script editor input runtime
  src/godot-connection.ts   WebSocket client, reconnect, timeout
godot-mcp/         C# EditorPlugin, copied into a game's addons/godot-mcp/
  MCPPlugin.cs     registers handlers per category
  CommandRouter.cs, WebSocketServer.cs
  Handlers/*Handler.cs   `Handle(command, parms)` switch per category
```

## Commands

```sh
cd mcp-server && npm install && npm run build   # tsc → build/index.js
```

- C# plugin has no own `.csproj`. It compiles inside the host Godot .NET project. Test by copying `godot-mcp/` into a project's `addons/` and enabling it.
- No automated tests.

## Adding a tool

1. `mcp-server/src/tools/<category>.ts`: `registerGodotTool("<category>_<name>", …, "<category>", "<command>", { zod params })`.
2. `godot-mcp/Handlers/<Category>Handler.cs`: add `"<command>" => Method(parms)` case. Return `Success(...)` / `Error(...)`.
3. Add row to tool table in `README.md`.

## Conventions

- C# files wrapped in `#if TOOLS`. Namespace `GodotMCP` / `GodotMCP.Handlers`.
- Scene edits through `GetUndoRedo()` where the editor supports undo.
- Env: `GODOT_MCP_PORT` (default 6550), `GODOT_MCP_TIMEOUT` ms (default 15000).
- English code, docs, commits. Commit subject: imperative ("Fix …", "Implement …").

## Pitfalls

- Game window capture and input use `user32.dll` (`Win32Helper.cs`, `InputHandler.cs`): Windows only.
- README says 45 tools; `src/tools/` registers 49. Keep README in sync when adding tools.
