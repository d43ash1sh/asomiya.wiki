Thank you for helping! You don't need to be an expert. The most valuable help right now:

1. **Assamese speakers:** tell us when a keyword or error message doesn't sound like real Assamese.
2. **Testers:** write small programs, try odd things, report what confused you.
3. **Developers:** bug fixes, tests, built-in functions, editor support, lessons.
4. **Security researchers:** try to break the sandbox (see [[Security Model]]).

## Setup

```sh
git clone https://github.com/d43ash1sh/asomiya.git
cd asomiya
npm install
npm run check        # typecheck + lint + format + all tests
```

Node.js 20+ is required. `npm run website:serve` builds the website and serves it at http://localhost:8080.

## How changes land

1. Open an issue first for anything bigger than a small fix, so we can agree on the approach.
2. Work on a branch and open a **pull request** to `main`. `main` is protected: every PR needs one approving review, and CI runs the full test suite on Linux, macOS and Windows.
3. Keep commits small and focused, with clear messages. Run `npm run check` before pushing.

## Ground rules

- **The interpreter never executes JavaScript.** No `eval`, `Function`, `vm`, or host APIs exposed to programs.
- **No `any`.** TypeScript strict mode with `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`.
- **Every language change comes with** spec + grammar docs, a glossary entry for new words, messages in both languages for new errors, tests, and a CHANGELOG entry.
- **Don't silently change syntax.** If a spelling changes, keep the old one as an alias for at least one release.
- **New error code?** Add both messages in `src/errors/messages.ts`, an example in `scripts/error-samples.mjs`, a fix hint in `mcp/src/hints.ts`, then `npm run docs:errors`.

## Help with the words

Some keywords are still **provisional**: `যেতিয়ালৈকে` (while), `প্ৰতিটো … মাজত` (for each), `ফাংচন` (function), `ঘূৰাইদিয়া` (return), `আগবাঢ়া` (continue). If you know a more natural Assamese word, or a romanised spelling people really type that we don't accept, [open an issue](https://github.com/d43ash1sh/asomiya/issues/new) with the word, its everyday meaning and an example sentence. See [[Keywords and Functions]].

Full guide: [CONTRIBUTING.md](https://github.com/d43ash1sh/asomiya/blob/main/CONTRIBUTING.md) · Ways to join: [asomiya.codes/join](https://asomiya.codes/join/)
