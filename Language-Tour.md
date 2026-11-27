The whole language on one page. Every example below was run with the real interpreter; the output is shown underneath. Each one works the same in English letters; see the last section.

## Variables and printing

```
ধৰা নাম = "অসম"
ধৰা বছৰ = ২০২৬
কোৱা("নমস্কাৰ,", নাম)
কোৱা(বছৰ + ১)
```
```
নমস্কাৰ, অসম
২০২৭
```

- `ধৰা` declares a variable; after that, `নাম = …` changes it.
- `কোৱা(…)` prints its arguments separated by spaces, then a new line.
- Statements end at a new line, `;`, or the danda `।`.
- Comments: `// to the end of the line` and `/* block */`.

## Conditions

```
ধৰা নম্বৰ = ৭৫
যদি (নম্বৰ >= ৮০) {
    কোৱা("A")
} নহ'লে যদি (নম্বৰ >= ৬০) {
    কোৱা("B")
} নহ'লে {
    কোৱা("C")
}
```
```
B
```

Conditions must be `সঁচা` (true) or `মিছা` (false); there is no "truthiness". Combine them with `আৰু` (and), `বা` (or), `নহয়` or `!` (not).

## Loops

```
ধৰা ক = ১
যেতিয়ালৈকে (ক <= ৩) {
    কোৱা(ক, "বাৰ")
    ক = ক + ১
}

ধৰা ফলবোৰ = ["আম", "কল", "লিচু"]
প্ৰতিটো ফল ফলবোৰ মাজত {
    যদি (ফল == "কল") { আগবাঢ়া }
    কোৱা(ফল)
}
```
```
১ বাৰ
২ বাৰ
৩ বাৰ
আম
লিচু
```

- `যেতিয়ালৈকে (…)` is a while loop.
- `প্ৰতিটো ফল ফলবোৰ মাজত { … }` reads "each fruit among the fruits": a for-each over a list or the letters of a text.
- `ৰখা` leaves a loop; `আগবাঢ়া` skips to the next round.

## Functions

```
ফাংচন কাৰক(ন) {
    যদি (ন <= ১) { ঘূৰাইদিয়া ১ }
    ঘূৰাইদিয়া ন * কাৰক(ন - ১)
}
কোৱা(কাৰক(৫))

ফাংচন গণক() {
    ধৰা গণনা = ০
    ফাংচন পিছৰ() {
        গণনা = গণনা + ১
        ঘূৰাইদিয়া গণনা
    }
    ঘূৰাইদিয়া পিছৰ
}
ধৰা গ = গণক()
গ()
কোৱা(গ())
```
```
১২০
২
```

Functions are values: they can be passed around, returned, and they remember the variables around them (closures). Recursion works up to a depth of 500 (error R009).

## Lists, text and built-ins

```
ধৰা ল = [১০, ২০]
সংযোজন(ল, ৩০)
কোৱা(ল, দৈৰ্ঘ্য(ল), ল[০])
কোৱা(দৈৰ্ঘ্য("অসমীয়া"), প্ৰকাৰ(ল))
কোৱা(সংখ্যা("৪২") + ৮, পাঠ(৫) + "টা")
কোৱা(পূৰ্ণাংক(৭.৯), ৭ % ৩)
কোৱা(সঁচা আৰু নহয় মিছা)
```
```
[১০, ২০, ৩০] ৩ ১০
৪ তালিকা
৫০ ৫টা
৭ ১
সঁচা
```

- Lists are indexed from `০`. Text can be indexed too.
- Text length counts **whole letters**: `অসমীয়া` is 4 (অ, স, মী, য়া), not 7 code units.
- `+` joins text with any value. All built-ins: [[Keywords and Built-ins]].

## Reading input

```
ধৰা নাম = সোধা("আপোনাৰ নাম কি? ")
কোৱা("নমস্কাৰ,", নাম)
```
```
আপোনাৰ নাম কি? দেবাশীষ
নমস্কাৰ, দেবাশীষ
```

`সোধা` returns the line as text (`খালী` when input runs out). Use `সংখ্যা(…)` to turn it into a number. In the playground, type the answers in the **Input** box, one per line.

## The same in English letters

```
dhora fol = ["aam", "kol"]
protito f fol majot { kowa(f) }
jodi (doirghyo(fol) == 2 aru xosa) { kowa("duta") } nohole { kowa("nai") }
```
```
aam
kol
duta
```

| Concept | Assamese | English letters |
| --- | --- | --- |
| variable | `ধৰা` | `dhora` |
| print | `কোৱা` | `kowa` |
| if / else | `যদি` / `নহ'লে` | `jodi` / `nohole` |
| while | `যেতিয়ালৈকে` | `jetialoike` |
| for-each | `প্ৰতিটো … মাজত` | `protito … majot` |
| break / continue | `ৰখা` / `আগবাঢ়া` | `rokha` / `aagbara` |
| function / return | `ফাংচন` / `ঘূৰাইদিয়া` | `fangchon` / `ghuraidiya` |
| true / false / null | `সঁচা` `মিছা` `খালী` | `xosa` `misa` `khali` |
| and / or / not | `আৰু` `বা` `নহয়` | `aru` `ba` `nohoy` |

## Go deeper

- [Language specification](https://github.com/d43ash1sh/asomiya/blob/main/docs/LANGUAGE_SPEC.md): types, operators, scoping, exact semantics
- [Grammar](https://github.com/d43ash1sh/asomiya/blob/main/docs/GRAMMAR.md): EBNF and precedence table
- [Lessons on the website](https://asomiya.codes/learn/), each with a **Try it** button
