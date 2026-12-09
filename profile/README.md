<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="sshpod — Podman development workspaces, locally or over SSH" src="./assets/banner-light.svg" width="760">
  </picture>
</p>

<p align="center">
  <a href="https://www.sshpod.com"><img src="https://img.shields.io/badge/docs-www.sshpod.com-0B6FD1" alt="Documentation"></a>
  <a href="https://github.com/sshpod/sshpod/actions/workflows/ci.yml"><img src="https://github.com/sshpod/sshpod/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://codecov.io/github/sshpod/sshpod"><img src="https://codecov.io/github/sshpod/sshpod/graph/badge.svg?token=29EBUDHTAW" alt="codecov"></a>
  <a href="https://crates.io/crates/sshpod"><img src="https://img.shields.io/crates/v/sshpod.svg" alt="Crates.io"></a>
  <a href="https://github.com/sshpod/sshpod/blob/main/LICENSE"><img src="https://img.shields.io/crates/l/sshpod.svg" alt="License"></a>
</p>

---

**sshpod** is a small, focused **Dev Container orchestrator** written in Rust for rootless **Podman** workspaces running **locally** or on an existing Linux host **over OpenSSH**.

Point it at any Git repository with a `devcontainer.json`—`sshpod` handles cloning or mounting, building images (Dockerfile, Features, or single-file Compose), lifecycle hooks, dotfiles, interactive shells, OpenSSH relay, and port forwarding. Designed for persistent workspaces used by both **humans** and **coding agents**.

> [!NOTE]
> **Early-stage (pre-1.0):** APIs, configuration, and behavior may change before 1.0. Get started at [www.sshpod.com](https://www.sshpod.com/quick-start) or try the [`sshpod/test`](https://github.com/sshpod/test) workspace.

## How it works

`sshpod` runs as a single binary on your machine and delegates containers to **Podman** and remote transport to your **system `ssh` client** (reusing `~/.ssh/config`, keys, and `ProxyJump` directly).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
    <img alt="sshpod architecture: single Rust CLI orchestrating local rootless Podman or remote Linux hosts over system OpenSSH, with TCP port forwarding" src="./assets/architecture-light.svg" width="760">
  </picture>
</p>

- **Standard Dev Containers:** Supports `devcontainer.json` images, Dockerfiles, build-time Features, single-file Compose, and checkpointed lifecycle hooks.
- **Persistent & safe:** `down` keeps state and volumes; transactional `rebuild` uses SHA-256 fingerprinting with automatic rollback.
- **OpenSSH & editors:** Loopback TCP forwarding (`sshpod forward`), Remote SSH host entries (`sshpod ssh-config`), and optional personal dotfiles.
- **Focused scope:** Local Podman and existing Linux SSH hosts only—no VM/cloud provisioning, Kubernetes, Docker runtime, or remote agent to install.

## Repositories & links

| Resource | Description |
| --- | --- |
| [Documentation (`www.sshpod.com`)](https://www.sshpod.com) | Install, Quick Start, CLI reference, Compose, OpenSSH, dotfiles & troubleshooting |
| [`sshpod/sshpod`](https://github.com/sshpod/sshpod) | Core Rust CLI, `devcontainer` parser, and Podman/SSH orchestrator |
| [`sshpod/www`](https://github.com/sshpod/www) | VitePress documentation website source |
| [`sshpod/test`](https://github.com/sshpod/test) | Ready-to-run example & test Dev Container workspace |
| [Architecture Guide](https://github.com/sshpod/sshpod/blob/main/docs/architecture.md) | Module layout, state checkpoints, recovery, and testing strategy |
| [Crates.io](https://crates.io/crates/sshpod) · [Changelog](https://github.com/sshpod/sshpod/blob/main/CHANGELOG.md) · [Issues](https://github.com/sshpod/sshpod/issues) | Published crate, release history, and issue tracker |

## License

Released under the [BSD-3-Clause](https://github.com/sshpod/sshpod/blob/main/LICENSE) license.
