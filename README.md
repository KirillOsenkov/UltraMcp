# Ultra MCP (obsolete, use the Ultra repo)

> [!WARNING]
> **UltraMcp is obsolete.** The MCP server is now included in the [Ultra](https://github.com/xoofx/ultra) profiler as the `ultra mcp` command. It has every tool of UltraMcp, plus tools that capture profiles, and fixes are made there. This repository is no longer maintained.
>
> To switch:
>
> ```
> dotnet tool uninstall -g ultramcp
> dotnet tool update -g Ultra
> ```
>
> Then register `ultra mcp` in your MCP client in place of `ultramcp`:
>
> ```json
> { "servers": { "ultra": { "type": "stdio", "command": "ultra", "args": ["mcp"] } } }
> ```

An MCP server for the Ultra Profiler/Firefox .json trace format.

See the Ultra profiler project here:

https://github.com/xoofx/ultra

```
dotnet tool update -g ultramcp
```

Configure your MCP-aware client to launch it. For VS Code, add to .vscode/mcp.json:

```json
{
  "servers": {
    "ultramcp": {
      "type": "stdio",
      "command": "ultramcp"
    }
  }
}
```
