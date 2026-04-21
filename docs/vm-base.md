# VM Base - Fedora Silverblue

The foundation of Pandora is a Fedora Silverblue VM, chosen for its immutable filesystem, atomic updates, and container-first workflow.

## Why Silverblue

- **Immutable root.** `/` and `/usr` are read-only, mounted via OSTree. An agent cannot tamper with the base system.
- **Atomic rollback.** If anything goes wrong, `rpm-ostree rollback` reverts to the previous deployment instantly. Previous deployments are selectable from the GRUB menu.
- **SELinux enforcing** out of the box. Podman containers automatically get `container_t` context with unique MCS labels.
- **Container-native.** The expected workflow is Flatpak for GUI apps, Toolbox/Distrobox for CLI tools, and Podman for everything else. This aligns perfectly with isolating the agent runtime.

## Filesystem Layout

```
/           → read-only (OSTree)
/usr        → read-only (OSTree)
/etc        → writable (configuration)
/var        → writable (runtime state, data)
/var/home   → writable (user home, symlinked from /home)
/sysroot    → read-only (since Fedora 37)
```

The agent can only write to `/var` and `/etc`. The OS binaries, libraries, and system configuration under `/usr` are untouchable.

## Package Management Strategy

The guiding principle is **keep the Silverblue base completely clean**. No rpm-ostree layering for development tooling.

| Method | Use for | Requires reboot |
|---|---|---|
| Userspace version managers (fnm, etc.) | Language runtimes (Node.js, Python, etc.) | No |
| Podman containers | Isolated workloads, services | No |
| Flatpak | GUI applications (future: computer-use agent) | No |
| rpm-ostree install | Only kernel modules, system daemons | Yes — use sparingly |

## Claude Code Installation

Claude Code runs directly on the host, with Node.js managed in userspace via [fnm](https://github.com/Schniz/fnm). Nothing is layered onto the immutable base.

### 1. Install fnm

```bash
curl -fsSL https://fnm.vercel.app/install | bash
```

This installs the `fnm` binary to `~/.local/share/fnm` and adds a shell hook to `~/.bashrc` (or `~/.zshrc`). Restart your shell or `source ~/.bashrc`.

### 2. Install Node.js

```bash
fnm install --lts
fnm use --lts
fnm default $(fnm current)   # set as default for new shells
```

Verify:
```bash
node --version
npm --version
which node   # should be ~/.local/share/fnm/aliases/default/bin/node
```

### 3. Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:
```bash
claude --version
which claude   # should be under ~/.local/share/fnm/...
```

### Why this approach

- **No rpm-ostree layering** — the Silverblue base stays clean. No reboot needed. No dependency conflicts on upgrades.
- **No container indirection** — Claude Code has full system access (Podman, systemctl, etc.) without needing `distrobox-host-exec` workarounds.
- **Fully userspace** — everything lives under `~/.local/share/fnm`. Easy to wipe and reinstall.
- **The VM is the security boundary** — not the Node.js installation method. Network isolation, Pipelock, and MCP proxies handle containment.

## Hardening Considerations

- **secureblue** — a hardened Silverblue derivative worth evaluating. Adds: disabled unprivileged user namespaces for unconfined SELinux, hardened_malloc, removed suid-root binaries, USBGuard, blacklisted unused kernel modules, disabled ptrace.
- **Automatic updates** — rpm-ostree can be configured for unattended base image updates via `rpm-ostreed-automatic.timer`.
- **Minimal layering** — every rpm-ostree layered package increases the attack surface and complicates upgrades. Keep the base as clean as possible.

## VM Configuration

TODO: Document hypervisor-level settings:
- CPU/memory allocation
- Virtual disk configuration (thin provisioned, snapshots)
- Virtual network interface (attached to isolated VLAN)
- No shared folders with host (or strictly read-only project mount)
- No clipboard sharing
- TPM 2.0 virtual device (if needed for measured boot)
