# von-neumann: Initial Architecture and Research

Status: draft  
Date: December 5, 2026

## Concept and goals

`von-neumann` aims to turn freshly added compute into ready-to-run agent worker hosts with minimal manual intervention. Today, setting up a `guppi` machine relies on a self-install guide and host setup script that turn an already-configured Linux account into an always-on node. `von-neumann` takes that a step further across two complementary paths:

1. **Zero-touch network provisioning (bare metal, VMs, and clusters):** Add a physical PC, VM, Docker host, or Kubernetes cluster to the network, boot it (for example via PXE), and land on a base Linux environment with the core toolchain preconfigured (`mise`, Node.js, Git, GitHub CLI, OpenSSL 3, standalone VS Code CLI for `code agent host`, GitHub Copilot CLI, and `guppi`).
2. **Active phone-home self-bootstrapping:** Provide a central service that a newly booted node, script, or human operator can contact so an agent or bootstrap client can fetch an install manifest, finish configuring the machine, verify health, and enroll into the fleet.

## Architectural assessment

The overall direction is sound once you draw a sharp line between **deterministic provisioning** and **agent-driven onboarding**.

The [worker image trust proposal](worker-image-trust.md) describes how an agent can author the recipe without controlling that boundary: independent verification, human approval of the image digest, and per-instance enrollment.

### 1. Two-layer pipeline: deterministic substrate + optional agent last-mile

Do not use an AI agent to install the operating system, base packages, Tailscale, or system services. Everything required to reach a known-good baseline should stay declarative and reproducible:

```text
Stage 1: Deterministic substrate (repeatable, auditable, fast)
  OS / container image -> system libs -> unprivileged user -> base toolchain -> Tailscale / network

Stage 2: Enrollment and onboarding (API-driven or agent-assisted)
  Phone home to central service -> verify identity / approve node ->
  issue scoped credentials -> register assigned repos -> run health checks (probe/models)
```

- **Stage 1 (deterministic):** PXE with Ubuntu Autoinstall, cloud-init, Ignition, golden images (Packer, NixOS, or bootc), or pre-built OCI images. No token burn and no non-deterministic install failures.
- **Stage 2 (phone-home / agentic last-mile):** Useful in two specific scenarios:
  - **Existing, heterogeneous hosts** you do not want to wipe with PXE (a Mac mini, a workstation, or a non-standard Linux distro). An agent reading a central bootstrap manifest can adapt to local quirks such as an existing `nvm` setup or a missing OpenSSL 3 compatibility library.
  - **Post-boot verification and onboarding**, where the node enrolls with the central service, checks `guppi probe` and `guppi models`, registers assigned repositories, and reports ready.

### 2. Separate the node contract from the substrate driver

Physical PCs, VMs, Docker, and Kubernetes do not share a boot mechanism, so PXE should be one substrate driver rather than the core abstraction.

Define a single **worker node contract**—unprivileged user, required runtimes, standalone VS Code CLI (`code agent host`), `guppi`, and enrollment client—and implement it across targets:

- **Bare metal and VMs:** PXE + autoinstall/cloud-init, or pre-baked VM images running `guppi-host` and `guppi-serve` as systemd user services.
- **Docker and Kubernetes:** OCI images built from the same package definition, replacing systemd with a lightweight container supervisor (such as `s6-overlay` or `tini`) and pairing with persistent volumes (or pre-baking the ~700 MB VS Code server payload into the image to keep cold starts fast).

## Core gaps and security boundaries

These design problems shape the architecture more than PXE or image building itself and need explicit decisions before implementation.

### 1. Secret Zero and node enrollment

A freshly PXE-booted machine starts with zero trust. Serving reusable Tailscale auth keys or long-lived GitHub PATs over an unauthenticated LAN endpoint allows any device on the network to claim them.

Safer patterns to evaluate:
- Boot with zero standing secrets and use a short-lived, single-use join token—or hold new nodes in a pending queue until a human approves them in the central service.
- Join Tailscale with ephemeral, tag-scoped auth keys and strict ACLs so a worker can reach only the services it needs.
- Issue short-lived, revocable credentials after enrollment rather than baking static secrets into boot images.

### 2. GitHub App tokens vs. Copilot authentication

Moving repository cloning, push access, and GitHub Project board API calls off personal PATs onto a **GitHub App** with short-lived, repo-scoped installation tokens significantly reduces blast radius.

One constraint to design around early: `code agent host` and the GitHub Copilot CLI currently require user-licensed Copilot authentication rather than a GitHub App installation token. A fleet of worker nodes therefore has two distinct auth boundaries to manage:
- **Repository and board automation:** GitHub App installation tokens (short-lived, least-privilege).
- **Copilot runtime access:** Dedicated identity/licensing flow and secure token handling.

### 3. Least privilege beyond dropping root

Running agents and `guppi` services as a dedicated unprivileged user with no `sudo` is a clean baseline: Stage 1 runs privileged OS setup, creates the unprivileged worker account (with `loginctl enable-linger` on systemd hosts), and locks down the host before Stage 2 starts.

Dropping root alone does not protect credentials inside that user's home directory. On headless Linux today, `gh` stores tokens in plaintext (`~/.config/gh/hosts.yml`), and the AHP host token lives in `~/.eridanilabs/state/guppi/host/token`. If an agent runs untrusted repository builds or tests as the same Unix user, that code can read those files directly.

Mitigations to consider:
- Separate the credential broker (local HTTP/git credential proxy) from the workspace process boundary.
- Run repository builds and agent sessions inside a tighter sandbox (container per repo, microVM, or `bubblewrap`/namespace isolation) so workspace code never reads host-level tokens directly.

### 4. Central service scope and fleet ownership

Today, `guppi` assumes one machine owns a given repository at a time because its lock lives on local disk (`<git common dir>/guppi.lock`).

Once `von-neumann` makes adding nodes routine, the central service needs a clear boundary. Starting with a focused **bootstrap, enrollment, inventory, and repo-assignment service** (tracking which nodes exist, their health, and which repositories are assigned to them) fits `guppi`'s single-owner-per-repo model today while leaving room to integrate with distributed lease/coordination layers later.

## Open questions for next design rounds

1. **Trust and credentials:** How does a newly booted node prove its identity, obtain Tailscale membership, and handle GitHub App vs. Copilot auth without exposing tokens to untrusted build commands?
2. **Central service scope:** Should v1 stop at manifest delivery, enrollment, and repo assignment, or also manage fleet upgrades, heartbeats, and draining?
3. **First target substrate:** Which path delivers the most immediate value first—bare-metal/VM PXE + autoinstall, containerized workers (Docker/Kubernetes), or agent-assisted self-bootstrapping on existing machines?
