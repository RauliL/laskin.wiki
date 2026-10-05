**Laskin** is a reverse Polish notation (RPN) calculator and programming language. It is inspired by [Forth], [RPL], and [Plorth]: programs manipulate a data stack, and most computation is expressed as a sequence of values and words rather than nested expressions.

The name *laskin* is Finnish for “calculator.”

# How it works

Laskin source is UTF-8 text. Tokens are separated by whitespace, and `#` starts a comment that runs to the end of the line. Evaluation is left to right:

1. **Literals** (numbers, strings, booleans, vectors, records, quotes, dates, and times) push values onto the stack.
2. **Symbols** look up words in the dictionary. If the word is a quote, it is executed; otherwise its value is pushed.

Because arguments come before operators, arithmetic looks like this:

```
1 2 +
3 4 *
```

The first line leaves `3` on the stack; the second leaves `12`.

User-defined words are written as quotes and bound with `->`:

```
( dup * ) -> square
5 square
```

# Values

Laskin values include:

| Type | Description |
| --- | --- |
| **number** | Arbitrary-precision decimal, optionally with a measurement unit (`km`, `min`, …) |
| **boolean** | `true` / `false` |
| **string** | Unicode text |
| **vector** | Ordered list of values |
| **record** | Ordered map from string keys to values |
| **quote** | Executable block of code |
| **date** / **time** | Calendar date and clock time |
| **month** / **weekday** | Named months and days of the week |

Numbers support length, mass, and time units and convert between compatible units during arithmetic (for example `1km 500m +` yields `1.5km`).

# The dictionary

Built-in words cover stack operations, arithmetic, comparison, control flow (`if`, `while`, `try`), strings, vectors, records, dates, and math. Many type-specific words are registered with a prefix such as `string:length` or `number:sin`. When the top of the stack has a matching type, the short name (`length`, `sin`, …) is resolved automatically.

Programs can also define new words, look them up, delete them, and import other Laskin source files or dynamically loaded libraries.

# Implementations

Laskin is implemented in C++20 and can be used in several ways:

- **CLI** — interactive REPL / script runner
- **GUI** — desktop interpreter
- **WebAssembly** — browser and Node.js bindings ([npm package](https://www.npmjs.com/package/laskin), [try online](https://rauli.dev/laskin-web/))
- **Transpiler** — optional C++ code generation

The core library depends on [GNU MPFR] for high-precision numbers.

# Example

```
# Distance in kilometers
5km 2.5km +

# Define and call a word
( 2 * ) -> double
21 double

# Vector map
( 1 + ) [1, 2, 3] vector:map

# Print a greeting
"Hello, Laskin!" .
```

[Forth]: https://en.wikipedia.org/wiki/Forth_(programming_language)
[RPL]: https://en.wikipedia.org/wiki/RPL_(programming_language)
[Plorth]: https://github.com/RauliL/plorth
[GNU MPFR]: https://www.mpfr.org