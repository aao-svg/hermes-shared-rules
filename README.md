# Hermes 共享规范

一组可独立安装的 Hermes Agent Skills。只同步公开规范，不同步各实例的配置、凭据、记忆或会话。

| Skill | 用途 |
| --- | --- |
| [通用工作区规范](skills/workspace-conventions/SKILL.md) | 工作区分类、命名、初始化、文档组织及归属验证 |

## 安装

在需要使用规范的 Hermes 实例上执行，先确认当前是目标 profile。使用命名 profile 时，可在 `hermes` 后加 `-p PROFILE`，将 `PROFILE` 替换为实际名称。

```bash
hermes skills install https://raw.githubusercontent.com/aao-svg/hermes-shared-rules/main/skills/workspace-conventions/SKILL.md
```

先运行 `hermes skills install --help` 可确认当前版本支持直接安装 `SKILL.md` 的 HTTP(S) 链接。这里只安装 Skill，不会创建工作区或更改工作区根目录。目标实例自行确认实际根目录和可用的项目管理接口。

## 验证

在目标 profile 中运行 `hermes skills list`，确认 `workspace-conventions` 已安装并启用。在聊天中做一次只读演练：

```text
/workspace-conventions 规划一个用于记录研究笔记的工作区。给出分类、显示名、目标路径及必要文件；只给方案，不创建或修改文件。若根目录尚未确定，请使用占位符。
```

应规划 `notes` 分类、`Notes: <English Name> (<中文说明>)` 格式的显示名，以及 `README.md`、`RULES.md`、`IDEA.md` 三个文件。Skill 按需加载，不是程序级强制规则。仅在一轮对话中阅读仓库，不等同于安装。

## 更新与固定版本

跟踪 `main` 的实例可以在审阅仓库变更后执行：

```bash
hermes skills update workspace-conventions
```

推送不会立即更新实例。Hermes 默认跳过已在本地编辑过的安装副本。需要多台实例使用完全相同的内容时，在初次安装链接中用完整提交 SHA 替换 `main`；更新会重新读取原安装链接，不会自动从固定 SHA 切换到新版本。

项目边界见 [IDEA.md](IDEA.md)。本仓库采用 [MIT 许可证](LICENSE)。
