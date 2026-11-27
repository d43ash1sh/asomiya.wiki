Asomiya is designed so that **running a stranger's program is safe**: a shared playground link, a `.asom` file from the internet, or code an AI just wrote.

## What a program can do

Only two things: **print** (`কোৱা`) and **read a line of input** (`সোধা`). There is no file access, no network, no `eval`, and no way to reach the host (JavaScript, Node.js or the browser page).

## Limits

| Risk | Protection | Error |
| --- | --- | --- |
| Infinite loops | Step budget (10 million steps, `--max-steps`) | R008 |
| Deep recursion | Call-depth limit (500, `--max-depth`) | R009 |
| Deeply nested code | Parser nesting limit (256) | P010 |
| Huge text or lists | 10 million characters / 1 million items | R019 |
| Runaway output | 1 million characters where output is kept in memory (playground, MCP, VS Code, `runSource`) | R022 |
| Hidden code (Trojan Source) | Bidi and invisible controls rejected in text and comments | L008 |
| Terminal escape sequences | Same; diagnostics show control characters as visible symbols | L008 |
| Look-alike names | ZWJ/ZWNJ only allowed after Assamese characters | |
| Script injection in the playground | Output inserted as text, never HTML; strict Content Security Policy | |

A program can still print anything made of visible characters, and keep the CPU busy until the step budget runs out (about a second).

## The website

- Strict Content Security Policy: only the site's own scripts (plus Google Analytics), no inline script, and no network requests except Analytics page views.
- The playground runs code in a Web Worker. Share links carry code in the URL fragment, which never reaches a server, and are never run automatically.

## The project

- GitHub Actions are pinned by commit hash with least-privilege permissions; marketplace publishing needs a maintainer's approval.
- `main` needs a reviewed pull request; release tags can only be created by the owner.
- npm releases need the maintainer's two-factor authentication.

## Report a vulnerability

Please report privately through [GitHub's private vulnerability reporting](https://github.com/d43ash1sh/asomiya/security/advisories/new), not in a public issue. We aim to reply within a week and will credit you unless you prefer otherwise. Scope and rules: [asomiya.codes/join](https://asomiya.codes/join/#security) · [SECURITY.md](https://github.com/d43ash1sh/asomiya/blob/main/SECURITY.md).
