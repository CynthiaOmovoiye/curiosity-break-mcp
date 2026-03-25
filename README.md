# Curiosity Break MCP

Small [MCP](https://modelcontextprotocol.io) server: **XKCD** metadata + **random advice**. No API keys.

| Tool | Purpose |
|------|---------|
| `xkcd_latest` | Latest comic title, alt text, image URL |
| `xkcd_by_number` | Same for a given comic # |
| `random_advice` | Random line from Advice Slip API |

## Local setup

```bash
uv sync
uv run python demo_client.py          # test stdio MCP
uv run python server.py --streamable-http   # then open http://127.0.0.1:8000/
```

- **Browser (humans):** `http://localhost:8000/`
- **MCP clients (Cursor, etc.):** `http://localhost:8000/mcp` (Streamable HTTP)

### Ports & hosting env

| Variable | Meaning |
|----------|---------|
| `FASTMCP_HOST` | Bind address (use `0.0.0.0` on Render) |
| `FASTMCP_PORT` | Port (optional if `PORT` is set) |
| `PORT` | Used automatically (Render sets this) |

## Deploy on Render

1. Push this repo to GitHub.
2. In [Render](https://render.com): **New → Blueprint** → connect the repo (uses `render.yaml`), **or** **New Web Service**:
   - **Build:** `pip install -r requirements.txt`
   - **Start:** `FASTMCP_HOST=0.0.0.0 python server.py --streamable-http`
   - Runtime **Python 3.12+**

3. After deploy:
   - Dashboard: `https://<your-service>.onrender.com/`
   - Cursor `mcp.json`: `"url": "https://<your-service>.onrender.com/mcp"`

**Security:** This service has **no authentication**. Anyone with the URL can call tools. Fine for a demo; add auth/proxy for anything sensitive.

**Free tier:** Render may spin the service down when idle; first request can be slow.

## Cursor (stdio, local)

```json
{
  "mcpServers": {
    "curiosity-break": {
      "command": "uv",
      "args": ["run", "--directory", "/ABSOLUTE/PATH/TO/curiosity-break-mcp", "python", "server.py"]
    }
  }
}
```

## Credits

- [Advice Slip API](https://api.adviceslip.com/)
- [XKCD JSON](https://xkcd.com/json.html)
