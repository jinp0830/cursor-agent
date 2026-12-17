# Cursor Agent

在 [OhMyGame](https://github.com/WhiteTowerAI/ohmygame) 里把 Cursor CLI（`cursor-agent`）当作编程智能体使用。

## 安装插件

在 OhMyGame 界面打开 **Plugins › Discover** 搜索安装，或在命令行运行：

```bash
omg plugin add jinp0830/cursor-agent
```

## 它做了什么

插件通过 `omg-plugin.json` 向 OhMyGame 注册一个 `Cursor` 编程智能体（agent id：`cursor`，驱动：`acp`）。发起对话时，OhMyGame 会启动本机的：

```bash
cursor-agent acp
```

即 Cursor CLI 自带的 Agent Client Protocol 服务（stdio + JSON-RPC 2.0）。配置完成后，可在 **Settings › Agents**、对话智能体切换菜单或 CLI（`omg chat agents` / `omg chat send --agent cursor`）中使用 Cursor 直接读写项目文件、执行命令，并选择 Cursor 提供的模型。

## 准备 Cursor CLI

macOS / Linux / WSL：

```bash
curl https://cursor.com/install -fsS | bash
```

Windows（PowerShell）：

```powershell
irm 'https://cursor.com/install?win32=true' | iex
```

安装后确认：

```bash
cursor-agent --version
```

如果 `cursor-agent` 不在默认 `PATH` 中，可以在 OhMyGame 的 **Settings › Agents** 指定可执行文件路径，或运行 `omg chat program cursor <绝对路径>`（也支持通过环境变量 `OMG_CURSOR` 覆盖）。

## 登录

```bash
cursor-agent login
```

OhMyGame 的 **Settings › Agents** 会显示 Cursor 的安装与登录指引；插件本身不含任何凭据，登录状态由 Cursor CLI 保存在本机。

## 说明

- 纯声明式 OhMyGame v3 插件（仅包含 `omg-plugin.json`），不运行任何插件脚本代码。
- 凭据完全由本机 Cursor CLI 自行保管，不经过插件。
- 本地校验可用 `omg plugin check .`；发布新版本可使用 `omg plugin publish .`。
