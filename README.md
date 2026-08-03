# ZDeceptron Examples

Programs written in [ZDeceptron](https://github.com/DrDrewCain/zdeceptron) — a reactive dataflow language where placement is a property of state, and the compiler derives the network.

> ⚠️ **These do not run yet.** The compiler's front end works — every example below marked ✅ is verified by `zdc parse` in CI — but there is no code generator or runtime, so nothing executes. These are real ZDeceptron source files, not pseudocode. See [Status](#status).

```sh
git clone https://github.com/DrDrewCain/zdeceptron && cd zdeceptron
cargo build --release
./target/release/zdc parse examples/hello.zd
```

---

## The idea in one line

You declare *where state lives*. The compiler emits the browser bundle, the serverless functions, the persistence, and the RPC between them.

You never write a `fetch`, an API route, a schema, a migration, or a deploy config.

## Examples

### [`hello.zd`](hello.zd)

The smallest useful program: one piece of client state, one view.

```
state name is client Text starting "world"

view
    Column
        Heading "Hello, ZDeceptron"
        Input name, hint is "your name"
        Text name
```

### [`counter.zd`](counter.zd)

Source state, derived state, and event handlers.

```
state count   is client Whole starting 0
state doubled is client Whole from count * 2
```

`starting` declares state you set directly. `from` declares state the compiler recomputes when its inputs change. **There is no dependency array** — `doubled` re-derives because it reads `count`, and the signal graph knows that. Refactoring the expression into a helper function cannot break the reactivity, which is the failure mode Svelte documented in its move to runes.

### [`guestbook.zd`](guestbook.zd)

All three placements in one file — this is the one worth reading.

```
secret state apiKey  is server  Text  from environment "GREETING_API_KEY"
       state visits  is durable Whole starting 0
       state name    is client  Text  starting ""
       state greeting is server Text  from politeGreeting with name, apiKey
```

Two rules generate everything else:

**Crossing a boundary is visible in the type.** Reading `visits` or `greeting` from the client yields `Remote of T` — `Loading | Ready | Failed` — not `T`. The network appears in your types exactly where the network is, and nowhere else. You cannot forget a loading state, because you cannot read through the variant without eliminating it.

**Secrecy flows.** `apiKey` is `secret`. Its taint propagates through every derivation, and a secret-tainted value reaching client state or the view is a **compile error**. The API key cannot leak to the browser — not by convention, by type.

### [`todo.zd`](todo.zd) — aspirational

The canonical UI benchmark, and the most useful file here: writing it revealed four gaps in the language design. It uses syntax ZDeceptron does not yet define (there is no way to declare a `Todo` record), and is kept deliberately to document both the target and the open questions.

### [`leaderboard.zd`](leaderboard.zd)

Exercises every pipeline clause (`from` / `keep` / `sort` / `map` / `take first`), nested conditionals, comparison operators, and nested collection types (`Map of Text to List of Player`). Parses.

### [`components.zd`](components.zd) — aspirational

User-defined components, component-local state, `children`, and module imports. Designed in spec §14D but not yet implemented — written to test the design before a compiler exists to test it.

### [`blog.zd`](blog.zd) — aspirational

A static blog, modelled on the portfolio that is milestone 7. Uses the `static` placement, the FFI, and `record` declarations. Writing it found that the language has **no standard library** — no text operations, no way to eliminate an `Option`, no date handling. That gap is now spec §14F.

## Syntax notes

ZDeceptron uses words where the evidence supports words, and symbols where it doesn't.

| Category | Form |
|---|---|
| Boolean logic | `and`, `or`, `not` |
| Equality | `is`, `is not` — one operator, no coercion |
| Indexing | `at` |
| Comparison, arithmetic | `<` `>` `<=` `>=`, `+` `-` `*` `/` |
| Nesting | indentation |
| Comments | `#` |
| Sigils | none — no `@`, `$`, `=>`, `...`, `?.`, `??`, `!` |

The word forms come from Stefik & Siebert (*ACM Transactions on Computing Education* 13(4), 2013), which found that C-style syntax scored **no better with novices than randomly generated syntax**, while Python, Ruby, and Quorum scored significantly better — and isolated symbol operators and brace density as the specific offenders. Arithmetic and comparison keep their symbols because that study measured boolean operators and control flow, not mathematical notation.

Comments use `#` for the same reason in reverse: an earlier draft used the word `note`, which silently swallowed the rest of any line using `note` as a field name. Comment markers were never within the evidence's scope, and Python — which scored well in that same study — uses `#`.

## Status

| Stage | State |
|---|---|
| Lexer, AST, full parser, diagnostics, `zdc parse` | ✅ working |
| Name resolution, type checker | ⬜ planned |
| Placement + information-flow pass | ⬜ planned |
| Code generation, runtime, dev server | ⬜ planned |

**Which examples parse today**

| Example | Parses | Blocked on |
|---|---|---|
| `hello.zd` | ✅ | — |
| `counter.zd` | ✅ | — |
| `guestbook.zd` | ✅ | — |
| `leaderboard.zd` | ✅ | — |
| `todo.zd` | ✅ | `record` declarations to typecheck |
| `components.zd` | ❌ | `component`, `use`, `children` (spec §14D) |
| `blog.zd` | ❌ | `static`, `record`, `foreign` (spec §14C.3b, §14E, §14B.1) |

The two that do not parse are deliberate. Each was written to test a design against a real program *before* implementing it, and each found gaps that way — `todo.zd` found four, `blog.zd` found that the language has no standard library at all.

When the compiler can run these, this README will say so and show the output.

## License

MIT
