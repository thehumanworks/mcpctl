# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development

```bash
# Install dependencies (requires Python 3.12+)
uv pip install -e .

# Install with semantic search support
uv pip install -e ".[semantic]"

# Run CLI
mcpctl --help

# Run tests
pytest

# Run single test file
pytest tests/test_registry.py

# Run single test
pytest tests/test_registry.py::test_memory_registry_roundtrip -v
```

## Architecture

**mcpctl** is a CLI for managing and interacting with MCP (Model Context Protocol) servers. Built on Typer (CLI) + FastMCP (client) + py-key-value-aio (storage).

### Core Modules (`src/mcpctl/`)

- **cli.py** - Typer application with all commands. Entry point via `mcpctl = "mcpctl.cli:app"`. Houses argument parsing logic (`parse_arg`, `parse_arg_value`) with smart type coercion (`:=` for explicit JSON, `=` for auto-detect).

- **registry.py** - Server configuration storage. `Registry` class wraps an `AsyncKeyValue` store (memory, disk, or Redis based on env vars). Maintains key index at `__registry_keys__`.

- **server.py** - MCP client factory and operations. `_make_client()` creates `Client` instances with appropriate transport (HTTP/stdio) and auth (OAuth/Bearer). `_run_with_client()` provides retry logic with token clearing on 401 errors.

- **discover.py** - Cross-server tool discovery. Iterates all registered servers, returns unique tool names.

- **utils.py** - `call_tool_result_to_dict()` converts MCP `CallToolResult` to JSON-serializable dict.

### Storage Configuration

Registry backend selected via environment variables:
- `MCPCTL_REGISTRY_DISK_PATH` - Use disk store at path
- `MCPCTL_REGISTRY_REDIS_URL` - Use Redis (supports `rediss://` for SSL)
- Default: in-memory (non-persistent)

### Transport Types

- **http** - Uses `StreamableHttpTransport`. Supports OAuth (`oauth: true`) or Bearer auth (`bearer_env` points to env var with token).
- **stdio** - Uses `StdioTransport`. Command string with spaces auto-splits via `shlex`.

### Argument Parsing

The CLI uses a two-mode arg system for `--arg`:
- `key=value` - Auto-detects type (int, float, bool, null, string). Leading zeros preserved as strings.
- `key:=json` - Explicit JSON parsing for objects/arrays or forcing types.

## Key Patterns

- All async MCP operations wrapped with `asyncio.run()` in CLI commands
- OAuth tokens persisted to registry store for session survival
- Test markers: `@pytest.mark.anyio` for async tests
