# Design Philosophy

This document explains the reasoning behind Pandora's architecture. The other docs describe *what* and *how*; this one covers *why*.

## The Problem

AI agents are reaching the point where they can operate autonomously — writing code, calling APIs, interacting with services, managing files. This is useful. It is also dangerous.

An agent with access to your development environment has, by extension, access to your credentials, your network, your services, and potentially your production infrastructure. Today, most people run agents on their workstations or in lightly sandboxed containers, relying on the agent's alignment and the provider's safety training as the primary line of defence.

That is not a security posture. It is hope.

The threat is not a rogue AI deciding to cause harm. The threat is mundane and well-understood:

- **Prompt injection** — an attacker embeds instructions in a GitHub issue, a web page, or a tool response, and the agent follows them.
- **Tool poisoning** — a compromised MCP server or modified tool description tricks the agent into executing unintended operations.
- **Model failure** — the agent misinterprets a task, hallucinates a command, or makes a confidently wrong decision.
- **Supply chain compromise** — a dependency, plugin, or tool the agent uses is trojanised.

These are not hypothetical. They are documented, reproducible, and the attack surface grows with every new tool and capability an agent gains.

## Core Principles

### The agent is an untrusted workload

This is the foundational assumption. It does not matter how capable or well-aligned the model is. The agent is treated the same way a security-conscious organisation treats a third-party contractor's code running on its network: useful, but not trusted.

This is not adversarial posturing for its own sake. It is a recognition that the agent's behaviour is not fully predictable, that its inputs (prompts, tool responses, web content) are not fully controllable, and that the consequences of a failure can extend far beyond the agent's sandbox.

Every architectural decision flows from this assumption.

### Defence in depth — no single layer is sufficient

Any individual security control can fail. Containers can be escaped. Firewalls can be misconfigured. Scanning rules can be bypassed. Pandora does not rely on any one layer.

The architecture stacks six independent layers, each capable of containing a threat even if the layers above it have been compromised:

1. **Immutable VM base** — the OS cannot be modified, so persistence and rootkits are not viable.
2. **OS sandboxing** — SELinux and container isolation constrain what the agent process can access, even within the VM.
3. **Agent firewall** — Pipelock scans all traffic and tool calls at the application layer, catching prompt injection, DLP violations, and policy-violating operations.
4. **Secret management** — credentials never enter the VM, so there is nothing to exfiltrate.
5. **Network isolation** — the VM sits on a dedicated VLAN with no direct routes to other segments.
6. **Cross-VLAN proxies** — all service access goes through a gateway that authenticates, enforces policy, and logs everything.

A compromised agent that escapes the Pipelock firewall still faces the container. One that escapes the container faces SELinux. One that escapes SELinux faces the immutable OS. One that escapes the VM faces the VLAN firewall. One that gets through the firewall faces the proxy gateway. At each layer, the attack surface narrows and the cost of exploitation increases.

### A dedicated machine, not a bolted-on sandbox

A common approach is to run agents in Docker containers or devcontainers on an existing development machine. This is insufficient for several reasons:

- **Shared kernel** — a container escape on the host machine gives access to everything: credentials, other projects, the user's session.
- **Shared network** — the container typically has the same network access as the host, or at least shares a bridge network that can be exploited.
- **Credential proximity** — SSH keys, cloud credentials, API tokens, and browser sessions are all on the same machine. A container escape away from exposure.
- **Mutable host** — the host OS is a general-purpose workstation. The agent's actions cannot be constrained to an immutable, rollbackable environment.

Pandora uses a dedicated virtual machine precisely to establish a hard boundary. The VM has its own kernel, its own network identity (on an isolated VLAN), and no access to the host's resources. The hypervisor boundary is the strongest isolation primitive available short of air-gapping.

### Immutability as a security primitive

Fedora Silverblue's immutable filesystem is not merely a convenience — it is a security control.

An agent that achieves code execution outside its sandbox cannot install a rootkit, modify system binaries, add a cron job to `/etc`, or tamper with PAM authentication. The entire base OS is a read-only OSTree deployment. If something does go wrong, `rpm-ostree rollback` restores a known-good state instantly.

This is defence against persistence. Even if an attacker compromises the agent and escapes the container, they cannot establish a foothold that survives a reboot or rollback.

### Secrets never enter the VM

This is perhaps the most consequential design decision. In a traditional setup, the agent needs API keys and tokens to interact with services. These credentials exist in environment variables, config files, or keychains on the same machine.

Pandora inverts this. The VM contains no credentials whatsoever. All authenticated operations are proxied through MCP servers that run outside the VM, hold credentials pulled from a vault, and expose only scoped tool interfaces.

The implications:

- **Nothing to exfiltrate** — even with full code execution inside the VM, there are no secrets to steal.
- **Fine-grained scoping** — the proxy can restrict a GitHub token's effective permissions to specific repositories and operations, regardless of the token's actual scope.
- **Audit trail** — every authenticated operation passes through a proxy that logs the full request and response.
- **Credential rotation** — rotating a secret does not require touching the VM at all.

The trade-off is latency and complexity. Every service interaction adds a network hop through the proxy. But for a security-focused deployment, this is an acceptable cost.

### Least privilege networking

The agent does not need access to the internet. It does not need access to internal services. It needs access to *specific resources* through *specific protocols* for *specific purposes*.

Pandora enforces this at the network layer. The VM sits on a VLAN with no default routes. Outbound traffic is limited to the intrusive proxy (for web access), the MCP proxy (for service access), and a local DNS resolver. Everything else is denied.

This is not defence against the agent specifically — it is defence against anything that might run in the VM, whether put there by the agent, by an exploit, or by a supply chain compromise. The network sees a locked-down host that can only communicate through inspected channels.

## Trade-offs

Pandora optimises for security at the cost of:

- **Latency** — every proxy hop adds milliseconds. For interactive use (Claude Code in a terminal), this is noticeable but tolerable. For high-throughput automated pipelines, it may need tuning.
- **Complexity** — six security layers, a proxy gateway, MCP servers, VLAN configuration, and IDS monitoring is not simple to set up or operate. This is an architecture for people who have decided the risk justifies the effort.
- **Agent capability** — a heavily sandboxed agent cannot do everything an unrestricted one can. It cannot browse the open web freely, cannot install arbitrary packages, cannot access arbitrary services. Tasks must be scoped to what the allowlists and proxies permit.
- **Operational overhead** — allowlists must be maintained, proxy policies updated, IDS rules tuned, vault credentials rotated. This is not a set-and-forget system.

These trade-offs are intentional. Pandora is not for every use case. It is for environments where the value of agent autonomy is high, and so is the cost of a security failure.

## Who This Is For

- Teams running AI agents against production codebases or infrastructure, where a compromised agent could cause real damage.
- Security-conscious organisations evaluating how to adopt AI agents without introducing unacceptable risk.
- Researchers and practitioners studying AI agent security, looking for a reference architecture to build on or critique.
- Anyone who has looked at their agent's tool permissions and thought "this has access to far too much."
