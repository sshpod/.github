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

## What is sshpod?

**sshpod** is a small, focused **Dev Container orchestrator** written in Rust for **Podman** development workspaces running **locally** or on an existing Linux host **over OpenSSH**.

Point it at any Git repository with a `devcontainer.json`, pick a `local` or `ssh` provider, and `sshpod` takes care of the rest: cloning or mounting the repo, building the image (Dockerfile, Dev Container Features, or single-file Compose), running lifecycle hooks and personal dotfiles, opening an interactive shell or OpenSSH relay, and forwarding ports back to your machine.

It is a lightweight alternative to DevPod for developers who only need local Podman and SSH targets—and a clean foundation for persistent remote workspaces used by both **humans** and **coding agents** (such as Codex, Claude Code, and OpenCode) so your laptop does not need to stay online.

> [!NOTE]
> **Early-stage / experimental (pre-1.0):** `sshpod` is actively evolving. APIs, configuration, and behavior may change before 1.0.

---

## Try it with the example workspace

The fastest way to see `sshpod` in action is with [`sshpod/test`](https://github.com/sshpod/test)—a ready-to-run Dev Container workspace that exercises rootless Podman, writable checkouts, lifecycle hooks, dotfiles, and an infrastructure toolchain (`mise`, Ansible, OpenTofu, `kubectl`, Helm, Vault, SOPS, Neovim).

### Install

Requires Linux with rootless **Podman**, **Git**, and **Rust 1.89+**:

```sh
cargo install sshpod
```

### Start the test workspace over SSH

Replace `your-ssh-alias` with an existing Linux host from your `~/.ssh/config` that has Git and rootless Podman installed:

```sh
# 1. Register your SSH host as a provider
sshpod provider add sandbox --type ssh --host your-ssh-alias

# 2. Clone the test repo on the host, build/start the container, and run setup hooks
sshpod up sshpod-test --provider sandbox --repo https://github.com/sshpod/test.git

# 3. Verify the workspace and open an interactive shell inside the container
sshpod exec sshpod-test --provider sandbox -- ./scripts/smoke
sshpod ssh sshpod-test --provider sandbox
```

### Or start it locally with Podman

```sh
git clone https://github.com/sshpod/test.git sshpod-test
cd sshpod-test

sshpod provider add local --type local
sshpod up sshpod-test --provider local
sshpod exec sshpod-test --provider local -- ./scripts/smoke
sshpod ssh sshpod-test --provider local
```

Inside the container, try the bundled checks (`mise run env`, `mise run ansible:check`, `mise run tofu:check`). When you're done:

```sh
sshpod down sshpod-test    # Stop the container (keeps state, checkout & volumes)
sshpod delete sshpod-test  # Remove the container (keeps your checkout & volumes)
```

---

## How it works

`sshpod` runs as a single binary on your machine and delegates container operations to **Podman** and remote transport to your **system `ssh` client** (reusing `~/.ssh/config`, keys, and `ProxyJump` directly).

```mermaid
flowchart LR
    subgraph Client["Your Machine"]
        CLI["sshpod CLI"]
        CFG["~/.config/sshpod/config.yaml"]
        SSHCFG["~/.ssh/config"]
        CLI --- CFG
        CLI -.-> SSHCFG
    end

    subgraph Local["Local Provider (--type local)"]
        LP["Rootless Podman"]
        LC["Persistent Workspace Container<br/>Bind-mounted checkout + volumes"]
        LP --> LC
    end

    subgraph Remote["SSH Provider (--type ssh)"]
        SSH["System OpenSSH"]
        RH["Existing Linux Host<br/>Git clone + Rootless Podman"]
        RC["Persistent Workspace Container<br/>Remote checkout + volumes"]
        SSH --> RH --> RC
    end

    CLI -- "local exec" --> LP
    CLI -- "OpenSSH transport" --> SSH
    CLI -. "sshpod forward<br/>127.0.0.1:LOCAL → REMOTE" .-> LC
    CLI -. "sshpod forward<br/>127.0.0.1:LOCAL → REMOTE" .-> RC
```

When you run `sshpod up`:

1. **Resolves provider & source** — Uses your local checkout on `local`, or clones a Git URL on `ssh` (positional URL with optional `--name`/`--ref`, `--repo`, or local `origin`).
2. **Discovers & parses `devcontainer.json`** — Follows the Dev Container spec search order, parses strict JSONC, validates properties, and resolves variables (`${localWorkspaceFolder}`, `${devcontainerId}`, `${localEnv:...}`, `${containerEnv:...}`).
3. **Prepares the image, Features, or Compose stack** — Pulls an `image`, builds a `Dockerfile` (`args`, `target`, `cacheFrom`, validated `options`), builds OCI/local Dev Container `features` (via optional `@devcontainers/cli`), or launches a single-file `dockerComposeFile` stack.
4. **Creates a fingerprinted container & runs hooks** — Records a SHA-256 fingerprint of creation settings and runs `initializeCommand` → `onCreateCommand` → `updateContentCommand` → `postCreateCommand` → personal `dotfiles` (if configured) → `postStartCommand` with checkpointed resumption if anything fails.
5. **Gives you interactive access & diagnostics** — Attach via `sshpod ssh` (with `--start` and one-time `--env`/`--env-file` overrides), run commands via `sshpod exec`, relay OpenSSH/Remote SSH editors via `sshpod ssh-config`, forward loopback ports via `sshpod forward`, inspect readiness/logs via `doctor --provider` / `check` / `logs`, or run a transactional `sshpod rebuild` with automatic rollback on failure.

---

## Key capabilities & scope

- **Persistent & resumable:** `down` preserves the container writable layer, checkout, and named volumes; `delete` removes only the container and binding.
- **Transactional rebuilds:** Detects creation-setting changes via SHA-256 fingerprinting and keeps the old container until the replacement succeeds.
- **Preflight & automation:** `doctor --provider`, `check`, `logs`, and `--output json` for clean troubleshooting and scripting.
- **OpenSSH, editors & forwarding:** `sshpod forward` for loopback TCP ports, plus `sshpod ssh-config` (with opt-in `--forward-agent`) for OpenSSH clients and Remote SSH editors.
- **Personal dotfiles & hands-off Git:** Optional personal dotfiles installer; never copies private keys, rewrites Git config, or hijacks your SSH agent behind your back.

| In scope | Deliberately out of scope |
| --- | --- |
| Local Linux Podman & existing Linux hosts over OpenSSH | VM/cloud provisioning, Kubernetes, Docker runtime |
| `devcontainer.json` images, Dockerfiles, Features, single-file Compose & lifecycle hooks | Generic provider plugin ecosystems, multi-file Compose |
| Workspace lifecycle, shells, `exec`, OpenSSH relay, TCP forwarding, preflight & recovery | IDE management, SSH reimplementation, agent orchestration |

External tools such as **tmux**, **Herdr**, and **Moch** remain responsible for terminal sessions and coding-agent workflows.

---

## Repositories & links

| Resource | Description |
| --- | --- |
| [Documentation (`www.sshpod.com`)](https://www.sshpod.com) | Guides, CLI reference, Compose, OpenSSH, dotfiles, and troubleshooting |
| [`sshpod/sshpod`](https://github.com/sshpod/sshpod) | Core Rust CLI, `devcontainer` parser, and Podman/SSH orchestrator |
| [`sshpod/www`](https://github.com/sshpod/www) | VitePress documentation website source |
| [`sshpod/test`](https://github.com/sshpod/test) | Ready-to-run example & test Dev Container workspace |
| [Architecture Guide](https://github.com/sshpod/sshpod/blob/main/docs/architecture.md) | Module layout, state checkpoints, recovery, and testing strategy |
| [Changelog](https://github.com/sshpod/sshpod/blob/main/CHANGELOG.md) | Release history and recent changes |
| [Crates.io (`sshpod`)](https://crates.io/crates/sshpod) | Published Rust crate |
| [Issues](https://github.com/sshpod/sshpod/issues) | Bug reports, questions, and discussion |

## License

`sshpod` is released under the [BSD-3-Clause](https://github.com/sshpod/sshpod/blob/main/LICENSE) license.
