# Connect Cline to HeroesPrint

Use this guide for a hosted MCP connection. Ask the user before changing their client configuration. Setup ends at tool discovery.

1. Open Cline's MCP server settings and choose its configuration editor. Inspect the existing `mcpServers` object.
2. Merge only the `heroesprint` entry below. Keep unrelated servers and settings. If an existing entry points elsewhere, ask the user which endpoint to keep. Avoid a duplicate registration.
3. Save, refresh the server list and inspect the connection. Streamable HTTP requires the exact Cline transport value `streamableHttp`. The endpoint does not need an authorization header, executable or environment variables.

```json
{
  "mcpServers": {
    "heroesprint": {
      "type": "streamableHttp",
      "url": "https://www.heroesprint.eu/api/catalog-assistant/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

4. Check the names advertised by the server against the eight tools in [README.md](README.md). For version 1.2.0 the list is `search_catalog`, `get_product_options`, `quote_product`, `quote_shipping`, `start_order`, `request_order_email`, `place_order` and `get_order_result`.
5. Report the observed names and any discrepancies. Stop here. Do not execute a tool, create a draft, send email, place an order or test payment during setup.

If connection fails, confirm that the client supports remote Streamable HTTP, the URL is exact and the client permits this server. Opening the endpoint as a normal website does not verify MCP. Keep TLS verification and permission prompts enabled.

To remove the integration, remove only the entry added during this setup, or restore its previous value, then refresh Cline.
