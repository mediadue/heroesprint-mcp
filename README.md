# HeroesPrint MCP

Compare print materials, request quotes for a specific configuration and estimate delivery. When you are ready, review a guest order by email and pay on HeroesPrint.

[Customer guide](https://www.heroesprint.eu/en/order-with-your-ai-agent.html) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/eu.heroesprint%2Fcatalog/versions/latest) · [Glama connector](https://glama.ai/mcp/connectors/eu.heroesprint/catalog)

## Connect

Use the hosted server over Streamable HTTP. Search and quotes are available without an account or API key. This repository provides documentation and client configuration. No server build, package installation or local process is needed.

```text
https://www.heroesprint.eu/api/catalog-assistant/mcp
```

Choose one setup method per client. Keep existing server entries and merge only the `heroesprint` entry. If a client already lists the server, check its URL before adding another copy.

| Client | Setup |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/mcp) | Use the project [.mcp.json](.mcp.json) or register the remote endpoint in your client. |
| [VS Code with Copilot](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) | Use the workspace-root [.mcp.json](.mcp.json). For the older Local configuration only, see [the separate example](examples/vscode-local.json). |
| [Cline](https://docs.cline.bot/mcp/mcp-overview) | Follow the [Cline setup](llms-install.md) using [the Cline example](examples/cline.json). |
| [Cursor / Grok Build editor](https://docs.grok.com/build/agents-window/mcp) | Merge [the editor example](examples/cursor.json) into the project’s `.cursor/mcp.json`. |

Review your client's permissions. Keep automatic tool approval off. Connecting to this URL uses the live service.

## Verify the connection

Check the server name returned by `initialize` against the [server card](https://www.heroesprint.eu/.well-known/mcp/server-card.json). It should be `eu.heroesprint/catalog`. Open the client's tool list or use `tools/list`. Version 1.2.0 exposes eight tools. A client can filter which tools it displays. Listing tools is sufficient to check discovery.

For a first quote, try this request.

> Find a PVC outdoor banner, 100 × 100 cm, one copy. Show the available finishes and compare prices and production dates. Stop after the quote.

## From quote to payment

| Tool | Purpose |
| --- | --- |
| `search_catalog` | Find matching products and their IDs. |
| `get_product_options` | Read current options, allowed values and incompatibilities. |
| `quote_product` | Calculate the configured price and estimated production date. |
| `quote_shipping` | Estimate delivery and the total for a destination. |
| `start_order` | Create a private draft when the customer wants to proceed. |
| `request_order_email` | Send a confirmation email after the customer approves the details. |
| `place_order` | Create the unpaid order after email confirmation and the customer's explicit instruction. |
| `get_order_result` | Check one order using its private handle and recover a pending payment link. |

Production and delivery dates are separate estimates. Review the selected options, quantities, taxes, shipping and total before requesting an email. Only the customer should follow the confirmation link. If the service returns `email_consent_required`, wait for confirmation. A quote alone never authorizes an order.

Keep order handles, personal details and payment links private. Pay through HeroesPrint. Never enter card numbers or verification codes in a chat or a public issue.

The website also offers in-page WebMCP tools. Their names and registration flow differ from this remote endpoint.

## Support

Contact [info@heroesprint.eu](mailto:info@heroesprint.eu) for help connecting a client or using the service. For setup issues, include the client name, version and a description of the problem. Remove personal data and private links from any screenshots or logs.

[Privacy](https://www.heroesprint.eu/en/privacy-policy.html) · [Purchase terms](https://www.heroesprint.eu/en/terms-and-conditions.html)

## License

The [MIT License](LICENSE) applies only to the documentation and client configuration examples in this repository, including the example plugin manifest. The HeroesPrint name, trademarks, logos, hosted service and underlying software are excluded.
