# Network Isolation

The Pandora VM lives on a dedicated, isolated VLAN with no direct access to other network segments. All traffic is inspected and controlled.

## VLAN Architecture

```
┌──────────────────────────────────────────────────────────┐
│  Physical / Virtual Network                              │
│                                                          │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐           │
│  │ VLAN 10  │    │ VLAN 20  │    │ VLAN 30  │    ...    │
│  │ Trusted  │    │ Services │    │ Pandora  │           │
│  │ Devices  │    │ (infra)  │    │ (agents) │           │
│  └──────────┘    └──────────┘    └──────────┘           │
│       │               │               │                  │
│       └───────────────┴───────┬───────┘                  │
│                               │                          │
│                        ┌──────┴──────┐                   │
│                        │   Firewall  │                   │
│                        │   / Router  │                   │
│                        └─────────────┘                   │
└──────────────────────────────────────────────────────────┘
```

## Firewall Rules (Pandora VLAN)

### Outbound from Pandora

| Destination | Port | Protocol | Purpose | Condition |
|---|---|---|---|---|
| Intrusive proxy | 8443 | HTTPS | All outbound web traffic | Mandatory; no direct internet |
| MCP proxy (host/secure zone) | 8080 | HTTP/HTTPS | MCP server communication | Allowlisted destination |
| DNS resolver | 53 | DNS | Name resolution | Local resolver only; no external DNS |
| — | — | — | Everything else | **DENY** |

### Inbound to Pandora

| Source | Port | Protocol | Purpose | Condition |
|---|---|---|---|---|
| Management host | 22 | SSH | VM administration | Key-only auth; from specific IP |
| — | — | — | Everything else | **DENY** |

No other VLAN can initiate connections into the Pandora VLAN. The agent cannot reach internal services, other VLANs, or the internet directly.

## Intrusive Proxy

All outbound HTTP/HTTPS traffic from the Pandora VLAN is forced through an intrusive (TLS-intercepting) proxy. This is the network-level fallback if Pipelock's application-level controls are bypassed.

### Capabilities

- **TLS interception** — terminates and re-encrypts HTTPS connections. The VM trusts the proxy's CA certificate; external servers see the proxy's connection.
- **URL filtering** — allowlist/blocklist of permitted domains and paths.
- **Content inspection** — DLP scanning on request and response bodies.
- **Logging** — full request/response audit trail for forensic analysis.
- **Rate limiting** — prevent high-volume data exfiltration.

### Implementation Options

TODO: Evaluate and select:
- **mitmproxy** — Python-based, highly scriptable, good for custom inspection rules
- **Squid** — mature, performant, supports SSL bump
- **NGINX** — reverse proxy with inspection modules
- **Dedicated appliance** — if running on enterprise network infrastructure

### DNS Control

The Pandora VLAN uses a local DNS resolver that:
- Only resolves allowlisted domains
- Logs all queries
- Blocks DNS-over-HTTPS (DoH) and DNS-over-TLS (DoT) to prevent DNS tunnel exfiltration
- Returns NXDOMAIN for everything not explicitly permitted

This prevents DNS-based data exfiltration and ensures all traffic is routable only through the proxy.

## IDS / DPI

An intrusion detection system with deep packet inspection monitors all traffic on the Pandora VLAN.

### What It Watches For

- **Exfiltration patterns** — unusual data volumes, encoded payloads, DNS tunnelling
- **C2 communication** — beaconing patterns, known C2 signatures
- **Protocol anomalies** — unexpected protocols, non-standard ports
- **Lateral movement attempts** — ARP spoofing, VLAN hopping, port scanning

### Implementation Options

TODO: Evaluate and select:
- **Suricata** — high-performance IDS/IPS with DPI, supports Lua scripting
- **Zeek (Bro)** — network analysis framework, excellent for protocol analysis and logging
- **Both** — Suricata for signature-based detection + Zeek for behavioural analysis (common combo)

### Alert Integration

TODO: Define alerting pipeline:
- Where alerts go (SIEM, webhook, email, Slack)
- Severity thresholds for automated response (e.g. kill switch activation)
- Integration with Pipelock's kill switch for automated containment
