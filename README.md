# aily-local

A local MCP bridge service. Exposes local filesystem, shell, and dev workflows to a remote AI agent over the MCP **Streamable HTTP** protocol — a hardened, production-tuned fork of [ailycode-mcp](https://github.com/Nyaecho/ailycode-mcp).

## Why this fork

Built from real-world usage running a remote agent against a local Windows machine. It keeps the original's clean tool surface while adding the reliability and safety that only show up under sustained use:

- **Streamable HTTP** single endpoint (`POST /mcp`) instead of SSE, with 4-protocol version negotiation.
- **15 dev tools** for local workflows (see below).
- **Pluggable auth** — `pin` / `header` header trust / `none`, multi-user support.
- **Terminal consent gate** — high-risk calls (absolute path, sensitive files, webfetch) pause and ask the operator seated at the local terminal before executing.
- **Structured logging & concurrency control** — bounded tools + bash, queueing, busy errors, health endpoint exposing live watermarks.

## Features

- MCP Streamable HTTP transport (`POST /mcp`, `GET /health`, `GET /`)
- 15 local tools + `auth` tool
- PWD boundary as a hard wall (cannot be bypassed by consent)
- Config file (`ailycode.config.json`) or env vars (`AILYCODE_CONFIG`)
- Async-first I/O: search / list / file ops never block the event loop
- Windows & POSIX support

## Tools

`auth`, `local_bash`, `local_file_read`, `local_file_write`, `local_file_edit`, `local_diff`, `local_apply_patch`, `local_list_dir`, `local_glob`, `local_search_files`, `local_webfetch`, `local_git_status`, `local_git_diff`, `local_todo_write`, `local_todo_read`, `local_ask_user`

## Quick start

```bash
npm install
node server.js          # or: npm start
```

By default the server listens on `0.0.0.0:9527`. Point your MCP client at `http://<host>:9527/mcp`.

On first boot a random 32-char PIN is printed to the console. The AI agent calls the `auth` tool with that PIN (unless `auth.mode` is `header` or `none`).

## Configuration

Copy `ailycode.config.example.json` to `ailycode.config.json` and edit, or pass `AILYCODE_CONFIG=<path>`. Every key is optional. Precedence: built-in defaults < config file < environment variables.

Key sections: `server`, `auth`, `log`, `concurrency`, `security`, `compatibility`, `tools`. See the example file for inline comments on every option.

## Security model

- **PWD is a hard boundary** — every path operation is resolved and enforced inside it. Crossing it is always denied, never bypassable by consent.
- **Absolute paths** and **sensitive files** (`.env`, `*.pem`, `*.key`, `id_rsa`, `*secret*`, `*token*`) trigger a terminal confirmation from the operator.
- **`local_bash` runs arbitrary shell** — only give the agent shell access if you trust it.

## Project layout

```
lib/
├── auth.js                 # pluggable auth (pin / header / none)
├── config.js               # config loading + validation
├── logger.js               # structured logger with redaction
├── terminal.js             # shared terminal + serial queue
├── security/
│   ├── consent.js          # terminal consent gate
│   ├── guard.js            # declarative path-review layer
│   ├── pwd.js              # PWD boundary (hard wall)
│   └── sensitive.js        # sensitive-file patterns
├── streamable-http/
│   └── transport.js        # MCP Streamable HTTP transport
├── tools/                  # 15 tool implementations
└── util/                   # glob, html, proc, concurrency, ...
server.js                   # entry point
```

## Deployment references

See [USAGE.md](USAGE.md) for a Chinese walkthrough of real-world deployment, operational lessons, and the specific optimizations made on top of the original project.

## License

MIT
