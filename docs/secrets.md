# Secret Management

**Core principle: no secrets ever enter the VM.**

The agent has no direct access to API keys, tokens, credentials, or any authentication material. All authenticated operations are proxied through MCP servers running outside the VM.

## Architecture

```
┌─────────────────────────────────────┐
│  Pandora VM (isolated VLAN)         │
│                                     │
│  Claude Code ──→ MCP Client         │
│                    │                 │
└────────────────────│─────────────────┘
                     │ (MCP protocol over network)
                     ▼
┌─────────────────────────────────────┐
│  Host / Secure Zone                 │
│                                     │
│  MCP Server Proxy                   │
│    ├─ GitHub token (vault)          │
│    ├─ API keys (vault)              │
│    └─ Cloud credentials (vault)     │
│                                     │
│  Vault / Keychain / Secret Manager  │
└─────────────────────────────────────┘
```

## How It Works

1. **Claude Code** in the VM is configured with MCP server endpoints that point to a proxy running on the host (or a secure zone accessible via the controlled network path).
2. The **MCP server proxy** holds the actual credentials — pulled from a vault, keychain, or cloud secret manager. It authenticates on behalf of the agent.
3. The proxy **scopes operations** — it doesn't give the agent a raw GitHub token; it exposes specific MCP tools (create PR, read file, etc.) and can enforce additional policies (e.g. only allow operations on specific repositories).
4. **Pipelock's MCP proxy** sits between Claude Code and the MCP server, scanning both directions for tool poisoning, policy violations, and data exfiltration attempts.

## What This Prevents

- **Secret exfiltration** — there are no secrets to steal. Even if the agent achieves code execution outside the sandbox, the VM contains no credentials.
- **Credential misuse** — the MCP proxy can enforce fine-grained policies. A GitHub MCP proxy can restrict to specific repos, branches, and operation types.
- **Token leakage via logs/output** — since tokens never enter the VM, they cannot appear in agent logs, terminal output, or generated files.

## MCP Server Configuration

Claude Code's MCP configuration in the VM points to remote servers:

```jsonc
// .claude/settings.json (inside VM)
{
  "mcpServers": {
    "github": {
      "type": "streamable-http",
      "url": "http://<host-proxy>:8080/mcp/github"
    },
    "filesystem": {
      "type": "streamable-http",
      "url": "http://<host-proxy>:8080/mcp/filesystem"
    }
    // Add more as needed
  }
}
```

The `<host-proxy>` address is reachable via the controlled network path (see [network.md](network.md) and [cross-vlan.md](cross-vlan.md)).

## API Key for Claude Itself

The Anthropic API key is the one secret the agent needs to function. Options:

1. **Environment variable injected at container start** — the key is in the host's vault, passed to `podman run -e ANTHROPIC_API_KEY=$(vault read ...)`. It exists in the container's environment but nowhere on the VM's filesystem.
2. **MCP proxy for the Anthropic API itself** — the VM never sees the key. All API calls route through a proxy on the host. This is the strongest option but adds latency.
3. **Short-lived, scoped tokens** — if Anthropic supports token scoping/rotation in future, use time-limited tokens with minimal permissions.

For now, option 1 is the pragmatic choice. The key is in-memory only, and Pipelock + Claude Code deny rules prevent the agent from reading `/proc/self/environ` or echoing environment variables.

## TODO

- Select and configure a vault solution (HashiCorp Vault, SOPS, cloud KMS, or system keychain)
- Build or select MCP server proxies for each service (GitHub, etc.)
- Define per-service operation policies (which tools, which scopes)
- Document key rotation procedures
