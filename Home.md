<p align="center">
  <img src="https://raw.githubusercontent.com/d43ash1sh/asomiya/main/editors/vscode/images/icon.png" width="96" alt="Asomiya logo">
</p>

<h1 align="center">অসমীয়া · Asomiya</h1>

<p align="center"><b>A programming language in Assamese.</b><br>
Write real programs in অসমীয়া script, or in English letters the way you type Assamese in chats.</p>

<p align="center">
  <a href="https://asomiya.codes/playground/"><b>▶ Try it in your browser</b></a> ·
  <a href="https://asomiya.codes">Website</a> ·
  <a href="https://www.npmjs.com/package/asomiya">npm</a> ·
  <a href="https://marketplace.visualstudio.com/items?itemName=asomiya.asomiya">VS Code</a> ·
  <a href="https://doi.org/10.5281/zenodo.24426148">DOI</a>
</p>

---

```
ধৰা নাম = "অসম"
যদি (দৈৰ্ঘ্য(নাম) > ১) {
    কোৱা("নমস্কাৰ,", নাম)
}
```

```
dhora nam = "Oxom"
jodi (doirghyo(nam) > 1) {
    kowa("Nomoskar,", nam)
}
```

Both are the same program. Keywords, built-in functions, numbers (`১০ + ২০` prints `৩০`) and every error message are in Assamese, with an English option for messages.

## Start here

| I want to… | Go to |
| --- | --- |
| Try it in 30 seconds, no install | [Playground](https://asomiya.codes/playground/) |
| Install it and run my first program | [[Getting Started]] |
| Learn the whole language quickly | [[Language Tour]] |
| Look up a keyword or built-in | [[Keywords and Built-ins]] |
| Understand an error like `R001` | [[Error Codes]] |
| Code in VS Code, Cursor or VSCodium | [[VS Code Extension]] |
| Let Claude, ChatGPT or Copilot write Asomiya | [[AI Assistants]] |
| Use Asomiya inside my own app | [[JavaScript API]] |
| See my program in Python | [[Python Export]] |

## For contributors

| | |
| --- | --- |
| [[Architecture]] | How the lexer, parser and interpreter fit together |
| [[Security Model]] | What untrusted programs can and cannot do |
| [[Contributing]] | Setup, ground rules, and how to propose better Assamese words |
| [[Release Process]] | How a version gets to npm, the marketplaces and Zenodo (maintainers) |
| [[Roadmap]] | What's next, and where help is wanted |
| [[FAQ]] | Common questions |

## At a glance

- **Two scripts, one language.** Assamese script or English letters, with several accepted spellings per word (`kowa`, `kuwa`, `kua`).
- **Helpful bilingual errors.** A code, a message in Assamese or English, and a pointer to the exact spot. Typos get a hint: `kowaa` → *did you mean `kowa`?*
- **A real language.** Variables, conditions, loops, for-each, functions, recursion, closures, lists and input.
- **Safe for other people's code.** No file or network access; loops, recursion, memory and output are limited.
- **Runs everywhere.** Browser playground, terminal (Node.js 20+), VS Code, AI assistants, and as a library.
- **Well tested.** 440+ tests on Linux, macOS and Windows, including thousands of random programs checked against their Python translation.

## Project

Asomiya is free and open source under the [MIT License](https://github.com/d43ash1sh/asomiya/blob/main/LICENSE), made in Assam by [the team on the Community page](https://asomiya.codes/community/). If it helps you or your students, you can [buy the maintainer a coffee ☕](https://buymeacoffee.com/debashishbordoloi007).
