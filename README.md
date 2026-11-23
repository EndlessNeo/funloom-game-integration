# Funloom Custom Mode Game Integration SDK Guide Skill

[简体中文](README.zh-CN.md)

This repository provides an AI assistant guide for connecting web and H5 games to Funloom custom mode. It is a guidance skill, not an SDK package that runs inside your game.

The skill first checks the target game project and helps determine whether the game will run inside Funloom custom mode or on your own site/server. It then guides the appropriate integration path: Hosted SDK 2.0 for Funloom-hosted games, or Browser/Server SDK and OpenAPI for externally deployed games.

It can guide you through player identity, Funloom items and wallet, recharge, AI, webhooks, deployment, error handling, and testing without requiring you to understand every SDK detail in advance.

## Codex

The repository root is the Codex skill.

Install with:

```powershell
git clone https://github.com/EndlessNeo/funloom-game-integration.git "$env:USERPROFILE\.codex\skills\funloom-game-integration"
```

Use in Codex:

```text
$funloom-game-integration
```

## Claude Code

The Claude Code version is in:

```text
claude/funloom-game-integration
```

Install by copying that folder into your Claude skills directory:

```text
~/.claude/skills/funloom-game-integration
```

Then ask Claude Code to use `funloom-game-integration` for the integration task.

## DeepSeek Harness

The repository root is also a DeepSeek Harness skill. Install it into the user-level or project-level skill directory.

Windows PowerShell:

```powershell
git clone https://github.com/EndlessNeo/funloom-game-integration.git "$env:USERPROFILE\.dsh\skills\funloom-game-integration"
```

macOS/Linux:

```bash
git clone https://github.com/EndlessNeo/funloom-game-integration.git "$HOME/.dsh/skills/funloom-game-integration"
```

For a project-local installation, clone the repository into `.dsh/skills/funloom-game-integration` at the project root. Then enable or invoke `funloom-game-integration` from DeepSeek Harness by its skill name.

## Language

- English: this file
- 简体中文: [README.zh-CN.md](README.zh-CN.md)

## Before You Start

- Prepare the local path or repository of the web/H5 game you want to connect.
- Decide where the game will run. If you are not sure, let the assistant inspect the project and explain the two options first.
- If the game will run inside Funloom custom mode, you normally do not need an external-game `appId` or `appSecret`.
- If the game will run on your own site or server, create an external game in Funloom developer mode and obtain its `appId` and one-time `appSecret`.

## Important Notes

- This repository provides integration guidance. It does not replace the Funloom SDK, create a game account, or deploy your game automatically.
- Do not put `appSecret`, webhook secrets, payment keys, or model provider keys in browser code or Git history. External-game secrets belong on the server or serverless side.
- Do not use the external-game OAuth, binding, or OpenAPI flow for capabilities already provided by a confirmed Funloom-hosted game.
- The assistant should inspect your actual game project before asking detailed technical questions or proposing new database tables.
