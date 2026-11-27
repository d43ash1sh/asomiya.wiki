Every error Asomiya can report has a code, a message in **Assamese and English**, and points at the exact line and column. This page lists them all (43 codes); each code links to the full entry with the Assamese message and an example.

```
চলোৱাৰ সময়ৰ ভুল [R001]: "খ" নামৰ কোনো চলক ঘোষণা কৰা হোৱা নাই (প্ৰথমে "ধৰা খ = …" লিখক)
  --> program.asom:2:10
  |
2 | কোৱা(ক + খ)
  |        ^
```

Choose the language with `--lang as|en` in the terminal, or the **EN / অ** switch in the playground. AI assistants can call the `explain_error` tool of [[asomiya-mcp|AI-Assistants]] for a fix.

## Lexical errors (L)

Problems reading the characters: unclosed text, unknown symbols, hidden control characters.

| Code | Message (English) |
| --- | --- |
| [`L001`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#l001) | Unexpected character "@" (U+0040) |
| [`L002`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#l002) | Unterminated string — a closing " is required on the same line |
| [`L003`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#l003) | Unterminated block comment — a closing */ is required |
| [`L004`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#l004) | Invalid escape sequence "\q". Allowed: \n \t \r \" \\ |
| [`L005`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#l005) | A number cannot mix Assamese and ASCII digits: ১2 |
| [`L006`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#l006) | Malformed number: ১২ক |
| [`L007`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#l007) | Combining mark "া" (U+09BE) has no base letter before it |
| [`L008`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#l008) | Invisible control character U+202E is not allowed in text or comments (it can make code look different from what runs) |

## Syntax errors (P)

The words are fine but the sentence structure is not: missing brackets, misplaced keywords.

| Code | Message (English) |
| --- | --- |
| [`P001`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p001) | Expected ")" but found "২" |
| [`P002`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p002) | Expected an expression but found end of input |
| [`P003`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p003) | Invalid assignment target — only a variable or a list element may appear left of "=" |
| [`P004`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p004) | "ৰখা" (break) can only be used inside a loop |
| [`P005`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p005) | "ঘূৰাইদিয়া" (return) can only be used inside a function |
| [`P006`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p006) | Duplicate parameter "ক" |
| [`P007`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p007) | Expected a line break or ";" after the statement, but found "খ" |
| [`P008`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p008) | Expected a variable name but found "=" |
| [`P009`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p009) | "যদি" is a reserved keyword and cannot be used as a name |
| [`P010`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p010) | Program is nested too deeply: more than 256 levels of brackets or blocks |
| [`P011`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p011) | "আগবাঢ়া" (continue) can only be used inside a loop |
| [`P012`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p012) | Cannot translate to Python: Python allows at most 20 loops inside each other |
| [`P013`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#p013) | Write the list before "মাজত": প্ৰতিটো ফল <list> মাজত { … } |

## Runtime errors (R)

The program is valid but something went wrong while running it. R008, R009, R019 and R022 are the safety limits.

| Code | Message (English) |
| --- | --- |
| [`R001`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r001) | Undefined variable "খ" (declare it first with "ধৰা") |
| [`R002`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r002) | "ক" is already declared in this scope |
| [`R003`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r003) | Cannot apply "-" to text and number |
| [`R004`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r004) | Division by zero |
| [`R005`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r005) | Cannot call a value of type number |
| [`R006`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r006) | "যোগ" expects 2 argument(s) but got 1 |
| [`R007`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r007) | A condition must be a boolean (সঁচা/মিছা) but got number |
| [`R008`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r008) | Execution step limit of 10000000 exceeded — possible infinite loop |
| [`R009`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r009) | Maximum call depth of 500 exceeded — possible infinite recursion |
| [`R010`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r010) | Index 3 is out of range for length 3 |
| [`R011`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r011) | An index must be a whole number but got ০.৫ |
| [`R012`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r012) | Cannot index into a value of type number |
| [`R013`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r013) | Cannot apply unary "-" to text |
| [`R014`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r014) | Argument 1 of "দৈৰ্ঘ্য" must be text or list but got number |
| [`R015`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r015) | Input is not available here |
| [`R016`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r016) | Text values are immutable; build a new text instead |
| [`R017`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r017) | Operands of "আৰু" must be boolean but got number |
| [`R018`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r018) | Nesting too deep: the interpreter ran out of stack space; reduce the recursion depth |
| [`R019`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r019) | List is too long — the maximum length is 1000000 |
| [`R020`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r020) | "দৈৰ্ঘ্য" is a built-in and cannot be reassigned (declare your own with "ধৰা") |
| [`R021`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r021) | "প্ৰতিটো" can only loop over a list or text, but got number |
| [`R022`](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md#r022) | The program printed too much output — the maximum is 1000000 characters; check for a loop that never ends |

Source: [docs/ERRORS.md](https://github.com/d43ash1sh/asomiya/blob/main/docs/ERRORS.md), generated from the interpreter's message catalogue.
