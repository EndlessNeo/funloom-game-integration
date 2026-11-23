# Funloom 自定义模式游戏接入SDK引导Skill

[English](README.md)

这个仓库提供一个用于接入 Funloom 自定义模式的 AI 助手引导 Skill。它不是安装到游戏里的 SDK，也不是游戏运行时依赖。

这个 Skill 会先检查你的 Web 或 H5 游戏项目，帮助你判断游戏是运行在 Funloom 自定义模式中，还是部署在自己的站点或服务器上。然后根据运行方式选择正确的接入路径：Funloom 托管游戏使用 Hosted SDK 2.0，外部部署游戏使用 Browser/Server SDK 和 OpenAPI。

即使你不熟悉 SDK，也可以让助手逐步引导你完成玩家身份、Funloom 道具与钱包、充值、AI、Webhook、部署、错误处理和测试等接入工作。

## Codex

仓库根目录就是 Codex Skill。

安装：

```powershell
git clone https://github.com/EndlessNeo/funloom-game-integration.git "$env:USERPROFILE\.codex\skills\funloom-game-integration"
```

在 Codex 中使用：

```text
$funloom-game-integration
```

## Claude Code

Claude Code 版本位于：

```text
claude/funloom-game-integration
```

将该目录复制到 Claude skills 目录：

```text
~/.claude/skills/funloom-game-integration
```

然后让 Claude Code 在接入任务中使用 `funloom-game-integration`。

## DeepSeek Harness

仓库根目录也可以作为 DeepSeek Harness Skill 使用。将仓库安装到用户级或项目级 Skill 目录。

Windows PowerShell：

```powershell
git clone https://github.com/EndlessNeo/funloom-game-integration.git "$env:USERPROFILE\.dsh\skills\funloom-game-integration"
```

macOS/Linux：

```bash
git clone https://github.com/EndlessNeo/funloom-game-integration.git "$HOME/.dsh/skills/funloom-game-integration"
```

项目级安装时，将仓库克隆到项目根目录下的 `.dsh/skills/funloom-game-integration`。安装完成后，在 DeepSeek Harness 中按 Skill 名称启用或调用 `funloom-game-integration`。

## 开始前需要准备什么

- 准备好要接入的 Web/H5 游戏项目路径或代码仓库。
- 先确认游戏准备在哪里运行。如果不确定，可以让助手先检查项目并解释两种接入方式。
- 如果游戏会上传到 Funloom 自定义模式中运行，通常不需要外部游戏的 `appId` 或 `appSecret`。
- 如果游戏会部署在自己的站点或服务器上，需要先在 Funloom 平台开发者模式中创建外部游戏，并获取该游戏的 `appId` 和一次性 `appSecret`。

## 重要说明

- 这个仓库提供的是接入指导，不会替代 Funloom SDK，不会自动创建游戏账号，也不会自动部署你的游戏。
- 不要把 `appSecret`、Webhook 密钥、支付密钥或模型服务商密钥放进浏览器代码或提交到 Git。外部游戏的敏感凭据只能放在服务端或 Serverless 环境。
- 已确认使用 Funloom 托管模式后，不要再为平台已经提供的能力套用外部游戏的 OAuth、绑定或 OpenAPI 流程。
- 助手会先检查你的实际游戏项目，再提出具体技术问题或建议新增数据库表，不需要你一开始就回答抽象的 SDK 问题。

## 语言

- English：[README.md](README.md)
- 简体中文：当前文件
