# Gambit

**An open source coding agent for the terminal.** Gambit reads and edits your code, runs commands, and hands work to other agents, with the model you choose. It is one program of less than 20 MB, for Linux, macOS and Windows.

[Docs](https://gambit-docs.vercel.app) · [Source](https://github.com/gambit-agent/Gambit) · [Releases](https://github.com/gambit-agent/Gambit/releases/latest) · [Report a problem](https://github.com/gambit-agent/Gambit/issues)

## Install

Linux, macOS and WSL:

```bash
curl -fsSL https://raw.githubusercontent.com/gambit-agent/gambit/main/install | bash
```

Windows PowerShell (needs [Git](https://git-scm.com/downloads/win)):

```powershell
irm https://raw.githubusercontent.com/gambit-agent/gambit/main/install.ps1 | iex
```

Homebrew:

```bash
brew install gambit-agent/tap/gambit-agent
```

Scoop:

```powershell
scoop bucket add gambit https://github.com/gambit-agent/scoop-bucket
scoop install gambit/gambit
```

Then run `gambit` in your project and use `/connect` to add a provider.

In a folder you trust, Gambit edits files and runs commands without asking. Press `Shift+Tab` to change that.

## Why Gambit

- **Any model.** OpenRouter, OpenAI, Anthropic, Amazon Bedrock and more, or your own computer with LM Studio or Ollama.
- **Many agents.** Start one on the side, or a team that shares a list of tasks.
- **Undo that includes files.** `Esc Esc` takes back your last message and what Gambit changed because of it.
- **Costs in view.** See what every conversation, agent and model has cost, and set a limit.

Coming from Claude Code? `/import` brings what you have.

MIT licensed. [Contributions are welcome](https://github.com/gambit-agent/Gambit/blob/main/CONTRIBUTING.md).
