# Siperb MCP Server

MCP server that gives AI agents access to the [Siperb](https://www.siperb.com) SIP/VoIP platform API.

## Quick Start

Add to your Claude Code config (`.claude/settings.json` or project settings):

```json
{
  "mcpServers": {
    "siperb-api": {
      "command": "npx",
      "args": ["github:siperb/siperb-mcp"]
    }
  }
}
```

Or run directly:

```bash
npx github:siperb/siperb-mcp
```

## Tools

| Tool | Description |
|------|-------------|
| `list_endpoints` | Browse and search API endpoints by tag, path, or keyword |
| `get_endpoint_details` | Full documentation for a specific endpoint — parameters, request body, auth |
| `call_api` | Make a live API call (requires a session token or PAT) |

## Authentication

Most API calls require a **session token**:

1. Create a Personal Access Token (PAT) in the Siperb Admin Panel
2. Use `call_api` with `POST /Login` and your PAT to get a session token
3. Use the session token for all subsequent calls

## API Coverage

205 endpoints across 24 categories: Authentication, Users, Domain Users, Devices (incl. push registration), Connections, Address Book, Voicemail, Personal Access Tokens, oAuth/Cognito, Provisioning, Support Tickets, Messaging (sending SMS, MMS, Slack, Telegram, WhatsApp; Telegram/WhatsApp/Audio Call linking), Message Stream, Avatars, vCards, device/connection logs, Domain, Applications (white-label apps), Branding, Integration Pages, Mailers and Assets.

## Common errors

`call_api` adds a hint to 401/403 replies, because API Gateway's own replies look alike:
- `403 "Missing Authentication Token"` — the route or method doesn't exist (paths are case-sensitive; user routes start with `/Users/{uID}/`). Not an auth problem.
- `401` / `403 "...explicit deny..."` — the session token wasn't accepted, or the route is internal to Siperb (e.g. `/Domain/...`).
- `403 "User not allowed."` — `{uID}` must be your own UserId; use `/Users/{uID}/DomainUsers/{id}/...` for users you manage.

Full API documentation:
- **Interactive:** [api.siperb.com](https://api.siperb.com) (Swagger UI)
- **Postman:** [postman.com/siperb](https://www.postman.com/siperb/siperb-api/)

## License

MIT
