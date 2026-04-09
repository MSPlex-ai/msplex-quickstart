# MSPlex Quickstart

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
```

### 3. Supported Tools (Current Build)
| Tool | Capabilities |
| :--- | :--- |
| **HaloPSA** | Ticket management, client lookups, time entries |
| **Hudu** | Asset retrieval, documentation search, credential access |
| **IT Glue** | Organization data, flexible assets, configurations |
| **ConnectWise** | Service boards, company management |
| **PAX8** | Subscription data, license management |

## 🔒 Security First
MSPlex is built inside a 22-year-old MSP environment. We prioritize:
* **Zero-Trust Architecture:** Your credentials stay in our encrypted vault; your AI agent only sees the gateway endpoint.
* **Audit Logs:** Every tool call is logged and metered for compliance.

---
Built with ❤️ in Dallas, Texas by [Brian Desmot](https://linkedin.com/in/briandesmot) and the MSPlex team.
```
