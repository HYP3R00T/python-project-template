# Developer Setup

This page documents the day-to-day development workflow for contributors who are already working in a repository created from this template.

The primary path is **Dev Container-first** for consistent environments across contributors.

## Prerequisites

- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

## Recommended Setup (Dev Container)

1. Open the repository folder in VS Code.
2. Select **Reopen in Container** when prompted.
3. If no prompt appears, run **Dev Containers: Reopen in Container** from Command Palette.
4. Wait for container setup to finish.

The container setup installs the template's development tools. Follow the [project initialization steps](from-template.md#initialize-the-python-project) to create the Python manifest and manage your project's dependencies.

## Pre-commit Hooks

In an activated mise shell, entering the repository can install the hooks. If they are missing, install them manually:

```bash
prek install
```

???+ tip "Warm up hooks"
    Run `prek run --all-files` after hook installation. This can download hook environments and rewrite files. Review any changes it makes.

## Daily Commands

Use these commands from the repository root:

```bash
prek run --all-files
uvx zensical build --clean
```

CI runs the Prek repository checks. Add a test command to your project's CI once you have [set up testing](../testing/index.md).

## Optional: Local Setup Without Dev Container

If you are not using Dev Containers, use the fallback local setup path in [Create a New Repository from This Template](from-template.md).

For local tooling details, see [Resources](../resources.md).

## Related

- [Create a New Repository from This Template](from-template.md)
- [Resources](../resources.md)
- [Authoring Documentation](../contributing/authoring-documentation.md)
- [Naming Conventions](../contributing/naming-conventions.md)
- [Documentation Principles](../contributing/documentation-principles/index.md)
