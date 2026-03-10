# DirectComms Tooling Strategy
## .NET 10 + Godot 4.6 + MCP-Native AI Development Environment

---

## 1. Compatibility Matrix

| Feature                  | Serena (oraios/serena)       | GoPeak Godot MCP              | Godot MCP Docs                 | SciSharp .NET MCPs          |
|--------------------------|------------------------------|--------------------------------|---------------------------------|-----------------------------|
| **Code Editing**         | Primary (symbol-level LSP)   | Script create/modify (GDScript)| None                            | Does not exist              |
| **Code Navigation**      | Primary (find_symbol, refs)  | Partial (LSP diagnostics)      | None                            | N/A                         |
| **Documentation**        | None                         | None                           | Primary (full Godot 4.x docs)  | N/A                         |
| **Runtime Debugging**    | None                         | Primary (DAP + live inspect)   | None                            | N/A                         |
| **Scene Management**     | None                         | Primary (110+ tools)           | None                            | N/A                         |
| **DB Inspection**        | None                         | None                           | None                            | N/A                         |
| **LSP Integration**      | Primary (30+ languages, C#)  | GDScript LSP only (port 6005)  | None                            | N/A                         |
| **MCP Native**           | Yes (stdio)                  | Yes (stdio + HTTP/WS)          | Yes (stdio via Docker)          | N/A                         |
| **C# Support**           | Yes (via OmniSharp/Roslyn)   | No (GDScript only)             | C# tutorials in docs            | N/A                         |
| **Godot 4.6 Compatible** | N/A (language-agnostic)      | Yes (4.x, version-gated)       | Yes (4.x)                       | N/A                         |

### Key Finding: SciSharp MCP Does Not Exist

No public MCP servers exist in the SciSharp ecosystem. For DB inspection, use:
- **EF Core CLI** (`dotnet ef`) for migrations and schema inspection
- **SQLite MCP** or **PostgreSQL MCP** servers (community) for direct DB access
- Serena's symbol navigation covers C# data model inspection

---

## 2. Conflict Resolution & Single Source of Truth

### Intersection Points

| Concern               | Conflict                                      | Resolution                                    |
|------------------------|-----------------------------------------------|-----------------------------------------------|
| **C# Code Editing**    | Serena LSP vs manual file edits               | Serena is SSOT for all C# symbol operations   |
| **GDScript Editing**   | Serena LSP vs GoPeak script tools             | GoPeak is SSOT for GDScript (has LSP+context) |
| **GDScript LSP**       | Serena can run GDScript LSP; GoPeak has built-in | Disable GDScript in Serena; use GoPeak's LSP |
| **File Operations**    | Serena file tools vs GoPeak script creation   | Serena for .cs files; GoPeak for .gd/.tscn    |
| **Documentation**      | GoPeak has no docs; Godot MCP Docs is dedicated | Godot MCP Docs is SSOT for all Godot reference |

### SSOT Hierarchy

```
Layer 1 (Code Intelligence):  Serena         → C#, .NET, project-wide symbol ops
Layer 2 (Game Engine):        GoPeak         → GDScript, scenes, runtime, DAP
Layer 3 (Reference):          Godot MCP Docs → Documentation lookups
```

### Disable Flags

In Serena's project config, exclude Godot-managed files:
```yaml
# serena-config.yaml
exclude_patterns:
  - "**/*.gd"
  - "**/*.tscn"
  - "**/*.tres"
  - "**/*.import"
  - ".godot/**"
```

In GoPeak, use compact profile to avoid tool bloat:
```
GOPEAK_TOOL_PROFILE=compact   # 33 core tools, rest on-demand
```

---

## 3. Recommended Tools (Final Selection)

| Tool              | Purpose                        | Install Method | Status        |
|-------------------|--------------------------------|----------------|---------------|
| **Serena**        | C#/.NET LSP code intelligence  | uvx (Python)   | Active (21k+) |
| **GoPeak**        | Godot runtime + GDScript LSP   | npx (Node.js)  | Active (47)   |
| **Godot MCP Docs**| Godot documentation access     | Docker         | Active (46)   |

### Not Recommended

| Tool                    | Reason                                                    |
|-------------------------|-----------------------------------------------------------|
| SciSharp .NET MCPs      | Does not exist as public MCP servers                      |
| Coding-Solo/godot-mcp   | No network bridge, no LSP/DAP, less capable than GoPeak   |
| mcp_godot_rag           | RAG-based docs (heavier); godot-mcp-docs is simpler       |

---

## 4. Port Allocation

| Service              | Port  | Owner    |
|----------------------|-------|----------|
| GoPeak Bridge/Viz    | 6505  | GoPeak   |
| GDScript LSP         | 6005  | GoPeak   |
| DAP Debugger         | 6006  | GoPeak   |
| Runtime Command Socket | 7777 | GoPeak  |
| DirectComms Server   | 9900  | App      |

> **Note**: No tool uses port 9900 by default. This port is reserved for the
> DirectComms application UDP bridge. There are no conflicts.

---

## 5. Performance Considerations

- **Serena**: Symbol-level retrieval avoids reading entire files → minimal token overhead
- **GoPeak**: Compact profile exposes 33 tools; remaining 78 activate on-demand → prevents context bloat
- **Godot MCP Docs**: Docker container with pre-indexed docs → no runtime indexing cost
- **LSP Indexing**: Serena uses the project's existing LSP server (OmniSharp for C#) — no duplicate indexing
- **.NET 10 build**: See Directory.Build.props for AOT-ready, trimming-enabled config

---

*Document Version: 1.0 | Target: .NET 10 (C# 14) + Godot 4.6 Stable*
