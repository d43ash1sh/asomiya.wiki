Every Asomiya program can be shown as a Python program that prints **exactly the same output**, byte for byte, and stops with an error where Asomiya would. It's the bridge to a "real-world" language once a learner is ready.

| Where | How |
| --- | --- |
| Playground | the **Python** button: side by side, updated as you type; copy or download `program.py` |
| Terminal | `asomiya python hello.asom` |
| VS Code | **Show in Python**, or **Asomiya: Save Python Version As…** |
| Library | `toPython(parse(source))` |

```
ধৰা দাম = ১২০
কোৱা("মুঠ:", দাম * ৩)
```

```python
দাম = 120.0
print("মুঠ:", text(দাম * 3.0))
```

## Why helper functions?

Python behaves differently from Asomiya in a few places:
- Python prints `3.0` where Asomiya prints `৩`.
- `-7 % 3` is `2` in Python but `-১` in Asomiya.
- Python counts `ক্ষ` as three characters.

Where that matters, the translation calls a small helper (like `text(…)`) included at the top of the file. Everywhere else it's plain Python.

## How we know it's right

The test suite generates **thousands of random programs**, runs each in Asomiya and in Python, and compares the output. Any difference fails the build.
