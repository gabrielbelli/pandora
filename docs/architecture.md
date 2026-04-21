# Pandora - AI Agent VM Architecture

Pandora is a hardened, isolated virtual machine purpose-built for running AI agents — starting with Claude Code, with plans to extend to GUI-controlling agents (e.g. Claude computer use).

## Design Principles

- **Zero trust towards the agent.** The AI agent is treated as an untrusted workload. It has no direct access to secrets, credentials, or services outside its sandbox.
- **Defence in depth.** No single layer is trusted alone. The VM boundary, immutable OS, agent firewall, network isolation, and proxy controls all reinforce each other.
- **Immutability by default.** The base OS cannot be modified by the agent. Any compromise is recoverable via rollback.
- **Secrets never enter the VM.** All authenticated operations happen through MCP server proxies that hold credentials on the host side.
- **Least privilege networking.** The VM lives on an isolated VLAN with no direct access to other network segments. All external communication passes through inspected, proxied channels.

## Threat Model

| Threat | Mitigation |
|---|---|
| Agent exfiltrates secrets | No secrets in VM; MCP proxies hold auth externally |
| Agent modifies the OS | Silverblue immutable FS; `/` and `/usr` are read-only |
| Agent escapes container | VM boundary as hard perimeter; SELinux enforcing |
| Agent reaches internal services | Isolated VLAN; intrusive proxy; IDS with DPI |
| Agent installs persistence | Immutable OS; rollback via rpm-ostree |
| Prompt injection via tool output | Pipelock response scanning (zero-width chars, homoglyphs, base64) |
| MCP tool poisoning | Pipelock bidirectional MCP scanning; tool policy enforcement |
| Lateral movement to other VLANs | No direct routes; all cross-VLAN traffic through audited proxies |

## Security Layers

```
┌─────────────────────────────────────────────────────┐
│  Layer 6: Cross-VLAN Proxies          [cross-vlan]  │
│  Layer 5: Network Isolation & IDS       [network]   │
│  Layer 4: Secret Management             [secrets]   │
│  Layer 3: Agent Firewall (Pipelock)  [sandboxing]   │
│  Layer 2: OS Sandboxing & SELinux    [sandboxing]   │
│  Layer 1: Immutable VM Base           [vm-base]     │
└─────────────────────────────────────────────────────┘
```

Each layer is documented in its own file under `docs/`.

## Key Dependencies

| Component | Role | Reference |
|---|---|---|
| [Fedora Silverblue](https://fedoraproject.org/atomic-desktops/silverblue/) | Immutable OS base | [vm-base.md](vm-base.md) |
| [Pipelock](https://github.com/luckyPipewrench/pipelock) | Agent firewall, DLP, MCP proxy | [sandboxing.md](sandboxing.md) |
| [claude-best-practices](https://github.com/gabrielbelli/claude-best-practices) | Claude Code security configuration | [sandboxing.md](sandboxing.md) |
| [archlinux-btw](https://github.com/gabrielbelli/archlinux-btw) | Reference setup patterns | — |

## Future Work

- **GUI agent support.** Extend isolation to handle Claude computer use (screen access, input control) — likely via a locked-down Wayland compositor with no access beyond the target application.
- **Multi-agent orchestration.** Multiple agents with different trust levels, each in their own sandbox, communicating through controlled channels.
