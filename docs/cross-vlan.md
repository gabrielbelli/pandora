# Cross-VLAN Communication

This is the most nuanced part of the architecture. The Pandora VM needs to interact with services on other VLANs (code repos, CI/CD, issue trackers, etc.) without having direct network access to those VLANs.

## The Problem

The agent needs to:
- Push/pull code from Git repositories
- Interact with GitHub/GitLab APIs
- Access internal documentation or wikis
- Potentially talk to databases or internal APIs
- Communicate results back to the user

But it must do all of this **without direct routes** to those VLANs.

## Approach: Proxy Gateway in a DMZ

A dedicated proxy gateway sits between the Pandora VLAN and other VLANs. It is the **only** path for cross-VLAN communication.

```
┌────────────┐         ┌─────────────────┐         ┌────────────┐
│  Pandora   │         │  Proxy Gateway  │         │  Services  │
│  VLAN 30   │────────→│  (DMZ / VLAN 99)│────────→│  VLAN 20   │
│            │  only   │                 │  only   │            │
│  Agent     │  path   │  - MCP proxies  │  path   │  GitHub    │
│            │  out    │  - HTTP proxy   │  in     │  CI/CD     │
│            │         │  - Audit log    │         │  Wikis     │
└────────────┘         └─────────────────┘         └────────────┘
```

### Gateway Responsibilities

1. **Protocol termination** — all connections from Pandora terminate at the gateway. The gateway makes new, independent connections to services.
2. **Authentication** — credentials live on the gateway (pulled from vault). The agent never sees tokens.
3. **Policy enforcement** — the gateway decides which operations are allowed. Not just network-level (IP/port) but application-level (which API endpoints, which repos, which actions).
4. **Audit logging** — every request and response is logged with full payloads for forensic review.
5. **Data loss prevention** — outbound data is scanned for secrets, PII, or unexpected patterns before being forwarded.

### MCP Servers on the Gateway

The primary communication mechanism is **MCP servers running on the gateway**. This aligns perfectly with the secrets architecture — the gateway holds credentials, exposes scoped tools, and the agent communicates via MCP protocol.

```
Agent (VM) ──MCP──→ Gateway ──API──→ GitHub
Agent (VM) ──MCP──→ Gateway ──API──→ Linear
Agent (VM) ──MCP──→ Gateway ──API──→ Internal Wiki
```

Each MCP server on the gateway:
- Holds its own service credentials
- Exposes only the tools the agent needs
- Validates inputs before forwarding
- Scans responses before returning
- Logs everything

### HTTP Proxy on the Gateway

For general web access (documentation, package registries, etc.), the gateway runs an HTTP proxy with:
- Domain allowlist (e.g. `docs.python.org`, `registry.npmjs.org`)
- Content-type restrictions (block executables, archives over a certain size)
- Rate limiting
- Full request/response logging

This is the same intrusive proxy described in [network.md](network.md), potentially running on the gateway itself or as a separate component.

## Alternative Approaches Considered

### Option A: Sandboxed Sidecar Containers

Run sandboxed containers alongside the agent, each with a proxy connection to one specific service.

```
┌──────────────────────────────────────┐
│  Pandora VM                          │
│                                      │
│  ┌──────────┐  ┌──────────────────┐  │
│  │  Agent   │  │  Sidecar: GitHub │──│──→ GitHub API
│  │          │──│  (sandboxed)     │  │
│  │          │  └──────────────────┘  │
│  │          │  ┌──────────────────┐  │
│  │          │──│  Sidecar: CI/CD  │──│──→ CI/CD API
│  │          │  │  (sandboxed)     │  │
│  └──────────┘  └──────────────────┘  │
└──────────────────────────────────────┘
```

**Pros:**
- Credentials stay in individual sandboxed containers, not exposed to the agent
- Each sidecar can have its own network policy
- Failure in one sidecar doesn't affect others

**Cons:**
- Credentials are still inside the VM (in sidecar containers) — weaker than keeping them entirely outside
- More complex to manage
- Sidecar escape = credential exposure
- SELinux MCS labels help, but the VM boundary is weaker than a VLAN boundary

**Verdict:** Interesting for defence in depth as an additional layer, but the gateway approach is stronger as the primary mechanism. Could combine both — sidecars that talk to the gateway rather than directly to services.

### Option B: SSH Tunnels / Port Forwarding

Forward specific ports from the host into the VM.

**Cons:**
- Hard to do application-level policy enforcement
- No DLP on the tunnel content
- Brittle to manage at scale
- Doesn't align with the MCP proxy model

**Verdict:** Too low-level. MCP proxies on a gateway give much better control.

### Option C: Service Mesh

Run a service mesh (Istio, Linkerd) across VLANs with mTLS and policy enforcement.

**Pros:**
- Mature tooling for service-to-service auth and policy
- mTLS everywhere

**Cons:**
- Massive overkill for a single VM
- Complex to operate
- Designed for microservice architectures, not agent isolation

**Verdict:** Not appropriate at this scale. Revisit if this grows to many VMs/agents.

## Recommended Architecture

**Primary:** MCP proxy gateway in a DMZ VLAN.
**Secondary:** Pipelock inside the VM as application-level enforcement.
**Tertiary:** Intrusive HTTP proxy for non-MCP web traffic.
**Monitoring:** IDS/DPI on the Pandora VLAN watching all traffic.

```
Agent ──→ Pipelock (scan) ──→ VLAN firewall ──→ Gateway (auth + policy) ──→ Service
                                                     │
                                                     ▼
                                                 Audit Log
```

## Open Questions

- **Gateway hosting** — does the gateway run on the hypervisor host, a separate VM, or dedicated hardware? Separate VM in a DMZ VLAN is cleanest.
- **MCP transport** — stdio over SSH? Streamable HTTP? HTTP is simpler for cross-network but needs TLS.
- **Latency budget** — every proxy hop adds latency. For interactive Claude Code use, is the overhead acceptable?
- **Gateway HA** — if the gateway goes down, the agent is completely cut off. Is that acceptable (fail-closed) or does it need redundancy?
- **Sidecar hybrid** — worth running sidecars inside the VM that talk to the gateway? Adds a layer but also adds complexity.
- **User communication channel** — how does the user interact with Claude Code in the VM? SSH session? Web terminal? This channel also needs to be secured and audited.
