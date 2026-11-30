# Create a New Repository from This Template

This guide explains how to create your own repository from this template and complete first-time bootstrap.

## Prerequisites

- GitHub account with permission to create repositories
- Git installed locally
- [Docker](https://docker.com/) installed and running
- [Visual Studio Code](https://code.visualstudio.com)
- [VS Code Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

## Create Your Repository

1. Open the template repository on GitHub.
2. Select **Use this template**.
3. Choose an owner and repository name.
4. Select visibility (public or private).
5. Create the repository.

## Clone and Enter the Project

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

## Recommended: Open in Dev Container

1. Open the repository in VS Code:

```bash
code .
```

1. When prompted, select **Reopen in Container**.
2. If no prompt appears, run the command palette action:
   **Dev Containers: Reopen in Container**.
3. Wait for container setup to complete.

The Dev Container installs the template's development tools automatically.

## Alternative: Local Setup (without Dev Container)

For local development, install mise, activate it in your shell, and review the repository's mise configuration before trusting it. From the repository root, run:

```bash
mise trust mise.toml
mise install
```

## Initialize the Python Project

Run `uv init` from your new repository's root to create `pyproject.toml`. Set the project metadata and Python requirement, then run `uv sync` to create the environment and lockfile. Add runtime and development dependencies as your project needs them. See the [testing guide](../testing/index.md) for pytest and coverage setup.

## Install Git Hooks

```bash
prek install
```

## First Project Customization Checklist

- Update docs metadata in `zensical.toml`:
    - `site_name`
    - `site_description`
    - `repo_name`
    - `repo_url`
    - `site_author`
- Replace placeholder content in `README.md`.
- Adapt the public documentation under `website/` and the internal development guidance under `docs/` for your project.

## Verify Your Setup

Run the baseline checks once after bootstrap:

```bash
prek run --all-files
uvx zensical build --clean
```

## Next Steps

- Continue with [Developer Setup](index.md) for day-to-day development workflows.
- Review [Resources](../resources.md) for official tool and standards links.
