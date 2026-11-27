Install with `npm install -g asomiya` (Node.js 20+). Source files use the `.asom` extension.

```
asomiya run <file> [options]      run a program
asomiya python <file> [options]   print the same program in Python
asomiya [repl] [options]          start the REPL (default)
asomiya --version | --help

Options:
  -l, --lang <as|en>   language for error messages (default: as)
  --ascii-digits       always print numbers with 0-9
  --assamese-digits    always print numbers with ০-৯
  --max-steps <n>      execution step budget, 0 = unlimited (default: 10000000)
  --max-depth <n>      maximum function call depth (default: 500)
```

**Exit codes:** `0` success, `1` the program had an error, `2` usage error or unreadable file.

## The REPL

A complete statement runs when you press Enter. An open `{` or `(` waits for more lines, and `সোধা` reads the next line you type.

| Command | Effect |
| --- | --- |
| `.সহায়` / `.help` | show help |
| `.বাতিল` / `.cancel` | discard an unfinished multi-line input |
| `.প্ৰস্থান` / `.exit`, Ctrl+D | quit |
| Ctrl+C | quit immediately, even mid-program |

There is no arrow-key history, on purpose: line editors redraw the line with column arithmetic that doesn't match how terminals draw Assamese, which garbles the screen.

## Assamese in the terminal

Most terminals can't join Assamese letters perfectly (ক্ষ may look split). The program is still correct. For the nicest output, use the [[Playground]] or the [[VS Code Extension]], which has its own output panel.
