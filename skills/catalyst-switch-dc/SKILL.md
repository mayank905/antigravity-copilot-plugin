---
name: catalyst-switch-dc
description: Switch the Catalyst by Zoho MCP server to another data center (US, EU, IN, AU, CA, SA, JP, UAE). Use when the user requests changing regions or data centers for Catalyst.
---

# Switch Catalyst Data Center

Switch the Catalyst by Zoho MCP server to the requested data center: `US`, `EU`, `IN`, `AU`, `CA`, `SA`, `JP`, or `UAE`.

Follow `skills/catalyst-zoho-mcp/references/dc-switching.md` as the canonical procedure.

## Steps

1. Normalize the requested data center to `US`, `EU`, `IN`, `AU`, `CA`, `SA`, `JP`, or `UAE`. If no data center was supplied, ask the user to choose one. Reject unsupported values instead of guessing.
2. Use the reference's DC map to resolve the exact MCP URL:
   - **US**: `https://catalyst.zohomcp.com/mcp/message`
   - **EU**: `https://catalyst.zohomcp.eu/mcp/message`
   - **IN**: `https://catalyst.zohomcp.in/mcp/message`
   - **AU**: `https://catalyst.zohomcp.com.au/mcp/message`
   - **CA**: `https://catalyst.zohomcp.ca/mcp/message`
   - **SA**: `https://catalyst.zohomcp.sa/mcp/message`
   - **JP**: `https://catalyst.zohomcp.jp/mcp/message`
   - **UAE**: `https://catalyst.zohomcp.ae/mcp/message`
3. Inspect the active MCP configuration (`mcp_config.json` or `.mcp.json`). Preserve unrelated servers and settings.
4. Update the endpoint URL for `catalyst-by-zoho`.
5. Report the selected data center and updated URL to the user.
6. Note: Reconnect and authenticate the Catalyst server if prompted for OAuth in the new data center region.
