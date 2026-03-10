# FreeCAD MCP Bridge

An [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) server that connects Claude Code (or any MCP client) to a running FreeCAD instance. It communicates with FreeCAD via a local socket, enabling AI-assisted 3D modeling.

## Features

- **Part operations** — create primitives (box, cylinder, sphere, etc.), boolean operations (fuse, cut, common), transforms (move, rotate, scale, mirror)
- **PartDesign operations** — parametric features: pad, revolution, fillet, chamfer, hole, mirror, loft, sweep
- **View control** — screenshots, view orientation, document management, object visibility, undo/redo
- **Execute Python** — run arbitrary Python code in the FreeCAD context
- **Interactive selection** — operations that require edge/face selection prompt the user in FreeCAD

## Prerequisites

- [FreeCAD 1.0+](https://www.freecad.org/) with the **AI Copilot workbench** running (provides the socket server on port 23456)
- Python 3.10+
- `mcp` Python package

## Installation

```bash
pip install mcp
```

## Configuration

Add to your MCP client config (e.g. `~/.mcp.json` for Claude Code):

```json
{
  "mcpServers": {
    "freecad": {
      "command": "python",
      "args": ["path/to/freecad_mcp_bridge.py"]
    }
  }
}
```

## How It Works

```
Claude Code  <--MCP/stdio-->  freecad_mcp_bridge.py  <--TCP:23456-->  FreeCAD (AI Copilot)
```

The bridge translates MCP tool calls into socket messages for FreeCAD's AI Copilot workbench. On Windows it connects via TCP port 23456; on macOS/Linux via Unix socket `/tmp/freecad_mcp.sock`.

## Tools

| Tool | Description |
|------|-------------|
| `check_freecad_connection` | Verify FreeCAD is running with AI Copilot |
| `test_echo` | Echo test for connectivity |
| `part_operations` | Primitives, booleans, and transforms (18 operations) |
| `partdesign_operations` | Parametric features: pad, fillet, chamfer, hole, etc. (13 operations) |
| `view_control` | Screenshots, views, document & object management (16 operations) |
| `execute_python` | Run arbitrary Python in FreeCAD context |
| `continue_selection` | Continue after interactive edge/face selection |

## License

MIT
