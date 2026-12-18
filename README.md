# Catalyst by Zoho Plugin for Antigravity

Official Antigravity plugin for **Catalyst by Zoho** — a full-stack serverless cloud platform.

## Features

- **Comprehensive Skills**: 20 domain skills covering serverless functions, AppSail, Datastore (ZCQL), NoSQL, Stratus object storage, Zia AI, QuickML, Slate frontend hosting, SmartBrowz, authentication, SDKs, and pricing.
- **Model Context Protocol (MCP)**: Native integration with Catalyst's Streamable HTTP MCP server (`https://catalyst.zohomcp.com/mcp/message`).
- **Workspace Lifecycle Hook**: Injects `.catalystrc` workspace configuration (project ID, org ID, environment) into session context on startup and checks local toolchain prerequisites (Node 20+, Catalyst CLI >= 1.27.0).
- **Rules**: Guides the agent on local-first development (`catalyst serve` before `catalyst deploy`) and safety precautions for live MCP operations in production environments.
- **Data Center Switching**: Skill `catalyst-switch-dc` to easily switch between US, EU, IN, AU, CA, SA, JP, and UAE endpoints.

## Installation

### Workspace Scope
Place this plugin folder in your project's `.agents/plugins/` directory:
```text
your-project/
└── .agents/
    └── plugins/
        └── catalyst-by-zoho/
```

### Global Scope
Place this plugin folder in your machine's global configuration directory:
- **Windows**: `%USERPROFILE%\.gemini\config\plugins\catalyst-by-zoho\`
- **Linux/macOS**: `~/.gemini/config/plugins/catalyst-by-zoho/`
