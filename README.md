<div align="center">

# Claude Code with Ollama 🦙 - Template

This repo is a project template which runs Claude Code inside a VS Code - Dev Container and uses local LLM models powered by Ollama (aka no API token bills 🤓).

</div>

---

## 🏁 Quick Start
```bash
# 1. Clone this repo to your machine as your project template.

# 2. Use VS Code to open the project.

# 3. Change base image and add your project dependencies in the following file.
.devcontainer/Dockerfile

# 4. Point the ANTHROPIC_BASE_URL in the following file to your Ollama server's address. If you run Ollama locally, just leave it as is.
.devcontainer/devcontainer.json

# 5. Update the name of the LLM model you want to use in the follwoing file.
.claude/settings.json

# 6. Start the dev container
Command Palette > Dev Containers: Reopen in Container

# 7. Open a terminal inside the dev container and run
claude

# Happy coding with Claude Code!
```

## 📚 Claude Code Configuration Scopes
Claude Code's configuration files have the following precedences:


| Precedence | Location | In this repo |
| --- | --- | --- |
| 1 (highest) | `/etc/claude-code/managed-settings.json ` | Added to the docker image as defined in `.devcontainer/Dockerfile` file |
| 2 | `~/.claude/` | Preserved in a docker volume as configured in `.devcontainer/devcontainer.json` |
| 3 | `.claude/` | Come within this repo |

- Official documentation: https://code.claude.com/docs/en/settings#configuration-scopes

## 📖 Documents to Dig Further
- What files does Claude Code use: https://code.claude.com/docs/en/claude-directory#ce-claude-md
- Extend Claude Code's ability: https://code.claude.com/docs/en/features-overview#claude-md