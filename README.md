# OpenCode Test Repository

A throwaway repository for testing the GitHub MCP integration in OpenCode.

## Status

The GitHub MCP server is connected and working. It runs as a **remote** server at
`https://api.githubcopilot.com/mcp/` and authenticates with OAuth through a
pre-registered GitHub OAuth App (GitHub's endpoint does not support dynamic
client registration).

## Configuration

The local `opencode.json` registers the server like this:

```json
{
  "mcp": {
    "servers": {
      "github": {
        "type": "remote",
        "url": "https://api.githubcopilot.com/mcp/",
        "oauth": {
          "client_id": "<oauth-app-client-id>",
          "client_secret": "{env:GITHUB_MCP_CLIENT_SECRET}",
          "redirect_uri": "http://127.0.0.1:19877/callback"
        }
      }
    }
  }
}
```

The OAuth App's **Authorization callback URL** must match `redirect_uri` exactly.

## Notes

- This repository exists for testing only; nothing here is production code.
- Never commit the OAuth client secret. Use `{env:NAME}` substitution so the
  value stays out of the file.
- Tools are used through OpenCode's Code Mode, e.g. `tools.github.get_me()`.
