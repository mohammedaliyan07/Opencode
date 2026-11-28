# OpenCode Configuration

This directory contains the OpenCode configuration settings and credentials.

## Repository Structure

| File | Purpose |
|---|---|
| `opencode.json` | MCP server configuration — where plugins/integrations are registered |
| `service.json` | Service credentials (currently stores a GitHub PAT) |
| `AGENTS.md` | Agent guidance — conventions and instructions for working with this config |
| `github-output.txt` | Output from GitHub MCP server operations |
| `github-error.txt` | Error logs from GitHub MCP server operations |

## MCP Server Configuration

The `opencode.json` file configures two MCP servers:

### Browse Server
- **Name**: `browse`
- **Type**: local
- **Command**: `C:\Users\aliya\.local\bin\browse.exe mcp`
- **Pooling**: Enabled
- **Environment**: `OPENCODE_BROWSER_RUNTIME=auto-update`

### GitHub Server
- **Name**: `github`
- **Type**: local
- **Command**: `C:\Users\aliya\.local\bin\github-mcp.exe mcp`
- **Pooling**: Enabled
- **Environment variables**:
  - `GITHUB_PERSONAL_TOKEN` — GitHub Personal Access Token for authentication
  - `OPENCODE_GITHUB_LOG_LEVEL` — log level setting (set to `"info"`)

## Credentials

The `service.json` file contains sensitive credentials:
- **GitHub PAT**: stored securely (do not commit to version control)

**Important**: If sharing this configuration, rotate the GitHub PAT immediately.

## Setup & Usage

1. Ensure the MCP server executables exist at the specified paths
2. Set required environment variables as documented in `opencode.json`
3. Do not share `service.json` containing credentials
4. Refer to `AGENTS.md` for agent-specific conventions and guidance

## Notes

- The GitHub MCP server is currently not functional — the executable may be missing
- The `browse` server is always present and functional
- Connection pooling is enabled for both servers to share MCP connections