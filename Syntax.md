Laskin is a stack-based language written in reverse Polish notation: values are pushed onto a data stack, and words operate on that stack. Source is UTF-8 text; tokens are separated by whitespace, and `#` starts a line comment that runs to the end of the line.

Programs are sequences of literals and symbols. Literals (numbers, strings, booleans, vectors, records, and quotes) push values; symbols look up words in the dictionary and either call them or push their value. Quotes are written in parentheses (`( ... )`) and can be bound to names with `->`, as in `( dup * ) -> square`.

# Symbols

Symbols in Laskin are bare names used to look up words in the dictionary. Syntactically, a symbol is a run of graphic Unicode characters that are not separators: `[`, `]`, `(`, `)`, `{`, `}`, `,`, or `"`. Symbols are not quoted; they are delimited by whitespace, comments, or those separators.

When a symbol is executed, Laskin looks it up in the dictionary (preferring a type-specialized name like `number:+` when the top of the stack has a matching type, then the plain name). If the entry is a quote, it is called; otherwise its value is pushed. Unknown symbols raise a name error.

Some token forms that look like symbols are handled specially: `true` and `false` are boolean literals, number/date/time forms become those literals, and `->` name defines name from the value on top of the stack.

Examples:

```
+
dup
foo
string:length
-> greet
```

# Number literals

Number literals in Laskin are decimal numeric values pushed onto the stack. They may begin with an optional `+` or `-`, followed by one or more digits. An optional fractional part uses a `.` and more digits (forms like `.5` are not allowed). Underscores may separate digits for readability (`1_000_000`), but not at the ends or next to the decimal point.

A literal may end with a measurement unit: length (`mm`, `cm`, `m`, `km`), mass (`mg`, `g`, `kg`), or time (`ms`, `s`, `min`, `h`, `d`). The special form `-inf` is also recognized as negative infinity. Numbers are arbitrary-precision decimals.

Examples:

```
42
-3.14
+1_000_000
15km
-5min
1.5km
-inf
```

## Supported measurement units

### Length

|Symbol|Unit      |
|------|----------|
|`mm`  |millimeter|
|`cm`  |centimeter|
|`m`   |meter     |
|`km`  |kilometer |

### Mass

|Symbol|Unit     |
|------|---------|
|`mg`  |milligram|
|`g`   |gram     |
|`kg`  |kilogram |

### Time

|Symbol|Unit       |
|------|-----------|
|`ms`  |millisecond|
|`s`   |second     |
|`min` |minute     |
|`h`   |hour       |
|`d`   |day        |

# Strings

String literals are Unicode text values written between matching double quotes (`"..."`) or single quotes (`'...'`). Either quote style works; the closing quote must match the opening one.

Inside a string, a backslash starts an escape sequence. Supported escapes are `\b` (backspace), `\t` (tab), `\n` (newline), `\f` (form feed), `\r` (carriage return), `\"`, `\'`, `\\`, `\/`, and `\uXXXX` (a Unicode code point given as four hexadecimal digits). Any other escape is a syntax error. Unterminated strings are also rejected.

Examples:

```
"hello"
'world'
"line\nbreak"
"quote: \"ok\""
'\u0041'   # letter A
```

# Vector literals

Vector is one dimensional [array](https://en.wikipedia.org/wiki/Array_(data_structure)) data structure that contains comma separated elements based between `[` and `]` characters.

For example a vector of numbers:

```
[1, 2, 3]
```

And vector of strings:

```
["foo", "bar", "baz"]
```

Vector of mixed data:

```
[1, "foo", true]
```

# Record literals

Record is an [hash table](https://en.wikipedia.org/wiki/Hash_table) data structure consisting from pairs of properties where the key is a string and value can be any data. Keys are separated from values with colon, properties are separated from each other with comma and all properties are placed inside `{` and `}` characters.

For example:

```
{ "a": 1, "b": 2, "c": 3 }
```

# Quotes

An quote is code enclosed between `(` and `)` characters that can be called, stored into data stack or defined as variable. In other programming languages they would be called [functions](https://en.wikipedia.org/wiki/Function_(computer_programming)). But because Laskin is a stack based language, unlike in many other programming languages you cannot pass arguments to them but they instead operate on the data stack and dictionary just like any other piece of code.

For example:

```
( "Hello, World!" . )
```

Would create a quote that has string literal `"Hello, World!"` and symbol `.` in it.

# Definitions

Definitions can be used to place items in the _dictionary_ of execution context. They are closest equivalent of [variables](https://en.wikipedia.org/wiki/Variable_(high-level_programming_language)) found in other programming languages. If an quote is placed into dictionary, it will be automatically called when searched from the dictionary, making it an function definition. Definition consists from an value followed by `->` symbol and name of the definition.

Example of simple variable definition:

```
5 -> some-number
```

And function definition:

```
( "Hello, World" . ) -> say-hello
```