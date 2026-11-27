**asomiya-mcp** is an [MCP](https://modelcontextprotocol.io) server that lets Claude, ChatGPT, VS Code Copilot, Cursor and other AI apps **write, check, run and explain** Asomiya, with a playground right in the chat. Without it, AI models often guess Asomiya keywords wrong; with it, they read a tested guide and run their code before showing it.

## Install

Node.js 20+ is needed.

**Claude Code**
```bash
claude mcp add asomiya -- npx -y asomiya-mcp
```

**Claude Desktop:** download `asomiya-<version>.mcpb` from [Releases](https://github.com/d43ash1sh/asomiya/releases) and double-click it, or add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "asomiya": { "command": "npx", "args": ["-y", "asomiya-mcp"] }
  }
}
```

**VS Code (Copilot agent mode)**
```bash
code --add-mcp '{"name":"asomiya","command":"npx","args":["-y","asomiya-mcp"]}'
```

**Cursor, Windsurf, Goose and others:** a stdio server with command `npx` and arguments `-y asomiya-mcp`.

Then ask: *"Teach me loops in Asomiya"*, *"Write a program in Assamese that checks whether a number is even"*, or *"Translate this Python to Asomiya"*.

## What the AI gets

| Tool | What it does |
| --- | --- |
| `run_asomiya` | Runs a program; returns output, or the error with code, line and message. Takes input lines for `সোধা`. |
| `check_asomiya` | Finds spelling and syntax errors without running. |
| `asomiya_to_python` | Shows the program in Python (same output). |
| `lookup_keyword` | Looks up keywords and built-ins in Assamese, English letters or English. |
| `explain_error` | Explains an error code (`P013`, `R007`…) with a fix. |

It also provides the guide (`asomiya://guide`), all docs and examples as resources, and two prompts: `teach_asomiya` and `translate_to_asomiya`.

## Safety

Programs run in the bundled interpreter with the same limits as everywhere else (see [[Security Model]]). The server reads no files, makes no network requests, collects nothing, and has no runtime dependencies.

AI apps that read the web can also use [asomiya.codes/llms.txt](https://asomiya.codes/llms.txt). More: [asomiya.codes/ai](https://asomiya.codes/ai/) · [mcp/README.md](https://github.com/d43ash1sh/asomiya/blob/main/mcp/README.md)
