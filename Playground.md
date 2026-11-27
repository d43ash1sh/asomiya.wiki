**[asomiya.codes/playground](https://asomiya.codes/playground/)** runs the real interpreter in your browser, in a background worker. Nothing is sent to a server.

![The Asomiya playground](https://raw.githubusercontent.com/d43ash1sh/asomiya/main/website/screens/playground.png)

## What's in it

| Feature | How |
| --- | --- |
| Run | **▶ Run**, or Ctrl/⌘ + Enter. **Stop** ends a long run. |
| Examples | The menu at the top left: the same programs as the [`examples/`](https://github.com/d43ash1sh/asomiya/tree/main/examples) folder |
| Input for `সোধা` | The **Input** box: one answer per line |
| Error language | **EN / অ** next to Output |
| Digit style | **Auto / ০-৯ / 0-9** |
| Python view | **Python** shows the same program in Python, updated as you type; copy or download it as `program.py` |
| Share | **Share** copies a link that carries the program in the address (`#code=…`). Opening a link shows the program but never runs it until you press Run. |
| Keywords | The **Keywords** panel inserts any keyword or built-in |

## On a phone

- The toolbar fits on one row, with Run always at the top.
- When you tap the editor, a **quick-key bar** appears above the keyboard with `{ }`, `( )`, `" "`, `=`, `+` and the common keywords. `{ }` opens an indented block, and the brackets and quotes put the cursor between them.
- Keywords switch to English letters automatically if your program is written that way.
- After **Run**, the page scrolls to the output.

## Limits

To keep your tab responsive, a program stops with an error after 10 million steps (R008), 500 nested calls (R009), 10 million characters of text or 1 million list items (R019), or 1 million characters of output (R022). See [[Security Model]].

Your program is saved in your browser, so it's still there when you come back.
