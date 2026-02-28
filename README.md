# Claude Desktop Project Knowledge Management

> **ARCHIVED** -- This project is no longer maintained. It was an early prototype (April--June 2025) for managing Claude Desktop project knowledge via MCP servers. The approaches used here (direct SQLite access, browser automation against Claude's web UI) have been superseded by official tooling such as Claude Code's native context management (`CLAUDE.md`, memory hooks, project context). The code remains available for reference and learning purposes.

---

## What This Was

Two MCP (Model Context Protocol) servers for Claude Desktop:

1. **Local Knowledge Server** (`mcp-project-knowledge-server.py`) -- Stored project knowledge directly in Claude Desktop's SQLite database. 7 tools for adding, searching, and managing knowledge entries.

2. **Web Project Manager** (`mcp-web-project-manager.py`) -- Used Playwright browser automation to discover Claude projects and add knowledge via the web UI. 5 tools for project discovery and management.

## Why It's Archived

| Reason | Detail |
|--------|--------|
| **Fragile foundation** | Direct writes to Claude Desktop's undocumented SQLite schema; any DB change breaks it |
| **Browser automation brittleness** | Playwright selectors depend on Claude's web UI structure, which changes frequently |
| **macOS-only** | Database paths hardcoded to `~/Library/Application Support/Claude/` |
| **Superseded** | Claude Code now provides native context management via `CLAUDE.md`, hooks, and MCP |
| **No official API** | The planned Anthropic API integration (marked as TODO) was never implemented |

## Project Structure

```
claude-memory-context/
├── mcp-project-knowledge-server.py    # Local storage MCP server
├── mcp-web-project-manager.py         # Web automation MCP server
├── test_mcp_server.py                 # Test suite
├── requirements.txt                   # Python deps (mcp, pydantic, playwright)
├── package.json                       # Legacy Node.js config (unused)
├── CLAUDE.md                          # Project instructions
└── docs/
    ├── claude-project-template.md     # Template documentation
    ├── database-schema.md             # SQLite schema docs
    └── autonomous-decision-making.md  # Technical deep-dive
```

## Tech Stack (for reference)

- Python 3.10+, MCP SDK 1.0+, Pydantic v2, Playwright 1.40+
- SQLite (Claude Desktop's native DB)
- stdio-based MCP transport

## History

- **April 2025** -- Initial Node.js CLI prototype
- **June 2025** -- Rewrite as Python MCP servers with browser automation
- **February 2026** -- Archived