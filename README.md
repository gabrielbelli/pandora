# Pandora

A hardened, isolated virtual machine purpose-built for running AI agents.

Pandora treats AI agents as **untrusted workloads**. It wraps them in six layers of defence — from an immutable OS and process-level sandboxing to VLAN isolation and network-level deep packet inspection — so that an agent can do useful work without ever having direct access to secrets, services, or the broader network.

The initial target is [Claude Code](https://docs.anthropic.com/en/docs/claude-code), with plans to extend to GUI-controlling agents (e.g. Claude computer use).

> **Status:** Design phase. The architecture is documented; implementation is in progress. Not production-ready.

## Why

AI agents are becoming capable enough to operate autonomously — writing code, calling APIs, managing infrastructure. But capability without containment is a liability. A prompt injection, a poisoned tool response, or a subtle model failure can turn an autonomous agent into an attack vector.

Most current approaches bolt security onto existing development environments: a Docker container here, an API key restriction there. Pandora takes the opposite approach — it starts from a zero-trust posture and builds a purpose-built machine where every layer assumes the agent may be compromised.

Read [docs/philosophy.md](docs/philosophy.md) for the full design rationale.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   Agent (Claude Code)                                           │
│     │                                                           │
│     ▼                                                           │
│   Pipelock (agent firewall)          ← Application scanning     │
│     │                                                           │
│     ▼                                                           │
│   Podman (rootless, read-only)       ← Container isolation      │
│     │                                                           │
│     ▼                                                           │
│   SELinux + Immutable OS             ← Kernel MAC + OSTree      │
│     │                                                           │
│   ══╪══════════════════════════════  ← VM boundary              │
│     │                                                           │
│     ▼                                                           │
│   Isolated VLAN + Firewall           ← Network perimeter        │
│     │                                                           │
│     ▼                                                           │
│   Proxy Gateway (DMZ)                ← Auth, policy, DLP, audit │
│     │                                                           │
│     ▼                                                           │
│   Services (GitHub, CI/CD, etc.)                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

Every layer enforces independently. No secrets enter the VM. All cross-network communication passes through audited, policy-enforcing proxies that hold credentials on behalf of the agent.

## Threat Model

| Threat | Mitigation |
|---|---|
| Agent exfiltrates secrets | No secrets in VM; MCP proxies hold auth externally |
| Agent modifies the OS | Silverblue immutable FS; `/` and `/usr` are read-only |
| Agent escapes container | VM boundary as hard perimeter; SELinux enforcing |
| Agent reaches internal services | Isolated VLAN; intrusive proxy; IDS with DPI |
| Agent installs persistence | Immutable OS; rollback via rpm-ostree |
| Prompt injection via tool output | Pipelock response scanning (zero-width chars, homoglyphs, base64) |
| MCP tool poisoning | Pipelock bidirectional MCP scanning; rug-pull detection |
| Lateral movement to other VLANs | No direct routes; all cross-VLAN traffic through audited proxies |

## Documentation

Start with the [philosophy](docs/philosophy.md), then work through the layers:

| Document | What it covers |
|---|---|
| [Philosophy](docs/philosophy.md) | Design rationale and principles — the *why* behind every decision |
| [Architecture](docs/architecture.md) | Security layers overview, threat model, key dependencies |
| [VM Base](docs/vm-base.md) | Fedora Silverblue foundation, immutable filesystem, package strategy |
| [Sandboxing](docs/sandboxing.md) | Pipelock agent firewall, Podman containers, SELinux, Claude Code permissions |
| [Secrets](docs/secrets.md) | Credential management — why and how secrets never enter the VM |
| [Network](docs/network.md) | VLAN isolation, firewall rules, intrusive proxy, DNS control, IDS/DPI |
| [Cross-VLAN](docs/cross-vlan.md) | Proxy gateway design for service access across network segments |

## Key Dependencies

| Component | Role |
|---|---|
| [Fedora Silverblue](https://fedoraproject.org/atomic-desktops/silverblue/) | Immutable OS base with atomic rollback |
| [Pipelock](https://github.com/luckyPipewrench/pipelock) | Agent firewall — URL scanning, DLP, MCP proxy, kill switch |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | AI agent runtime |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[BSD 2-Clause](LICENSE)
