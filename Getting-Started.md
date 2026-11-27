There are three ways to run Asomiya. Pick one; they all run the same interpreter.

## 1. In the browser (no install)

Open **[asomiya.codes/playground](https://asomiya.codes/playground/)**, pick an example and press **▶ Run** (or Ctrl/⌘ + Enter). Nothing is sent to a server. See [[Playground]].

## 2. In the terminal

Requires [Node.js](https://nodejs.org) 20 or newer.

```sh
npm install -g asomiya
```

Save this as `hello.asom`:

```
কোৱা("নমস্কাৰ, অসম!")
```

Run it:

```sh
asomiya run hello.asom
```

```
নমস্কাৰ, অসম!
```

Start the interactive prompt (REPL) and type code line by line:

```sh
asomiya
```

> **`asomiya: command not found`?** You installed without `-g`. Run `npm install -g asomiya`, or use `npx asomiya` once.

More in [[Command Line]].

## 3. In your editor

Install **Asomiya** from the Extensions view in VS Code (Marketplace) or Cursor / Windsurf / VSCodium (Open VSX). Open a `.asom` file and press ▶. See [[VS Code Extension]].

## No Assamese keyboard?

Write in English letters. Every keyword has several accepted spellings:

```
dhora nam = "Oxom"
kowa("Nomoskar,", nam)
```

Programs in English letters print numbers as `0-9`; programs in Assamese script print `০-৯`. The full spelling rules are in the [Roman spelling guide](https://github.com/d43ash1sh/asomiya/blob/main/docs/ROMAN.md).

## Next

- [[Language Tour]]: the whole language on one page
- [Quick start lesson](https://asomiya.codes/learn/) on the website, with **Try it** buttons
