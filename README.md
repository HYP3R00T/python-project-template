<div align="center">
<h1>python-project-template</h1>
<p>
	<a href="https://hyp3r00t.github.io/python-project-template/">
		<img alt="Docs" src="https://img.shields.io/badge/docs-online-0A66C2?style=for-the-badge" />
	</a>
	<a href="https://github.com/sponsors/HYP3R00T">
		<img alt="Sponsor" src="https://img.shields.io/badge/sponsor-GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" />
	</a>
	<a href="LICENSE">
		<img alt="License" src="https://img.shields.io/badge/license-MIT-1F883D?style=for-the-badge" />
	</a>
</p>

<p>A Python tooling template with a Dev Container, repository checks, and a documentation site.</p>

</div>

## Features

- 🌍 Platform-independent development with Dev Containers
- 🧩 Host isolation: no local Python/toolchain setup required
- ⚙️ Auto bootstrap on container create (`scripts/setup.sh`)
- 🛠️ Runtime + task management with `mise`
- ⚡ Python tooling with `uv`, `ruff`, and `ty`
- ✅ Repository checks in CI with Prek
- 🔒 Pre-commit + commit-msg hooks with Conventional Commit support
- 🔁 Dependabot automation for dependencies and GitHub Actions
- 🤖 Repository guidance in `AGENTS.md`
- 📚 Docs pipeline with `zensical` + GitHub Pages deploy

## Quick Start (Dev Container)

Prerequisites: Docker + VS Code with the Dev Containers extension.

```bash
# Clone the template
git clone https://github.com/HYP3R00T/python-project-template.git

# Enter the project folder
cd python-project-template

# Open in VS Code
code .
```

Run **Dev Containers: Reopen in Container** from the VS Code Command Palette. The container installs the template's development tools.

After creating your own repository from the template, run `uv init` from its root to create the Python project. Add a test suite and run it in CI when your project is ready for testing.

## Formatting and linting

From the repository root in a shell with mise activated, install the development tools and Git hooks:

```bash
mise trust mise.toml
mise install
prek install
```

Use any editor. For format on save, configure it to run the repository's tools, such as Tombi for TOML, Ruff for Python, rumdl for Markdown, and Biome for web files. The tool configuration files in the repository define the shared rules.

To run the same file checks as CI from the command line:

```bash
prek run --all-files
```

If a hook rewrites a file, review the diff, stage the updated file, and retry the commit. Fix any remaining diagnostics before retrying.
