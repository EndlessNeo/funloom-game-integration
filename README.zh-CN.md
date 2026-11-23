# Funloom 游戏接入 Skill

[English](README.md)

这个仓库提供用于将 Web 和 H5 游戏接入 Funloom 的 AI 助手 Skill。它会根据游戏的运行位置，将 Funloom 托管的 Advanced Custom Game 路由到 Hosted SDK 2.0，将部署在外部站点或服务器上的游戏路由到 Browser/Server SDK 与 OpenAPI 流程。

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

## 注意事项

- 不要将 app secret、webhook secret、支付密钥或模型服务商密钥放入浏览器代码或提交到 Git 历史。
- 外部游戏接入应从 Funloom 平台开发者模式开始，由创建者获取外部游戏的 `appId` 和一次性 `appSecret`。Hosted Advanced Custom Game 不需要这些外部游戏凭据。
- 助手应先检查目标游戏项目，再提出详细的实现问题。

## 语言

- English：[README.md](README.md)
- 简体中文：当前文件
