Asomiya is a classic **tree-walking interpreter** written in TypeScript. Each stage is a separate module with typed inputs and outputs, and nothing in the pipeline ever turns source text into JavaScript.

```
source text (UTF-8)
   │
   ▼  src/lexer/lexer.ts            code-point scanner, NFC-normalised names, line/column spans
Token[]
   │
   ▼  src/parser/parser.ts          recursive descent (statements) + Pratt (expressions)
Program (AST)
   │
   ├─▶ src/runtime/interpreter.ts   evaluator: step budget, call-depth, size and output limits
   │      output via host callbacks (write / readLine)
   │
   └─▶ src/python/translate.ts      the same program as Python
```

## Repository map

| Path | What's there |
| --- | --- |
| `src/language/` | Glossary (source of truth for keywords), keyword table, value-type names, version |
| `src/lexer/` | Unicode character classes, graphemes, the lexer |
| `src/parser/` | AST types, precedence table, the parser |
| `src/runtime/` | Values, scopes, display, built-ins, the interpreter, size limits |
| `src/errors/` | Diagnostic types, bilingual message catalogue, pretty-printer |
| `src/python/` | Python translation and its helper prelude |
| `src/cli/` | The `asomiya` command and REPL |
| `website/` | asomiya.codes: static generator, playground, lessons (EN + অসমীয়া) |
| `editors/vscode/` | The VS Code extension |
| `mcp/` | asomiya-mcp, the server for AI assistants |
| `docs/` | Spec, grammar, glossary, Roman spelling, errors, architecture |
| `tests/` | 440+ tests: unit, integration, Unicode, security, Python differential, website, MCP |

## Key design decisions

- **Unicode first.** The lexer walks code points; names and text are NFC-normalised; text length and indexing use grapheme clusters (`Intl.Segmenter`), so `ক্ষ` is one letter. Error positions always point at the user's original text.
- **Newlines end statements, inside braces only.** A bracket stack decides, so calls and lists can span lines without JavaScript-style semicolon surprises.
- **Control flow as data.** `execute()` returns a completion (`normal | break | continue | return`) instead of throwing.
- **Errors are data too.** Every diagnostic has a code and typed parameters; the message catalogue renders it in Assamese or English. The compiler enforces that every code has both.
- **The host is a parameter.** The interpreter only talks to the outside through `write` and `readLine`, which is what makes the playground, CLI, VS Code and MCP server possible with one engine.

Full details, including the checklist for adding a language feature: [docs/ARCHITECTURE.md](https://github.com/d43ash1sh/asomiya/blob/main/docs/ARCHITECTURE.md).
