# Contributing

Pandora is in its early design phase. Contributions to the architecture, documentation, and eventually implementation are welcome.

## What's Useful Right Now

The project is currently a set of design documents, not running code. The most valuable contributions at this stage are:

- **Challenging assumptions** — if you see a threat we haven't considered, a layer that's weaker than described, or a design decision that doesn't hold up, open an issue.
- **Resolving open questions** — the docs contain several open design questions (gateway hosting, IDS selection, MCP transport, etc.). If you have experience with these tools or patterns, your input is valuable.
- **Expanding the threat model** — the threat table in [architecture.md](docs/architecture.md) covers the primary concerns but is not exhaustive. Real-world attack scenarios, especially against AI agents specifically, are useful additions.
- **Implementation** — as the project moves from design to implementation, contributions of configuration, scripts, and tooling will be needed.

## How to Contribute

1. **Open an issue first** for anything non-trivial. This is a security-focused project — changes to the architecture should be discussed before implemented.
2. **Fork and branch** — work on a feature branch and submit a pull request.
3. **Keep docs accurate** — if your change affects the architecture, update the relevant documentation.

## Style

- British English throughout (colour, organisation, defence, etc.).
- Docs are written in plain Markdown with no build tooling.
- Favour clarity over formality. Write for someone who understands security but may not know this specific architecture.
- Diagrams use ASCII art or Mermaid where helpful.

## Scope

Pandora is specifically about **isolating AI agents**. Contributions should relate to:

- VM and OS hardening for agent workloads
- Agent-level sandboxing and firewall controls
- Network isolation patterns for untrusted workloads
- Secret management in zero-trust agent architectures
- Threat modelling for autonomous AI systems

General-purpose security tooling, unrelated infrastructure automation, or AI/ML topics outside agent containment are out of scope.

## Licence

By contributing, you agree that your contributions will be licensed under the [BSD 2-Clause Licence](LICENSE).
