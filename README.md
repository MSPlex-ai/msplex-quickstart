# MSPlex Quickstart 🚀

Welcome to the **MSPlex.ai** starter kit. This repository provides the configuration files and examples needed to connect your AI agents (Claude, Cursor, custom Python scripts) to the MSPlex Managed Gateway.

## What is MSPlex?
MSPlex is a governed Model Context Protocol (MCP) gateway designed specifically for MSPs. We handle the "ugly" parts of AI integration:
* **Production Auth:** OAuth2, token refreshing, and credential vaulting.
* **Tenant Isolation:** Ensure AI agents only see the data they are authorized to see.
* **Connector Depth:** High-fidelity access to HaloPSA, Hudu, IT Glue, ConnectWise, and PAX8.

## 🛠️ How to use the Gateway

### 1. Get your Endpoint
Sign up for early access at [msplex.ai](https://msplex.ai) to receive your unique gateway URL and API key.

### 2. Connect to Claude Desktop
To give Claude access to your MSP stack, add the MSPlex connector to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "msplex-gateway": {
      "command": "npx",
      "args": [
        "-y",
        "@msplex/gateway-proxy",
        "--endpoint",
        "[https://api.msplex.ai/v1/mcp/YOUR_TENANT_ID](https://api.msplex.ai/v1/mcp/YOUR_TENANT_ID)",
        "--key",
        "YOUR_MSPLEX_API_KEY"
      ]
    }
  }
}
