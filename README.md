# Apiiro Guardian Agent MCP Server

Apiiro Guardian Agent enables AI coding assistants to leverage Application Security Posture Management (ASPM) capabilities through the Model Context Protocol (MCP). This integration allows developers to write secure code, query security risks, analyze repositories, trigger diff scans, and manage security findings directly from their AI assistant.

## Overview

This MCP server connects AI assistants to Apiiro's security analysis platform, providing real-time security insights during development. The integration exposes Apiiro's security capabilities through MCP tools that can be invoked by supported AI coding assistants.

## Supported Integrations

### Cursor Plugin

1. Open Cursor Settings > Tools & Integrations > MCP Tools
2. Add a new MCP server with the URL: `https://mcp.apiiro.com/mcp`

### Google Gemini CLI

The Gemini CLI extension now lives in [apiiro/marketplace](https://github.com/apiiro/marketplace), together with the plugins for the other supported agents:

```bash
gemini extensions install https://github.com/apiiro/marketplace
```

## Security Capabilities

The integration provides access to:

- Write secure code with real-time security guidance
- Query security risks across repositories
- Trigger differential scans on code changes
- Analyze repository security posture
- Manage and remediate security findings
- Application Security Posture Management (ASPM) analysis

## How It Works

The Apiiro MCP server acts as a bridge between AI coding assistants and the Apiiro security platform. When invoked through MCP tools, the server communicates with Apiiro's API to retrieve security analysis, trigger scans, and provide actionable security insights within the developer workflow.

## Setup

To use the Apiiro Guardian Agent, you need:

1. An Apiiro account with API access
2. A supported AI assistant configured to use MCP servers

## License

Apache License 2.0
