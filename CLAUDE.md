# Omi connection

- Omi's hosted MCP server is registered in `.mcp.json` as `omi` (`https://api.omi.me/v1/mcp`).
- No key is stored in this repo. In Claude Code cloud sessions the key comes from the
  environment's network secret for `api.omi.me`, which must hold an Omi **MCP key**
  (`omi_mcp_...`). The `Authorization` value in `.mcp.json` is a placeholder that the
  session proxy replaces.
- An MCP key only works on `/v1/mcp` routes. The `/v1/dev/...` routes need a separate
  Developer API key (`omi_dev_...`) and reject an MCP key as "malformed", so do not
  test the connection there.
- If the `omi` tools are not loaded in a session, the same server answers JSON-RPC over
  HTTPS: `POST https://api.omi.me/v1/mcp` with `tools/list` and `tools/call`.
