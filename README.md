# aily-local

一个本地 MCP 桥接服务。通过 MCP **Streamable HTTP** 协议，把本地文件系统、shell 和开发工作流暴露给远程 AI agent——这是对 [ailycode-mcp](https://github.com/Nyaecho/ailycode-mcp) 做了生产级加固与调优的 fork。

## 为什么有这个 fork

源自真实使用经历：用远程 agent 操控一台本地 Windows 机器。在保留原版简洁工具面之余，补上了只有长期使用才会暴露出来的可靠性与安全性问题：

- **Streamable HTTP** 单端点（`POST /mcp`）替代 SSE，支持 4 种协议版本协商。
- **15 个开发工具**用于本地工作流（见下文）。
- **鉴权可插拔**——`pin` / `header` 头信任 / `none`，支持多用户。
- **终端确认闸门**——高风险调用（绝对路径、敏感文件、webfetch）会暂停，由坐在本地终端前的操作者当面决策后才执行。
- **结构化日志与并发控制**——工具与 bash 各自有上限、排队、忙时错误，健康检查端点暴露实时水位。

## 功能特性

- MCP Streamable HTTP 传输层（`POST /mcp`、`GET /health`、`GET /`）
- 15 个本地工具 + `auth` 工具
- PWD 边界是不可绕过的硬墙
- 配置文件（`ailycode.config.json`）或环境变量（`AILYCODE_CONFIG`）
- 全异步 I/O：搜索 / 列表 / 文件操作不阻塞事件循环
- 支持 Windows 与 POSIX

## 工具列表

`auth`、`local_bash`、`local_file_read`、`local_file_write`、`local_file_edit`、`local_diff`、`local_apply_patch`、`local_list_dir`、`local_glob`、`local_search_files`、`local_webfetch`、`local_git_status`、`local_git_diff`、`local_todo_write`、`local_todo_read`、`local_ask_user`

## 快速开始

```bash
npm install
node server.js          # 或：npm start
```

默认监听 `0.0.0.0:9527`。把 MCP 客户端指向 `http://<host>:9527/mcp`。

首次启动会在控制台打印一个随机生成的 32 位 PIN。AI agent 需要用这个 PIN 调用 `auth` 工具（除非 `auth.mode` 设为 `header` 或 `none`）。

## 配置说明

把 `ailycode.config.example.json` 复制为 `ailycode.config.json` 后编辑，或通过 `AILYCODE_CONFIG=<路径>` 指定。每个键都可省略。优先级：内置默认值 < 配置文件 < 环境变量。

主要配置节：`server`、`auth`、`log`、`concurrency`、`security`、`compatibility`、`tools`。示例文件中对每个选项都有行内注释说明。

## 安全模型

- **PWD 是硬边界**——每个路径操作都会被解析并强制限定在其内部。越界一律拒绝，任何方式都无法绕过。
- **绝对路径**与**敏感文件**（`.env`、`*.pem`、`*.key`、`id_rsa`、`*secret*`、`*token*`）会触发操作者的终端确认。
- **`local_bash` 可执行任意 shell**——只有充分信任该 agent 时才授予 shell 权限。

## 项目结构

```
lib/
├── auth.js                 # 可插拔鉴权（pin / header / none）
├── config.js               # 配置加载与校验
├── logger.js               # 结构化日志（自动脱敏）
├── terminal.js             # 共享终端 + 串行队列
├── security/
│   ├── consent.js          # 终端确认闸门
│   ├── guard.js            # 声明式路径审查层
│   ├── pwd.js              # PWD 边界（硬墙）
│   └── sensitive.js        # 敏感文件匹配规则
├── streamable-http/
│   └── transport.js        # MCP Streamable HTTP 传输层
├── tools/                  # 15 个工具实现
└── util/                   # glob、html、proc、concurrency 等
server.js                   # 入口文件
```

## 部署参考

真实部署中的走查、运维经验，以及在原项目之上做出的具体优化，见 [USAGE.md](USAGE.md)（中文使用经历与优化总结）。

## 许可证

MIT