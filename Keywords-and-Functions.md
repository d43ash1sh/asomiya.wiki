Every word Asomiya understands. These tables are generated from the interpreter's own glossary, so they always match the current release.

> **Spelling in English letters:** the first spelling is the one used in the docs; every other spelling listed works too. Roman keywords are lower-case only, so `Jodi` can still be a variable name. Full rules: [Roman spelling guide](https://github.com/d43ash1sh/asomiya/blob/main/docs/ROMAN.md).

## Keywords

| Assamese | English letters | Also accepted | Meaning | Status |
| --- | --- | --- | --- | --- |
| `ধৰা` | `dhora` | `dhara` | variable declaration | stable |
| `কোৱা` | `kowa` | `kuwa` `kua` `koa` | print a line | stable |
| `যদি` | `jodi` | `zodi` `jadi` | if | stable |
| `নহ'লে` | `nohole` | `noh'le` `nohle` `nhole` `nahole` `nahale` | else | stable |
| `যেতিয়ালৈকে` | `jetialoike` | `zetialoike` `jetiyaloike` `zetiyaloike` `jetialoke` | while loop | provisional |
| `প্ৰতিটো` | `protito` | `pratito` `protitu` | for-each loop (প্ৰতিটো নাম তালিকা মাজত) | provisional |
| `মাজত` | `majot` | `majat` `maajot` `majhot` | ends the list part of a for-each loop | provisional |
| `ফাংচন` | `fangchon` | `phangchon` `fanchon` | function declaration | provisional |
| `ঘূৰাইদিয়া` | `ghuraidiya` | `ghuraidia` | return from a function | provisional |
| `ৰখা` | `rokha` | `rakha` | break out of a loop | stable |
| `আগবাঢ়া` | `aagbara` | `agbara` `agobara` `aagbaara` `agbarha` | skip to the next loop iteration | provisional |
| `সঁচা` | `xosa` | `xocha` `hosa` `sosa` `socha` `sacha` | boolean true | stable |
| `মিছা` | `misa` | `micha` `misha` | boolean false | stable |
| `খালী` | `khali` | `khaali` | null | stable |
| `আৰু` | `aru` | `aaru` | logical AND | stable |
| `বা` | `ba` | `baa` | logical OR | stable |
| `নহয়` | `nohoy` | `nohoi` `nahoy` | logical NOT | stable |

**Status.** *stable* words won't change. *provisional* words work and are documented, but a more natural Assamese word may replace them; if one changes, the old spelling keeps working as an alias for at least one release. Have a better word? See [[Contributing|Contributing#help-with-the-words]].

## Built-in functions

| Assamese | English letters | What it does |
| --- | --- | --- |
| `দৈৰ্ঘ্য(…)` | `doirghyo(…)` | Length of a text or list |
| `প্ৰকাৰ(…)` | `prokar(…)` | The type of a value, as text |
| `সংখ্যা(…)` | `xonkhya(…)` | Text → number (`খালী` if it is not a number) |
| `পাঠ(…)` | `path(…)` | Any value → text |
| `পূৰ্ণাংক(…)` | `purnanko(…)` | Drops the decimal part |
| `সংযোজন(…)` | `xonjojon(…)` | Adds a value to the end of a list |
| `সোধা(…)` | `xudha(…)` | Asks a question and reads one line of input |

## Values

| Type | Examples |
| --- | --- |
| number | `৪২`, `42`, `৩.৫` |
| text | `"নমস্কাৰ"` — double quotes; length counts whole letters, so `দৈৰ্ঘ্য("নাম")` is `২` |
| boolean | `সঁচা` / `xosa`, `মিছা` / `misa` |
| list | `[১, ২, ৩]`, indexed from `০` |
| null | `খালী` / `khali` |
| function | declared with `ফাংচন` / `fangchon` |

Why each word was chosen: [Keyword glossary](https://github.com/d43ash1sh/asomiya/blob/main/docs/KEYWORDS.md).
