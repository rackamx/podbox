# podbox

Sandboxed development shells powered by Podman.

Run AI coding agents (Claude Code, Codex, Gemini CLI) or any dev workflow inside a container, where they have sudo and can install whatever they need — without touching your host system. Your project files are bind-mounted in, so changes to your code are real, but everything else (installed packages, system config) is ephemeral and discarded on exit.

## Requirements

- Python 3.11+
- [Podman](https://podman.io/)

## Quick start

```sh
# From any project directory:
podbox
```

On the first run, podbox will:
1. Create a default global config at `~/.config/podbox/config.toml`
2. Build a container image with common dev tools (gcc, git, node, python, uv, vim, jq, ripgrep, claude-code, codex, gemini-cli, ...)
3. Drop you into a bash shell inside the container, with your current directory mounted at the same path

## How it works

- Your **current directory** is always bind-mounted read-write at the same path inside the container.
- A user matching your host **UID/GID** is created inside the container with passwordless sudo.
- **`--userns=keep-id`** is used so file ownership works correctly with rootless podman.
- Images get a **deterministic tag** (`podbox:<image>-<hash>`). The hash covers the global config content and the image name. Directories sharing the same image name reuse the same image. Editing the global config triggers an automatic rebuild. Runtime settings in `.podbox.toml` (mounts, env, extra_flags) do not affect the image.

## Configuration

### Global config: `~/.config/podbox/config.toml`

Auto-created on first run. Defines named images with a base image, packages, and install commands.

```toml
default_image = "default"

forward_env = [
    "ANTHROPIC_API_KEY",
    "OPENAI_API_KEY",
    "GEMINI_API_KEY",
    "GOOGLE_API_KEY",
]

[images.default]
base = "debian:trixie"
packages = [
    "bash", "ca-certificates", "curl", "git", "less",
    "openssh-client", "procps", "sudo",
    "nodejs", "npm", "python3", "python3-pip", "python3-venv",
    "build-essential", "gdb",
    "vim", "nano", "jq", "wget", "unzip", "zip",
    "man-db", "htop", "ripgrep", "fd-find",
    "tmux", "strace", "file",
]
install_commands = [
    "npm install -g @anthropic-ai/claude-code",
    "npm install -g @openai/codex",
    "npm install -g @google/gemini-cli",
    "curl -LsSf https://astral.sh/uv/install.sh | sh",
]

[images.minimal]
base = "debian:trixie"
packages = ["bash", "ca-certificates", "curl", "git", "sudo"]
install_commands = []
```

| Field           | Description                                                      |
|-----------------|------------------------------------------------------------------|
| `default_image` | Image name used when no `.podbox.toml` or `--image` is specified |
| `forward_env`   | Host environment variables forwarded into the container (only if set) |
| `[images.*]`    | Named image definitions (see above)                              |

The package manager is auto-detected from the base image name: `apt` for debian/ubuntu, `dnf` for fedora/centos/rhel.

### Local config: `.podbox.toml` (per-project, TOML)

Place a `.podbox.toml` file in your project directory to customize the container for that project.

```toml
image = "default"

# Paths relative to $HOME to mount into the container
mounts_rw = [".claude", ".claude.json", ".codex", ".gemini"]
mounts_ro = [".ssh"]

[env]
EDITOR = "vim"

extra_flags = ["--device", "/dev/fuse"]
```

| Field         | Description                                                        |
|---------------|--------------------------------------------------------------------|
| `image`       | Name of an image defined in the global config                      |
| `mounts_rw`   | Paths relative to `$HOME` to mount read-write. Missing sources produce a warning and are skipped. |
| `mounts_ro`   | Paths relative to `$HOME` to mount read-only.                     |
| `[env]`       | Environment variables to set inside the container                  |
| `extra_flags` | Additional flags passed directly to `podman run`                   |

Generate a template with `podbox --init`.

## CLI flags

| Flag                  | Description                                      |
|-----------------------|--------------------------------------------------|
| `--rebuild`           | Force rebuild of the image (removes old first)    |
| `--init`              | Create a `.podbox.toml` template in the current dir |
| `--config`            | Print the global config path (creates default if missing) |
| `--dry-run`           | Print the `podman run` command without executing  |
| `--show-containerfile`| Print the generated Containerfile                 |
| `--list`              | List available image names from the global config |
| `--image NAME`        | Override the image for this run                   |

Any arguments after the flags are passed as the command to run inside the container (default: interactive bash shell).

## Examples

```sh
# Enter a sandboxed shell in the current project
podbox

# Force a rebuild after changing the global config
podbox --rebuild

# See what podman command would be run
podbox --dry-run

# Inspect the generated Containerfile
podbox --show-containerfile

# Create a per-project .podbox config
podbox --init

# Find / edit the global config
vim "$(podbox --config)"

# List available images
podbox --list

# Use a specific image for this run
podbox --image minimal

# Run a one-off command instead of an interactive shell
podbox python3 -c "print('hello')"
```
