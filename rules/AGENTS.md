# Catalyst by Zoho Development Rules

When working in a Zoho Catalyst workspace:

## Local-First Workflow
- Catalyst has three environments: **Local** (via `catalyst serve`), **Development** (remote sandbox, default `catalyst deploy` target), and **Production** (remote/live).
- Always test and verify components locally (`catalyst serve`) before deploying to Development.
- Never deploy unverified changes directly to Production.

## Pre-flight & Workspace Verification
- Always check for project configuration in `.catalystrc`. If present, read the project ID, environment, and domain directly rather than re-querying organizations/projects.
- Verify CLI authentication with `catalyst whoami` before running cloud operations.
- Ensure Catalyst CLI is >= 1.27.0 for non-interactive (`-ni`) mode support.

## Live MCP Resource Operations
- Catalyst MCP operates directly on live cloud resources.
- If the active environment is **PRODUCTION**, explicitly confirm with the user before executing any write, update, schema migration, or delete operation.
