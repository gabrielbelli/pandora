# Sandboxing & Agent Firewall

Multiple layers of containment ensure the AI agent operates within strict boundaries, even if one layer is bypassed.

## Layer Stack

```
┌──────────────────────────────────┐
│  Pipelock (agent firewall)       │  ← Application layer
│  Claude Code permissions/hooks   │  ← Application layer
│  Podman container (rootless)     │  ← Container layer
│  SELinux (container_t + MCS)     │  ← Kernel MAC layer
│  Silverblue immutable FS         │  ← OS layer
│  VM boundary                     │  ← Hypervisor layer
└──────────────────────────────────┘
```

## Pipelock

[Pipelock](https://github.com/luckyPipewrench/pipelock) is the primary agent firewall — a single Go binary providing network scanning, process containment, and tool policy enforcement.

### Key Capabilities

- **11-layer URL scanner** — scheme validation, CRLF injection detection, path traversal blocking, domain blocklist, DLP pattern matching (46 built-in patterns), SSRF protection with DNS rebinding prevention.
- **Proxy modes** — fetch proxy, forward proxy (with optional TLS interception), WebSocket proxy. All outbound traffic can be routed through Pipelock for inspection.
- **Response scanning** — 6-pass normalisation pipeline catching zero-width characters, homoglyphs, leetspeak, base64 payloads. 23 built-in jailbreak detection patterns.
- **MCP proxy** — wraps any MCP server with bidirectional scanning. Checks `tools/list` for poisoned descriptions and mid-session tool definition changes (rug-pull detection).
- **MCP tool policy** — 17 built-in rules blocking destructive operations, credential access, reverse shells, encoded commands.
- **Tool call chain detection** — 10 built-in patterns for multi-step attack sequences (reconnaissance → credential theft → data staging → exfiltration).
- **Kill switch** — four independent activation sources (config file, SIGUSR1, sentinel file, remote API). Any one can halt the agent immediately.
- **Process sandbox** — on Linux: Landlock LSM + seccomp + network namespaces. On macOS: sandbox-exec.

### Security Mode

For Pandora, use **Strict mode** (allowlist-only, no open web browsing) or **Balanced mode** depending on the agent's task requirements. The `hostile-model` preset is available if running uncensored models, though that's not the initial use case.

### Configuration

TODO: Document Pipelock configuration for Pandora:
- Allowlisted domains/URLs
- DLP patterns relevant to the project
- MCP tool policy rules
- Kill switch integration
- Security assessment baseline (`pipelock assess`)

## Claude Code Permissions & Hooks

Following [claude-best-practices](https://github.com/gabrielbelli/claude-best-practices):

### Permission Rules

```jsonc
// .claude/settings.json
{
  "permissions": {
    "deny": [
      "Bash(command:*ssh*)",
      "Bash(command:*curl*)",      // Force traffic through Pipelock proxy
      "Bash(command:*wget*)",
      "Bash(command:cat ~/.ssh/*)",
      "Bash(command:cat ~/.aws/*)",
      "Bash(command:*env*)",
      "Read(path:~/.ssh/*)",
      "Read(path:~/.aws/*)",
      "Read(path:~/.env*)"
    ],
    "allow": [
      // Allowlist safe operations per project needs
    ]
  }
}
```

### Hooks

PreToolUse and PostToolUse hooks for:
- Blocking dangerous bash commands (rm -rf, chmod 777, etc.)
- Auditing all tool calls to a log file
- Integrating with Pipelock's scan API for additional checks

TODO: Define the specific hook scripts.

## Podman Container Isolation

The agent runs in a rootless Podman container with minimal privileges:

```bash
podman run \
  --rm \
  --name claude-agent \
  --security-opt label=type:container_t \
  --security-opt no-new-privileges \
  --cap-drop ALL \
  --read-only \
  --tmpfs /tmp:rw,size=512m \
  -v /var/home/agent/project:/workspace:Z \
  -e ANTHROPIC_API_KEY_SOURCE=mcp  \
  --network=slirp4netns:allow_host_loopback=false \
  claude-agent-image
```

Key restrictions:
- **`--cap-drop ALL`** — no Linux capabilities
- **`--no-new-privileges`** — cannot gain privileges via setuid/setgid
- **`--read-only`** — container filesystem is read-only (tmpfs for `/tmp`)
- **`:Z` volume label** — SELinux private label, only this container can access
- **`slirp4netns`** — user-mode networking, no direct host network access, loopback disabled

## SELinux

SELinux is enforcing by default on Silverblue. Each Podman container gets:
- `container_t` type — restricted domain for containers
- Unique MCS label — prevents cross-container access
- Volume labels via `:Z`/`:z` — mandatory access control on bind mounts

For custom policies, use **udica** to generate a tailored SELinux module for the agent container based on its actual runtime behaviour.
