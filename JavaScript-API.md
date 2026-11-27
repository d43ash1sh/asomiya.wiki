Use Asomiya inside your own Node.js or browser app: `npm install asomiya`.

## Run a program

```ts
import { runSource } from 'asomiya';

const { output, error } = runSource('কোৱা(১০ + ২০)');
console.log(output); // "৩০\n"

runSource('kowa(10 + 20)').output; // "30\n"
```

`runSource` never throws for mistakes in the program: they come back as `error` (an `AsomiyaError` with a `diagnostic` that has the code, message parameters and position). Output printed before the error is kept.

## Options

| Option | Default | Meaning |
| --- | --- | --- |
| `readLine` | input disabled | `() => string \| null`, supplies one line per `সোধা` |
| `digits` | `'auto'` | `'auto'`, `'assamese'` or `'ascii'` |
| `maxSteps` | 10,000,000 | execution budget (R008); `Infinity` disables |
| `maxCallDepth` | 500 | recursion limit (R009) |
| `maxOutput` | 1,000,000 in `runSource` | most characters a program may print (R022) |

## Lower level

```ts
import { parse, Interpreter, formatDiagnostic, toPython } from 'asomiya';

const program = parse(source);           // throws AsomiyaError on syntax errors
new Interpreter({ write: (t) => process.stdout.write(t) }).run(program);
toPython(program);                       // the same program as Python source
formatDiagnostic(err.diagnostic, { lang: 'en', source, fileName: 'x.asom' });
```

`Interpreter` streams output through `write` and keeps no output limit by default; pass `maxOutput` if you collect output in memory. Details: [Architecture → Embedding](https://github.com/d43ash1sh/asomiya/blob/main/docs/ARCHITECTURE.md#embedding).
