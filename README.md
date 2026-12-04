# Cursor Agent

在 OhMyGame 里把 Cursor CLI 当作代码 agent 使用。

## 它做了什么

插件向 OhMyGame 注册一个 `Cursor` agent（runtime id: `agent.personal.cursor-agent.cursor`）。运行对话时，OhMyGame 会启动本机的：

```
cursor-agent acp
```

即 Cursor CLI 自带的 Agent Client Protocol 服务（stdio + JSON-RPC 2.0），因此对话里可以直接让 Cursor 读写项目文件、执行命令，并能在模型列表里看到 Cursor 提供的模型。

## 准备 Cursor CLI

Windows（PowerShell）：

```powershell
irm 'cursor.com/install?win32=true' | iex
```

macOS / Linux / WSL：

```bash
curl cursor.com/install -fsS | bash
```

安装后确认：

```bash
cursor-agent --version
```

## 登录

```bash
cursor-agent login
```

OhMyGame 的 agent 状态里会显示 Cursor 的登录状态；未登录时可点该状态旁的动作，它执行的就是 `cursor-agent login`。

## 说明

- 插件申请的能力只有一项：`processes: ["cursor-agent"]`，即只允许启动这个可执行文件。
- 插件按项目启用：在想用 Cursor 的项目里开启它，并批准该能力。
- 插件本身不含任何凭据，登录状态由 Cursor CLI 自己保存在本机。
