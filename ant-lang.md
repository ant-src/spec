# Ant Language Specification

Draft 0.1 · October 2026

Ant is a general-purpose, garbage-collected language with JavaScript-like syntax, static types,
expression-oriented control flow, and goroutine-style concurrency. This document describes the
language as a programmer sees it, not the compiler or the runtime.

## 1. Principles

- **One obvious way.** When two constructs would do the same job, the language keeps one.
- **No implicit coercion.** A value never changes type without a visible conversion.
- **Everything is an expression.** Blocks, `if`, and loops produce values.
- **Errors are values.** `Result` carries expected failures and `null` carries absence. `panic` is
  for bugs.
- **Types are advisory.** `ant check` reads annotations and `ant run` discards them. The interpreter
  keeps only a type's name, as a tag, a record's field names in order, and each `type` declaration's
  body, which it resolves only for a type expression (section 4). No evaluation rule consults a
  written type, except a type expression, the reflection functions (section 11, Reflect), and the
  library functions that take a type value, such as `Json.decode` and `Json.encode` (`stdlib.md`).
- **Minimal syntax.** The grammar needs one token of lookahead and no feedback from the type
  checker.

## 2. Lexical structure

Source files are UTF-8 text with the extension `.ant`; a declaration file (section 10, Declaration
files) ends in `.d.ant`. A byte that begins no UTF-8 character is a syntax error at that byte, so a
string literal holds only scalar values (section 11, String).

### Comments

```ant
// line comment
/* block comment */
```

Block comments do not nest.

A file's first line may start with `#!`, from its first byte, as in `#!/usr/bin/env ant`. The lexer
skips that line up to its line break, so a script can be run as a command (section 10), and the
module doc lines below may follow it. A `#!` anywhere else, after a space or on a later line, is a
syntax error.

A doc comment is a run of line comments, each alone on its line, on consecutive lines, followed by a
line break and then directly by a top-level `var`, `let`, `func`, `type`, or `interface`
declaration, or by the `export` that starts one, with nothing between but white space. It documents
that declaration. A blank line, a block comment, a module doc line, or a comment that follows code
on its line ends the run, so a comment separated from a declaration by a blank line documents
nothing, and neither does a trailing comment on the line before it; in `var a = 1; var b = 2`, a doc
comment above the line documents only `a`. The doc is the run's text with each line's `//`, the one
space after it when present, and its trailing white space removed.

A line comment that starts with `//!` is a module doc line, and the module doc lines of a file
document the module (section 10). They come before its first `import` or declaration, each alone on
its line, on consecutive lines: other comments may come before and after them, such as a license,
but not between. A `//!` comment anywhere else is a syntax error, after code or apart from the other
module doc lines, so a module has one doc and it is where a reader looks first. The doc is the
lines' text with each line's `//!`, the one space after it when present, and its trailing white
space removed.

Doc comments and module docs mean nothing to `ant check` or `ant run`; editors and `ant doc` read
them, and `doc.md` gives their conventions.

```ant
// Copyright 2026 The Ant Authors. MIT license.

//! Geometry computes distances and areas on the plane.

// Point is a position on the plane.
export type Point = { x: float64, y: float64 }

// Distances

// distance returns the straight-line distance from a to b.
export func distance(a: Point, b: Point): float64 { ... }
```

The license comment is followed by a blank line and is not a `//!` line, so it documents nothing;
`// Distances` is followed by a blank line, so it labels a section and documents nothing either.

### Identifiers and keywords

An identifier starts with an ASCII letter or `_` and continues with ASCII letters, digits, or `_`.
Identifiers are case-sensitive, so `value` and `Value` are two names, but case means nothing else:
unlike in Go, it does not decide what a module exports. `_` on its own is a write-only identifier:
it can be bound or assigned wherever a name can, which discards the value. Reading it is a compile
error in `ant check` and a panic in `ant run`.

Keywords:

```
break continue defer else export false for func go if import
in interface is let null return select true try type var void while
```

`type` followed by a name begins a type declaration, and `type` followed by `(` begins a type
expression, `type(T)` (section 4, Types as values). The next token decides, wherever the keyword
appears.

In a test file (section 10, Tests), `test` is a keyword as well, except after `.` or `?.` and before
`:`, where it is a name, so a field, a named argument, or an import renamed as `test: check` can
still be written; elsewhere it is a plain name.

Reserved words, so that they stay available and JavaScript habits produce an error rather than an
identifier:

```
as async await catch class const enum finally function
match Self switch this throw undefined
```

`Self` is reserved for one use: it names the satisfying type in the signatures of an `interface`
declaration (section 4, Interfaces), and anywhere else it is a syntax error.

Neither list can name a variable, function, type, or parameter. A field can have any name: after `.`
or `?.`, and before `:` in a record type, a record or map literal, or a record destructuring, a
keyword or reserved word is a plain name. So `event.type`, `{ type: string }`, and
`Map{ class: "a" }` are fine, and the key of `Map{ null: 1 }` is the string `"null"`, as in
JavaScript. The shorthands `Map{ type }` and `var { type } = event` would read or bind a variable
named `type`, which cannot exist, so they are errors; write `var { type: kind } = event`.

`Array`, `Map`, `Set`, `Result`, `never`, `println`, `panic`, and the other standard library names
are ordinary identifiers bound by the prelude, not keywords.

### Literals

```
42          1_000_000     0xFF        0b1010    // integers
0o755                                           // octal, for file modes
3.14        1e9           2.5e-3                // floats
500ms       2h30m         1.5s                  // durations
"hello"     "line\nbreak" "\u{1F600}"           // strings
"total: ${count} items"                         // interpolation
`C:\temp`   `say "hi"`                          // raw strings
/^\d{4}-\d{2}$/   /\bant\b/i                    // regular expressions
true        false         null
```

An integer literal is decimal, `0x` hexadecimal, `0o` octal, or `0b` binary, with `_` allowed
between digits; octal is for file modes, as `0o644` (`stdlib.md`, File). A float literal has digits
on both sides of the point, an exponent, or both; `.5`, `1.`, and `1.x` are errors, since a digit
followed by a point always begins a float. The prefixes and the `e` of an exponent are lowercase, so
`0XFF`, `0O7`, `0B1`, and `1E9` are errors; hexadecimal digits may be either case. A decimal
integer, or the digits before a float's point, start with `0` only when they are `0`: `0`, `0.5`,
and `0e3` are fine, while `007` and `00.5` are errors, since other languages read `007` as octal,
which Ant writes `0o7`. There are no numeric suffixes: an integer literal is an `int` and a float
literal is a `float64`, except as the initializer of a declaration that writes another numeric type
(section 4, Inference); the units of a duration literal, below, are the only letters that can follow
a number. `1` is never a float; write `1.0`. Elsewhere, other numeric types are reached through a
conversion, as in `byte(255)` or `float32(1.5)`. An integer literal that does not fit an `int` is a
syntax error, so the most negative `int` is written `Math.minInt`. So is a float literal out of the
range of `float64`: one so large that it would round to infinity, such as `1e400`, or one whose
digits are not all zero but that would round to `0.0`, such as `1e-400`.

A duration literal is a span of hours and smaller units, written as in Go: `500ms`, `2h30m`, `1.5s`.
It is one or more components of a number and a unit, with no white space between them. The units are
`h`, `m`, `s`, `ms`, `us`, and `ns`, hours through nanoseconds, so `m` is minutes, and they appear
each at most once, in descending order. A number is spelled as a decimal integer or float above,
with `_` between digits, but without an exponent; only the last component may have a fraction. The
literal has type `Time.Duration` (`stdlib.md`, Time) whatever its context, needs no import, and is
the duration whose fields are the components as written, a fraction spread into the smaller fields
as `Time.parseDuration` spreads one: `1.5h` is 1 hour and 30 minutes, `1h30.5m` is 1 hour, 30
minutes, and 30 seconds, and `0.5ms` is 500 microseconds. The fraction is exact, never rounded
through a `float64`, and must come out as a whole number of nanoseconds.

```ant
500ms    // Time.duration(milliseconds: 500)
2h30m    // Time.duration(hours: 2, minutes: 30)
90m      // Time.duration(minutes: 90)
1.5h     // Time.duration(hours: 1, minutes: 30)
0s       // Time.duration()
```

The lexer reads the whole adjacent run of letters, digits, and points after the number as the
literal, so a unit that does not exist or trailing characters are an error rather than an
identifier: `1d`, `1min`, `1M`, `1µs`, `1e3s`, `0x1s`, `1h30`, `0.1ns`, `1m2h`, `1h1h`, and
`1.5h30m` are syntax errors, as is a value outside the bounds of `Time.Duration`. There are no
literals for days, weeks, months, or years, whose length depends on the calendar: those are
`Time.duration(days: 1)` and the like, so `24h` is exactly 24 hours, not the next day across a
daylight saving change. A `.` after the unit is member access, since the number has ended, so
`90m.roundDuration(largestUnit: Time.Hour{})` rounds; a `.` after a digit begins a fraction as
always, so `1.s` is an error. A duration takes no operator: `-5s`, `5s + 1s`, and `2 * 1s` are
compile errors, a negative span is `Time.negate(5s)`, and a span computed from a number is
`Time.duration(seconds: n)`. A constant span of hours and smaller units is written as a literal;
everything else, computed, calendar, or negative, is `Time.duration(...)`.

A literal keeps its fields as written, and `==` on durations compares the ten fields, so two
literals of the same length are not always equal; `Time.compareDuration` compares lengths:

```ant
90m == 1h30m                            // false: 90 minutes; 1 hour and 30 minutes
60s == 1m                               // false
1.5h == 1h30m                           // true: the fraction spreads to the same fields
Time.compareDuration(90m, 1h30m) == 0   // true: the same length
```

`ant check` reports `==` or `!=` between two duration literals of the same length and different
fields, naming `Time.compareDuration`.

A string is written between double quotes. The escapes are `\n`, `\t`, `\r`, `\\`, `\"`, `\$`, and
`\u{...}`, whose hexadecimal value must be a Unicode scalar value: at most `10FFFF` and not a
surrogate. A string interpolates any expression: each `${...}` is rendered with `String.from`, which
is defined for every type (section 11). Braces nest inside `${...}`, so a lambda, a record literal,
or another string can appear there. `\$` is a literal `$`; a `$` not followed by `{` needs no
escape, so `"$5"` is two characters. A string may span lines: each line break inside the quotes is
one `\n` in the value, whatever the source file uses, and the indentation of the following lines is
kept as written.

A raw string is written between backticks, as in Go. Its value is the text between them, with no
escapes and no interpolation: `\`, `"`, and `${` stand for themselves, so `` `C:\temp` `` holds a
backslash and `` `${2}` `` holds a dollar sign. A raw string may span lines, with each line break
one `\n`, as in a string, and it cannot contain a backtick: text with one is written as a string, or
as raw strings joined with `+`. There are no character literals.

```ant
var greeting = "hello, ${name}"
var origin = Regex.compile(`^https?://[^/"]+/`)
var script = `#!/bin/sh
echo "deploying ${APP}"
`
```

`script` keeps `${APP}` for the shell and ends with a line break.

A regular expression literal is a pattern between slashes with optional flags after the closing
slash, as in JavaScript. The pattern is RE2 syntax, which section 11 (Regex) describes, and it is
checked when the source is parsed, so `/(/` is a syntax error in `ant check` and `ant run` alike. A
backslash inside the literal belongs to the pattern, so `\d` is a digit class and needs no doubling;
`\/` is a `/` and does not end the literal, nor does a `/` inside a character class `[...]`. The
literal stays on one line. `//` and `/*` begin comments, so an empty pattern and a pattern that
starts with `*` cannot be written as literals; an empty pattern is `Regex.compile("")`. The flags
are `i`, `m`, and `s`, each at most once, in any order: `i` ignores case, `m` makes `^` and `$`
match at line ends, and `s` lets `.` match a line break. JavaScript's other flags are syntax errors
whose message names the Ant way: `g` is `Regex.findAll` or `Regex.replace`, `y` is a `^` anchor on a
`String.slice`, and `u`, `v`, and `d` are how Ant already behaves. The literal evaluates to a
`Regex.Pattern`.

`/` begins a regular expression unless the last token before it, skipping line breaks, is an
operand: an identifier, a literal of any kind, `true`, `false`, `null`, `void`, `)`, `]`, or `}`.
After an operand, `/` is division and `/=` is the compound assignment. `return`, `break`, and
`continue` can end a line (see Line endings) but are not operands, so `return /x/` returns a
pattern. When there is no previous token, at the start of a file or of a `${...}` interpolation, `/`
begins a pattern. The rule reads one token back, so the grammar keeps its one token of lookahead,
and no program written before the literal existed changes meaning: every `/` that begins a pattern
follows a token after which division was a syntax error.

```ant
var r = (total
  / count)                        // division: the last token before / is an identifier
var ok = Regex.test(/^ant$/i, s)  // a pattern: the last token is (
x /= 2                            // an assignment
```

`<` begins an HTML expression (section 5) by the same rule: when the last token before it, skipping
line breaks, is not an operand, and also when it is the first token of a line where a line break
ends a statement, in a block, a lambda, or a script's top level, where no statement could start with
`<` before. Inside parentheses and brackets, where line breaks are ignored, the first rule alone
applies, so `(total` followed by `< limit)` on the next line is a comparison. In both cases the `<`
must be followed directly by an ASCII letter, which starts a tag name, or by `>`, which starts a
fragment; any other character there is a syntax error that says a comparison needs a left operand.
Ant writes type arguments in square brackets, so there is no `<T>` to collide with.

```ant
var big = n < limit                          // comparison: the token before < is an identifier
var title = <h1>{post.title}</h1>            // an element: the token before < is =
```

RE2 has no lookahead, lookbehind, or backreferences, so a JavaScript pattern that uses `(?=`, `(?!`,
`(?<=`, `(?<!`, or `\1` is a syntax error whose message names the construct; `\1` through `\9` are
the backreferences, while `\10` and up are octal escapes, as RE2 reads them. JavaScript's `\u0041`
is a syntax error whose message names `\x{0041}`. `(?<name>...)` names a group as in JavaScript.
Inside `\Q...\E`, where RE2 takes every character as itself up to the first `\E`, a `\/` is the two
characters `\` and `/`, and a `/` still ends the literal, so a `/` to match there is written by
closing and reopening the span around it: `/\Qa\E\/\Qb\E/` matches `a/b`. A few patterns are valid
in both and match differently: `\s` is `[\t\n\f\r ]`, without `\v` or the Unicode spaces, and `.`
excludes only `\n`, where JavaScript also excludes `\r`, U+2028, and U+2029. `\d`, `\w`, and `\b`
are ASCII in both.

### Line endings

A line break is a line feed `\n`, a carriage return and line feed `\r\n`, or a carriage return `\r`
alone, as in JavaScript. Each is one line break wherever this document speaks of a line or a
newline: it ends a line comment, a regular expression literal cannot hold one, and inside a string
or a raw string it is one `\n` in the value.

A newline or a semicolon ends an expression. A newline does not end one when:

- the line ends with a token that cannot end an expression, such as a binary operator, `,`, `(`,
  `[`, `{`, or `=`; or
- the next non-blank line starts with `.`, `?.`, `|`, or `else`.

Nothing else is inferred. A line that starts with `(` or `[` begins a new statement, so `a` followed
by `(b)` on the next line is two statements, not a call. A `return` at the end of a line returns
`void`, which the checker rejects in a function with another return type. It ends its statement even
when the next line starts with `.`, `?.`, `|`, or `else`, so that line begins a statement of its
own, which is a syntax error since none of those tokens can start one. A trailing comment changes
none of this.

Inside parentheses, square brackets, and braces that are not a block, newlines are ignored. Calls,
literals, record types, parameter lists, and import lists separate their items with commas and allow
a trailing comma. Only blocks separate their items with newlines.

The continuation rule for a leading `.`, `?.`, `|`, or `else` lets pipelines, union types, and
`else` chains read top to bottom. None of those tokens can start a statement, so the rule is
unambiguous:

```ant
var total = orders
  | Array.filter({ x.paid })
  | Array.map({ x.amount })
  | Array.sum()
```

## 3. Variables

`var` declares a mutable binding and `let` a fixed one. Every declaration has an initializer, and
the type is inferred from it or written explicitly.

```ant
var count = 0
var name: string = "ant"
var scores: Array[int] = []
let limit = 100
```

`let` takes every form `var` takes and goes wherever a `var` goes: a destructuring on the left
(section 5), a `select` head, the top level, after `export`, and in a declaration file (section 10).
Assigning a `let` name, with `=`, a compound operator, or inside an array destructuring assignment,
is a compile error wherever the assignment is written, in a nested block, a lambda, a `go` or
`defer` block, or another function of the module; `ant run` panics with `assignment to let name`
when one is reached. A `let` is bound once, when its declaration runs, exactly as a `var` is, and
follows the same scoping rules, which the rest of the specification states for `var` alone. It fixes
the binding and nothing else: the fields, elements, and entries of a `let` value can still be
assigned, so `let xs = [1]` allows `Array.push(xs, 2)`. The parameters of a function or lambda, a
lambda's implicit `x`, and every name a `for` binds are `let` bindings too (sections 5 and 6), so
every name is fixed unless a `var` declares it; `_` stays assignable, as the discard. Neither
keyword is preferred: a `var` that is never reassigned is as valid as a `let`, and no tool reports
or rewrites it. For such a binding the two differ in narrowing alone: inside a nested body an outer
`let` narrows and an outer `var` does not (section 7, Narrowing).

A name cannot be redeclared in the same scope, which is a syntax error; an inner scope may shadow an
outer one, except that no declaration in any scope may shadow a prelude name (section 10), and no
parameter or local of a generic function, in any of its blocks, or of a field default of a generic
record, may take the name of one of the declaration's type parameters, which names one type
throughout the declaration. A `var` is visible from its declaration to the end of the enclosing
block; its own initializer may refer to it only inside a nested function body, which is how a local
function calls itself (section 6). Top-level `func`, `type`, and `var` declarations are visible
throughout the module regardless of order, as a `type` in a block is throughout its block (section
4, Type declarations), but a top-level initializer or statement may refer directly, outside a nested
function body, only to the `var`s above it (section 10).

Types and values share this one namespace: a `type`, a type parameter, a `var` or `let`, a
parameter, a name a `for` binds, and an import are all names in a scope, so two of them in one scope
are the redeclaration above, and an inner one hides an outer one wherever the name is written, in a
type as in an expression. Inside `func f(Point: int) { ... }`, `Point` is the parameter, so
`var p: Point`, `type(Array[Point])`, a local type's body, `Point{ ... }`, and `x is Point` there
are compile errors, as is `Geo.Meters` where a parameter `Geo` hides an imported module. A
function's signature is outside its body, so its own annotations still name the outer type: a
parameter's annotation is read outside the function and never sees the other parameters. A
parameter's default is not: it runs in the callee's scope after the arguments (section 12), so it
sees the parameters before it and those without a default; a later one with a default has not run
yet, so reading it is a compile error. In `func f(Point: int, p: Point = Point{ x: 1 })`, the
annotation names the outer type and the default names the parameter, so the default is a compile
error. A type parameter hides an outer name of its spelling in every position of its declaration, in
a type, as the target of `is`, as a literal head, and as the start of a path, though nothing is
bound to it at run time: inside `func f[T](x: T | null)`, with a top-level `type T` beside it,
`x is T`, `T{ ... }`, and `T.of(1)` are compile errors, as they are with no outer `T`. The checker
reads a name in a type where the interpreter evaluates it, in a type expression or a kept body
(section 4, Types as values), and one namespace makes the two agree.

Assignment is an expression of type `void`, so it cannot be chained or used as a condition:

```ant
count = count + 1
count += 1                // also -= *= /= %=
if count = 5 { ... }    // compile error: void is not bool
```

An assignment target is a variable, a field such as `p.x`, an element such as `xs[i]`, or an array
destructuring of targets such as `[a, b]` (section 5). There is no `++` or `--`. A compound
assignment reads its target first, so on a map element, whose read is `V | null` (section 11,
`Map`), it is a compile error: write `m[k] = (m[k] ?? 0) + 1`.

## 4. Types

Ant is statically typed, and most annotations are inferred. A named record type or a named primitive
type is nominal: each `type` declaration whose body is a record type or a primitive type is a
distinct type, identified by its tag. Every other type is structural: two types with the same shape
are the same type.

### Checking and running

Types are checked by one command and erased by the other.

`ant check [path...]` runs the checker over the files the paths name and every module they import,
including code nothing calls. A path is a file, checked whatever its name, or a directory, searched
recursively for `.ant` files, leaving out directories whose names begin with `.`; a directory with
none is a usage error. With no path, it is `.`. Each module is checked once, however many of the
files reach it, and each declaration file on its own. A program whose root has declaration files
beside it is checked with their declarations in its prelude (section 10, Declaration files), and a
module that such a program shares with the other files is checked with each. Files are checked
together when they have the same project file, and a script that pins packages in its imports is
checked as a program of its own (`packages.md` section 5). A program that cannot be loaded, for an
error such as a syntax error, a missing module, an import cycle, or an import of a script, is
reported and still checked as far as it can be read, so that one run reports every error; what
follows only from a load error is not reported (`check.md` section 2). Each error is reported as a
diagnostic that carries a code naming the rule it breaks; `check.md` defines the diagnostics, their
text and JSON forms, the codes, and the exit status. Inference, bounds, and narrowing live here, and
so does their cost. Every rule in this document that mentions a type is a checker rule, and a
compile error is an error the checker reports.

`ant run file.ant` does no static work beyond parsing. It loads the import graph, so a syntax error
anywhere stops the program before any module runs, and then it runs with annotations parsed and
discarded. An unknown name panics when it is reached, not before, though an implementation may
resolve names to slots as it loads. Every runtime rule is defined on values, which carry their
concrete type: every value has a kind, such as `int`, `string`, array, or record, and a record or a
tagged primitive also carries a tag (section 12). A program can run without being checked. Where the
checker would have rejected it, the runtime panics at the point of the error: `+` on operands of
different types, a call on a value that is not a function, a field read on a value that is not a
record. Section 12 lists every such check.

Editors and continuous integration run `check`; the terminal runs `run`. No flag makes `run` check
first. `ant test` runs the checker over its test files before it runs them, unless `-nocheck` is
given (`test.md`).

A `type` declaration is the one thing the interpreter keeps of the type language. It binds the name
to a fresh tag, or, for a named primitive type, to a constructor function that carries one. A record
tag also keeps the names of its fields in declaration order and the default of each field that has
one (see Type declarations and Field defaults). The tag or constructor also keeps the declaration's
type parameters and body, as the parser built them, which nothing reads until a type expression
`type(T)` reaches the declaration (see Types as values); no other evaluation rule consults them.
Every `type` declaration binds a tag or a constructor, even an alias, but only record literals,
constructor calls, `is` tests, and type expressions use tags, and the checker allows a literal head
only on a record type.

### Primitives

| Type                               | Values                                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------ |
| `bool`                             | `true`, `false`                                                                      |
| `int8` `int16` `int32` `int64`     | signed integers of 8, 16, 32, and 64 bits, two's complement: −2^(n−1) to 2^(n−1) − 1 |
| `uint8` `uint16` `uint32` `uint64` | unsigned integers of 8, 16, 32, and 64 bits: 0 to 2^n − 1                            |
| `float32` `float64`                | IEEE 754 floats                                                                      |
| `string`                           | immutable sequence of Unicode code points, stored as UTF-8                           |
| `null`                             | the single value `null`                                                              |
| `void`                             | the single value `void`, which carries no information                                |
| `never`                            | the type of expressions that do not return, such as `panic(...)` or `return`         |

`int` is an alias for `int64` and `byte` for `uint8`. `int` is the default; the sized names are for
when the size matters. Each pair is one type under two names, and a type is always shown by the
short one, whichever was written: `type(int64)` prints `int`, `type(Array[uint8])` prints
`Array[byte]`, and compile errors name them the same way. The prelude also declares `Integer`, the
union of the eight integer types, `Number`, which adds the two float types, and `Ordered`, which is
`Number | string`. They exist to bound type parameters (see Generics).

`void` is both a type and its only value, like `null`. A block that ends in a declaration or
assignment, a loop, and a function with nothing to return all produce `void`. Write it explicitly
when a value is required, as in `Result.ok(void)`.

`Bytes` is a mutable, growable sequence of bytes, shared by reference as an array is, for binary
data rather than text: an image, a digest, a frame of a network protocol. It is built in, so `len`,
`for`, indexing, and `is` take it, but it is not a primitive, so no named primitive type is declared
over it. Section 11 has its functions.

Numeric types never mix. Convert explicitly by calling the target type as a function. Each of the
ten numeric names is a prelude function that takes any numeric value, and it is a value in its own
right, so `Array.map([72, 105], byte)` builds an `Array[byte]`. A conversion to an integer kind must
be exact: a fraction, a value out of range, `NaN`, or an infinity panics, and truncation is spelled
`int(Math.trunc(x))`. When the argument is a number literal, alone or after a unary `-`, a
conversion that would panic is a compile error instead, as `int8(300)` and `byte(-1)` are. A
conversion to a float kind rounds to the nearest representable value and never panics. Section 12
has the table. `string` and `bool` are callable too, but only to unwrap a named primitive type (see
Named primitive types) or as the identity on their own kind. Parsing is `String.toInt` and
`String.toFloat`; rendering is `String.from`.

```ant
var n = 7
var ratio = float64(n) / 2.0      // 3.5
var small = int8(n)               // ok
var bad = int8(n * 100)           // panic: out of range
var worse = int8(300)             // compile error: out of range
```

A declaration that writes a numeric type takes a number literal as it is, as in
`let mask: byte = 0xFF` (see Inference).

### Records

A record type lists named fields. A record literal names the type and lists the fields, as in Go.
Fields are mutable, and there is no `readonly` or frozen form. Strings, time values, and patterns
are immutable; records, arrays, maps, sets, and `Bytes` are not, and goroutines share them under the
sync objects of section 9.

```ant
type Point = { x: float64, y: float64 }

var p = Point{ x: 1.0, y: 2.0 }
p.x = 3.0
```

Every record value has a name; there are no anonymous record literals. The head of a literal is an
identifier path, so a type reached through a namespace (section 10, Namespaces) is written
`Geometry.Point{ x: 1.0 }`. Type arguments are never written there. A bare identifier is a shorthand
entry: `Point{ x, y }` means `Point{ x: x, y: y }`, the same shorthand destructuring uses. Map
literals follow the same two rules (see Arrays and maps).

The name is part of the value: a literal stores the tag of its head in the record. The interpreter
keeps the field names so that `ant run` can reject a literal with a missing or unknown field and
render fields in declaration order, and the field defaults so that it can fill in an omitted field;
it keeps no field type. A tag is compared only by identity, and a tag reached through an import or
an alias is the same tag. The checker identifies the type by the same tag, so two declarations with
the same fields are different types. `type B = A` is a compile error when `A` is a record or named
primitive type, since it would mint a second tag for one type. Declare the fields, or the base type,
again instead.

A record has no dynamic access: `p["x"]` is a compile error, and `for` does not iterate a record.
When the keys are data rather than part of the type, use a `Map`.

A named record type accepts only values that carry its tag. An anonymous record type, written in an
annotation as `{ name: string }`, accepts any record with at least those fields, whatever its tag.
This is structural width subtyping, and it is how a function takes "anything with a name". A record
literal must give every field of its named type that has no default (see Field defaults), and an
entry for a field the type does not list is a compile error, which catches typos.

```ant
type Named = { name: string }
type Person = { name: string, age: int }
func greet(n: { name: string }): string { "hi ${n.name}" }

var user = Person{ name: "ada", age: 36 }
greet(user)                                 // ok: user has a name field
var n: Named = user                         // compile error: a Person is not a Named
greet(Named{ name: "ada", age: 36 })        // compile error: Named has no field age
```

The spread `...` copies all fields of a record into a new literal; later fields win. The tag comes
from the head, so a spread also converts between record types with the same fields. The operand must
have a named record type: a value of anonymous record type may carry fields its type does not list,
and the spread would copy them too.

```ant
type Vec = { x: float64, y: float64 }

var moved = Point{ ...p, x: 0.0 }
var v = Vec{ ...p }                        // a Vec with the fields of p
```

Records, arrays, maps, and sets are reference values: assigning or passing one shares it, and a
change made through one name is visible through every other. `==` compares structure, never
identity. Two records are equal when they carry the same tag and their fields are equal; the table
of Kinds gives what `==` compares for every other type, which is identity only for functions, tags,
sync objects, generators, handles, and listeners. The comparison recurses with `==` over every
run-time field, including fields the static type does not mention, so it agrees with `String.from`
and `Json.stringify`. A pair of values already under comparison counts as equal, so cyclic
structures compare in finite time. Identity is a library call: `Record.same`, `Array.same`,
`Map.same`, `Set.same`, and `Bytes.same` report whether two names refer to one value.

```ant
var p = Point{ x: 1.0, y: 2.0 }
var q = p
q.x = 5.0
p.x                               // 5.0: one record under two names
p == Point{ x: 5.0, y: 2.0 }      // true
Record.same(p, q)                 // true
Record.same(p, Point{ ...p })     // false
```

### Field defaults

A field of a record type that a `type` declaration declares may give a default after `=`, and a
record literal may leave out any field that has one. A field without a default must still be given.
There are no zero values: a field gets a default only by declaring one. A default belongs to
literals only and changes nothing about the type: every value has every field, so reading
`s.workers` needs no narrowing, an anonymous record type `{ workers: int }` still accepts a
`Server`, and `==`, `String.from`, `Json.stringify`, and destructuring see every field.

```ant
type Server = {
  addr: string,
  workers: int = 4,
  verbose: bool = false,
  tags: Array[string] = [],
}

var s = Server{ addr: ":8080" }                 // workers: 4, verbose: false, tags: []
var t = Server{ addr: ":9090", verbose: true }
var u = Server{ workers: 8 }                    // compile error: missing field addr
```

Only the record body of a `type` declaration takes defaults. A default in an anonymous record type,
in a record type nested in another type, or in a record that is a member of a union is a syntax
error, since no literal could name the record it would belong to.

A literal evaluates its entries and spreads first, as in Records. Then each field still without a
value takes its default, in declaration order. A default is evaluated only when it is used, and
afresh each time, as a parameter default is per call: `tags` above is a new array in each `Server`,
while `tags: Array[string] = shared` reads the variable each time and shares the one array it holds.
A field that an entry or a spread gives never evaluates its default, so a spread converts to a
record type with more fields when the extra ones have defaults: with `z: float64 = 0.0` declared,
`Point3{ ...p }` fills `z`.

A default is evaluated in the scope of its declaration, not of the literal. It sees the declaring
module's top-level names, its imports, the prelude, and the types visible where its type is
declared, local types included, since each of those has one tag for the whole run (see Type
declarations). It does not see the other fields of the record. A default of a local type may not
name a variable, a function bound with `var`, or a parameter of an enclosing block or function,
since the one tag cannot close over the variables of one run of the block; that is a syntax error. A
default lies outside every boundary (section 5), as a library's top-level initializer does, so
`return` and `try` in it, outside a lambda, are syntax errors too, as are a `break` or `continue`
outside a loop of its own and a `defer` outside a block of its own.

```ant
// config.ant
var defaultPort = 8080

export type Config = {
  host: string,
  port: int = defaultPort,
  retries: int = 3,
  headers: Map[string, string] = Map{},
}
```

A module that imports `Config` fills in its defaults from `config.ant`'s scope:

```ant
import "./config.ant" { Config }

var c = Config{ host: "example.com" }            // port: 8080, read from config.ant's scope
var d = Config{ ...c, retries: 5 }               // every field from c; no default runs
c.headers["accept"] = "text/html"                // d.headers is the same map as c.headers
var e = Config{ host: "example.com" }            // e.headers is a new, empty map
```

The checker checks each default against its field's type as the expected type, so `[]`, `Map{}`, and
`null` need no annotation, and a number literal takes a numeric field type, as `size: uint16 = 512`
does (see Inference). In a generic record the type parameters are rigid in a default, as in a
generic function's body: `type Bag[T] = { items: Array[T] = [] }` is fine for every `T`, and
`type Box[T] = { value: T = 0 }` is a compile error. An omitted field takes no part in solving a
literal's type arguments, so `Bag{}` fixes nothing and needs an expected type, as `[]` does:
`var b: Bag[int] = Bag{}`.

A default runs at the literal, so a failure in it shows there. One that reads a top-level `var` of
its module before that variable's initializer has run panics, as a function that reads it would
(section 10). One that builds its own type, `type Node = { next: Node | null = Node{} }`, recurses:
evaluating a default counts as a call, so it panics when the call depth exceeds the runtime's limit
(section 12, Runtime panics).

A default suits a field that callers set independently of the others: a timeout, a flag, a list that
starts empty. Fields that must agree, such as `min` and `max`, stay required, or the type gets a
function that checks them together, since a caller who sets only one could break the invariant
without writing either value wrong. A field every caller should decide stays without a default, so
that adding it makes every literal fail to check until someone does.

### Named primitive types

A `type` declaration whose body is one of the twelve primitive types, the ten numeric kinds, `bool`,
and `string`, also creates a new nominal type, with its name as the tag. A value of it is a
primitive carrying the tag, built by calling the type name with one argument of the base type,
exactly as `byte(255)` builds a `byte`. A literal cannot carry the tag, because the interpreter
never sees an annotation. Calling the base type name on it, `string(id)` or `int(count)`, gives the
payload back. The type is assignable only to itself, never to its base or to another type over the
same base, which is what keeps two kinds of identifier apart.

```ant
type UserId = string
type AccountId = string
type Meters = float64

var id = UserId("u-1")                       // a string carrying the UserId tag
var raw = string(id)                         // "u-1"
var other: AccountId = id                    // compile error: a UserId is not an AccountId
var same = id == UserId("u-1")               // true: same tag, equal payload
var d = Meters(3.0) * Meters(2.0)            // Meters: operators need both operands of one tagged type
var e = Meters(3.0) * 2.0                    // compile error; unwrap or tag the other operand
var byUser: Map[UserId, Account] = Map{}     // keys work, since == works
```

An arithmetic operator applies to two values of one named primitive type when it applies to the
base, and the result has that type. A comparison on them is a plain `bool`, as is `==`, which
follows the equality rule of section 5 and never panics. Mixing a tagged value with a plain one, or
two different tags, in arithmetic or a comparison is a compile error and a kind panic. Library
functions take the base kinds, so `String.length(id)` needs `string(id)`, while `len(id)`, like the
conversions, unwraps it (section 11, Prelude).

In expression position `UserId` is its constructor, a function from the base type to `UserId`, in
the checker as in the interpreter. The name binds a function value that carries the tag, so
`UserId is func` holds and `Array.map(raw, UserId)` tags every element. `is UserId` tests the tag,
so `UserId | string` and `UserId | AccountId` are distinguishable unions. A type parameter the body
does not mention is allowed: `type Id[T] = string` gives `Id[User]` and `Id[Account]` as distinct
static types over one tag, and a union of the two is rejected, since they share it. Only an expected
type fixes such a parameter, for the constructor used as a value as for a call of it:
`var ids: Array[Id[User]] = Array.map(raw, Id)` is fine, and without the annotation `T` is a type
parameter that nothing fixes (see Inference). `Ok[T]` and `Err[E]` stay records rather than taking
this form, because a tag over an arbitrary payload needs a field to get the payload out, and a
record with one field is exactly that.

### Arrays, maps, and sets

```ant
var xs: Array[int] = [1, 2, 3]
var more = [...xs, 4]                       // spread copies elements
var ages = Map{ ada: 36, linus: 54 }        // Map[string, int]
var keyed = Map{ (name): 1, 7: "seven" }    // computed and non-string keys
var empty: Map[string, int] = Map{}
var tags = Set.of(["red", "blue"])          // Set[string]
var seen: Set[int] = Set.of([])
```

Square brackets build arrays. The type of an array is `Array[T]`: square brackets after a type hold
its type arguments, at least one, so `int[]` is a syntax error and not an array type. A map literal
is `Map{ key: value, ... }`, with the same type-name prefix as a record literal. A key that is a
single word, an identifier or a keyword, is the string of that word, as in JavaScript, so
`Map{ name: 1 }` has the key `"name"`. Any other expression is evaluated as the key, and a
parenthesized identifier `(name)` is the variable. A bare identifier alone is shorthand:
`Map{ name }` means `Map{ "name": name }`. In both brace literals, then, a bare word before `:` is a
name: the field of a record, the string key of a map.

`Array[T]` is dense and growable. `Map[K, V]` keys compare the way `==` does, so a record or an
array can be a key. A map keeps insertion order: `for`, `Map.keys`, `Map.values`, `Map.entries`, and
rendering visit entries in the order their keys were first inserted. Replacing a value keeps the
entry's position and its key, as in Go: a key `==` to one already in the map, such as `-0.0` after
`0.0`, replaces the value only; a key removed and inserted again goes to the end. A key is hashed
when it is inserted, and mutating it afterwards is a program error like a data race: memory stays
safe, but the entry may become unreachable. Section 11 covers the operations.

`Set[T]` holds each `==` value at most once, and is otherwise a map without values: members compare
the way keys do, so a record or an array can be one, it keeps insertion order, and a member is
hashed when it is added, so mutating it afterwards is the same program error. A set has no literal
and no indexing. `Set.of` builds one from an array, `Set.has` asks for a member, and `for` visits
the members in order. Two sets are `==` when they have the same members, in any order, as two maps
are when they have the same entries.

### Kinds

Every value carries a kind, and some carry a tag (section 12). This table is the one list of what
each type's values are at run time; the rules on unions, `is`, `==`, and rendering below and in
sections 5, 11, and 12 follow it. The `is` column is what `is` accepts for the type, which is also
the type's discriminator in a union; a type with none cannot be tested by `is`. The union column
says which members a union may hold beside it, and Unions below gives the reasons.

A kind is what the runtime sees, not a type. Types that share a kind stay distinct to the checker:
`File.Handle` and `Net.Listener` are both resources, `Array[int]` and `Array[string]` both arrays,
and neither pair is assignable either way. Only the `is` column decides what a program can tell
apart at run time.

| Type                                                                            | Kind                         | `is`                       | `==` compares                                | `String.from`                               | In a union                                                                   |
| ------------------------------------------------------------------------------- | ---------------------------- | -------------------------- | -------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------- |
| `int8` … `uint64`, `float32`, `float64`, `int`, `byte`                          | the numeric kind of its name | its name                   | the value; IEEE 754 for floats               | `42`, `1.5`                                 | once                                                                         |
| `bool`                                                                          | `bool`                       | `bool`                     | the value                                    | `true`                                      | once                                                                         |
| `string`                                                                        | `string`                     | `string`                   | the code points                              | itself; quoted inside a container           | once                                                                         |
| `null`                                                                          | `null`                       | `null`                     | nothing; all are equal                       | `null`                                      | once                                                                         |
| `void`                                                                          | `void`                       | `void`                     | nothing; all are equal                       | `void`                                      | once                                                                         |
| `Bytes`                                                                         | bytes                        | `Bytes`                    | the bytes                                    | `Bytes(89 50)`                              | once                                                                         |
| `Html`                                                                          | html                         | `Html`                     | the nodes: kinds, names, attributes, strings | the markup                                  | once                                                                         |
| `Array[T]`                                                                      | array                        | `Array`                    | the length and the elements in order         | `[1, 2]`                                    | once, whatever `T`                                                           |
| `Map[K, V]`                                                                     | map                          | `Map`                      | the key set and the value per key            | `Map{ "a": 1 }`                             | once, whatever `K` and `V`                                                   |
| `Set[T]`                                                                        | set                          | `Set`                      | the members                                  | `Set.of([1, 2])`                            | once, whatever `T`                                                           |
| a named record type                                                             | record                       | its name, which is the tag | the tag and the fields                       | `Point{ x: 1.0, y: 2.0 }`                   | once per tag                                                                 |
| an anonymous record type                                                        | record                       | none                       | as for the record's tag                      | as for the record's tag                     | at most one, and no named record type                                        |
| a named primitive type                                                          | tagged primitive             | its name, which is the tag | the tag and the payload                      | `UserId("u-1")`                             | once per tag                                                                 |
| a function type                                                                 | func                         | `func`                     | identity                                     | `func`; a constructor as its type's name    | once, whatever the signature                                                 |
| a time type of `stdlib.md`                                                      | time                         | its name, `Time.Instant`   | the tag and the fields                       | an RFC 9557 string, or a zone's identifier  | once per tag                                                                 |
| `Regex.Pattern`                                                                 | regex                        | `Regex.Pattern`            | the normalized source and the flags          | `/a\/b/i`                                   | once                                                                         |
| `Mutex`, `RwMutex`, `WaitGroup`, `Once`, `Cond`, `Atomic`, `Channel`, `Context` | sync                         | none                       | identity                                     | its type's name, `Mutex`                    | at most one type of these rows                                               |
| `Random`                                                                        | random                       | none                       | identity                                     | `Random`                                    | at most one type of these rows                                               |
| `File.Handle`, `Net.Listener`, `Cmd.Process`                                    | resource                     | none                       | identity                                     | its type's name, `File.Handle`              | at most one type of these rows                                               |
| `Reflect.Type[T]`, `Reflect.ErasedType`                                         | type                         | none                       | the type denoted (Types as values)           | the type in annotation syntax, `Array[int]` | at most one type of these rows                                               |
| `Reflect.Decl`                                                                  | declaration                  | none                       | identity                                     | the declared name, `Box`                    | at most one type of these rows                                               |
| `Reflect.Value`                                                                 | reflected value              | none                       | the type, then the value                     | `Reflect.Value(42: int)`                    | at most one type of these rows                                               |
| a type parameter                                                                | its argument's               | none                       | as for its argument                          | as for its argument                         | only `null`, `void`, type parameters, and named types without type arguments |
| an interface                                                                    | its value's                  | none                       | as for its value                             | as for its value                            | at most one, and only beside `null` and `void`                               |

An opaque type of a built-in package (section 10, Declaration files), as `Db` of `ant/sqlite`, is a
resource, in the row of `File.Handle`.

A tag, the value a `type` declaration binds, is not a type in this table: no annotation names it. It
compares by identity and renders as its type's name. Section 11 gives the full rendering of numbers,
strings, and containers, and `stdlib.md` that of time values.

### Unions

`A | B` is a type whose values belong to `A` or to `B`. In a type, `|` builds a union; in an
expression, it is the pipe (section 5). A union may span several lines when each continuation line
starts with `|`. A function type's return type extends as far right as possible, so `func(T): A | B`
returns `A | B`; parenthesize the function type to put it inside a union.

```ant
type Id = int | string

func describe(id: Id): string {
  if id is int { "number ${id}" } else { "text ${id}" }
}
```

A nullable type is written `T | null` (section 7).

`never` has no values, so a union drops it: `never | null` is `null`, and a union of only `never` is
`never`. This holds after substitution too, so `Reflect.nullable(type(never))` is `type(null)`.

The members of a union must be distinguishable at run time, because `is` has only kinds and tags to
look at. A member's discriminator is its `is` column in the table of Kinds: the kind for a
primitive, `null`, `void`, and `Bytes`; the word `Array`, `Map`, `Set`, or `func`, type arguments
not counting; and the tag for a named record or primitive type, a time type, and `Regex.Pattern`.

A union may contain each discriminator at most once, so `Array[int] | Array[string]` is a compile
error and `Array[int | string]` is the type to write, while `int | float64` is fine. The rule
applies to every union the checker forms, not only to those written in an annotation: an `if` whose
branches join to `Array[int] | Array[string]`, a field read through a union whose members declare it
as `Array[User]` and `Array[Order]` (see Tagged unions), or a variable assigned `Box[int]` on one
path and `Box[string]` on another is a compile error at the join, which says to narrow first or to
give the whole an expected type.

An anonymous record type has no discriminator and cannot be the target of `is`, so a union may
contain at most one, as in `{ name: string } | null`, and never alongside a named record type. The
reason is that width subtyping lets a value in by shape while `is` tests only the tag, which carries
no type arguments:

```ant
type Box[T] = { value: T }
type Mixed = Box[int] | { value: string }        // compile error, and here is why

func increment(b: Mixed): int {
  if b is Box { b.value + 1 } else { 0 }        // a Box[string] enters through the anonymous member and passes the test
}
```

A type parameter has no discriminator either. It may share a union only with `null`, `void`, other
type parameters, and named record or primitive types that take no type arguments. `T | null`,
`T | NotFound`, and `Ok[T] | Err[E]` are fine; `T | Array[int]` would become ambiguous once `T` is
an array, and `T | Box[int]` once `T` is a `Box[string]`. With these two restrictions every value in
a union carries the discriminator of one declared member at that member's type arguments, and the
checker's work for `is` and for exhaustive chains is one lookup per member. Inside a generic body
the types that two type parameters of a union stand for are not known, so `is` asks more of them
there when its target takes type arguments (section 5, `is`).

Substituting type arguments forms unions too, and the same rules apply where the arguments are
written. `type Either[A, B] = A | B` is allowed, since two type parameters may share a union, but
`Either[Box[int], Box[string]]` repeats a tag and `Either[Box[int], { value: string }]` is the
`Mixed` type above, so both are compile errors at the use. The use answers for every type its
arguments reach, through alias bodies and record fields at any depth: with
`type Holder[A, B] = { either: Either[A, B] }`, `Holder[Box[int], Box[string]]` is the same error,
whether written in an annotation or a type expression or solved as the result of a generic call.

The sync types, `Random`, `File.Handle`, `Net.Listener`, `Cmd.Process`, and the four types of
section 11, Reflect, `Reflect.Type[T]`, `Reflect.ErasedType`, `Reflect.Decl`, and `Reflect.Value`,
have no discriminator either, because `is` does not accept them. A union may contain at most one of
them, and it is narrowed by testing the other members: after `m != null`, an `m` of type
`Mutex | null` is a `Mutex`.

An interface (Interfaces, below) has no discriminator and no closed set of members, so a union holds
it only beside `null` and `void`: `Shape | null` is fine, `Shape | Error` is a compile error, and
`Result[Shape, Error]` wraps the two instead.

### Tagged unions

A union of named record or primitive types is a tagged union: the tag each value carries tells the
members apart. `s is Circle` tests the tag (section 5). In the branch it guards, `s` has type
`Circle`; in the `else` branch, `s` has the union minus `Circle` (section 7). No field tells the
members apart and there is no pattern matching: `is` with `if` is the only way to narrow a union of
records.

```ant
type Circle = { radius: float64 }
type Rect = { width: float64, height: float64 }
type Empty = {}
type Shape = Circle | Rect | Empty

var s: Shape = Circle{ radius: 2.0 }

func area(s: Shape): float64 {
  if s is Circle { 3.14159 * s.radius * s.radius }
  else if s is Rect { s.width * s.height }
  else if s is Empty { 0.0 }
}

if s is Circle { println(s.radius) }
```

The chain in `area` has no final `else` and still has type `float64`: after the third test `s` has
no member left, so the checker knows the chain is complete (section 5, `if`). Adding a member to
`Shape` later breaks the chain, and `area` fails to check until it handles the new member. That is
the exhaustiveness check. A union of empty records is an enumeration, and each member is also a type
of its own that a function can take as a parameter.

Through a value of union type, a field can be read when every member declares it and the union of
the members' field types is itself a valid union (see Unions); that union is the field's type.
Otherwise narrow the value first. A field can never be assigned through a union type: narrow first,
then assign.

`Result[T, E]` is a standard tagged union of `Ok[T]` and `Err[E]` (section 8).

### Function types

A function type lists parameter types and the return type. Parameter names are optional and only
document intent: a call through a function value is always positional (section 6). The return type
extends as far as it can, so `func(): int | Meters` is a function returning `int | Meters`; for a
union with a function type, parenthesize the function type: `(func(): int) | Meters`.

```ant
type Predicate[T] = func(T): bool
type Handler = func(request: Request): Response
```

### Generics

Type parameters go in square brackets after the name, at least one, as type arguments do. They apply
to types and functions.

```ant
type Pair[A, B] = { first: A, second: B }

func swap[A, B](p: Pair[A, B]): Pair[B, A] {
  Pair{ first: p.second, second: p.first }
}
```

Type arguments are never written at a call site. They are solved from the expected type and the
arguments (see Inference). When nothing fixes a type parameter, annotate the result.

```ant
var xs = Array.map([1, 2, 3], { x * 2 })   // Array[int]
var ys: Array[string] = []                  // annotation needed
```

A type parameter may carry a bound, written `[T: Bound]`, where the bound is any type but a type
parameter, its own or another's: `[T: T]` and `[T: U, U: R]` are compile errors, as is an alias that
expands to one. A bound may name the other type parameters of the same declaration, earlier or
later, and a solution is checked against the bound with their solutions in place: with
`[T, U: Array[T]]`, `f(1, [2])` sets `U` to `Array[int]`. A solution for `T` must be assignable to
the bound, and when the bound is a union, the solution must be a single type assignable to one
member of it, never a union: `[T: Ordered]` admits `int` or `string`, not `int | string` and not
`Ordered` itself, and `[T: { name: string } | null]` admits a `Person`. Inside the body, `T` is
known only to be assignable to its bound: the fields of a record bound can be read and assigned, a
field every member of a union bound declares can be read as through the union, and an operator
applies to `T` when it applies to every member of the bound. That is sound only because `T` stands
for one type within one member, which is what the restriction guarantees:

```ant
func bigger[T: Ordered](a: T, b: T): T { if a > b { a } else { b } }

func choose(a: Number, b: Number): Number {
  bigger(a, b)                      // compile error: T would be Number, a union; narrow a and b first
}
```

Without a bound, `T` is opaque; `==`, `Map` keys, and `Set` members still work, because they work on
every type. A bounded parameter is tested by `is` as a value of its bound is (section 5, `is`), so
with `[T: Ordered]`, `x is string` narrows `x` to `string`, and with `[T: { name: string }]`,
`x is Person` narrows `x` to `Person`. The narrowed `x` is a plain `string` and no longer a `T`, so
it cannot be returned where a `T` is expected; a copy taken before the test keeps the `T`, as in
`orDefault` below. Bounds are the way to accept any array whose elements have a given field, since
type arguments are invariant and `Array[Person]` is not an `Array[{ name: string }]`. Nothing
changes at run time: a call never checks a bound.

```ant
func max[T: Ordered](a: T, b: T): T { if a > b { a } else { b } }
func names[T: { name: string }](xs: Array[T]): Array[string] { Array.map(xs, { x.name }) }

func orDefault[T: Ordered](x: T, fallback: T): T {
  var original = x
  if x is string {
    if x == "" { fallback } else { original }   // not x: here it is a string, no longer a T
  } else {
    x
  }
}

names(people)                     // ok with Array[Person]: T = Person, which has a name
max(1, 2)                         // int
max(1, 2.0)                       // compile error: int and float64 are different T
```

The bound of a generic type's parameter holds wherever the type is written, in an annotation, a
literal whose arguments are inferred, a type expression, or another declaration: each type argument
must be assignable to its bound, and fit a union bound by the rules above. With
`type B[T: string] = { v: T }`, `B[int]` is a compile error. Inside a generic declaration or
function, a type parameter given as an argument fits when its own bound does, so
`type W[X: string] = { b: B[X] }` checks and `type V[X] = { b: B[X] }` does not. A type expression
that breaks a bound panics in an unchecked program (section 12).

A bound may be an interface (Interfaces, below), and every interface is a bound: inside the body a
`T` bounded by `Shape` has the functions `Shape` lists, called through `.`, and a solution must
satisfy the interface, as a single type when the bound is a union. There are no `where` clauses and
no type parameters that take type arguments. A user type cannot customize `String.from` or ordering,
so records sort through `Array.sortBy` or `Array.sortWith`, or through a `compare` of their own
behind an interface bound. A generic type with different type arguments is a different type:
`Array[Circle]` is not an `Array[Shape]` (see Assignability).

### Type declarations

`type` declares a name at the top level of a module or in a block. The body decides what the name
means:

- A record type creates a new type with that name as its tag, marked as a record tag (see Records).
- A primitive type creates a new type as well, and the name binds the type's constructor, a function
  value that carries the tag and its base kind (see Named primitive types).
- Any other body makes the name an alias. Its tag is marked as an alias tag, which neither a record
  literal, a constructor call, nor `is` accepts, since an alias has no runtime identity. An alias is
  interchangeable with its body: `type Id = int | string` is the union written out, and
  `type Shape = Circle | Rect` likewise.

Whatever the body, the declaration keeps it, with its type parameters and the scope it was declared
in, for a type expression that reaches the type (see Types as values). A record's fields then have
their types beside the names and defaults the tag already keeps, an alias has the body it expands
to, and a named primitive type has its base.

A type may refer to itself through a record, array, map, set, or function type, so
`type Tree = { value: int, children: Array[Tree] }` is fine; `type A = A | null`, or a cycle of
plain aliases, is a compile error, as is one through an alias that passes its argument through, such
as `type A = Id[A]` with `type Id[T] = T`. An alias whose body is a union, or another type's name,
may also not name itself, directly or through other aliases, in a union inside that body:
`type P = Array[P | int] | null` is a compile error, since the outer union is formed from the inner
one, which is formed from the alias. The same recursion is fine where the body is the container, as
in `type L = Array[L | int]`, or through a named record type, as in
`type Node = { children: Array[Node | int] }` with `type Tree = Node | null`.

An alias is recursive when it lies on a cycle of the graph whose edges lead from an alias to every
declaration its body names, type arguments included, and from a record to nothing: a named record
type is compared by its tag and type arguments and its fields are never expanded, so recursion
through them is finite, while its type arguments are compared, so they do not break a cycle. A
parameter's bound adds no edge, since nothing expands it. A recursive alias takes no type
parameters, and neither does any alias on its cycle. `type Nest[T] = Array[Nest[T]] | Box[T]` is a
compile error, as is `type Tree[T] = Box[Tree[T]] | Leaf`, since `Box`'s argument does not break the
cycle, and `type Wrap[T] = Array[A] | Box[T]` with `type A = Wrap[int]`, reported at `Wrap`. Such
recursion goes through a record's field instead: `type Nest[T] = NestNode[T] | Box[T]` with
`type NestNode[T] = { items: Array[Nest[T]] }` is fine. So is `type Doc = Opt[Array[Doc]]` with
`type Opt[T] = T | null`, since `Opt` is not on the cycle: its body never names `Doc`. `Json.Value`
is recursive and takes no type parameters.

A generic record type that refers to itself, directly or through other generic types, passes its own
type parameters unchanged and in order, so that every level is the same instantiation:
`type List[T] = { value: T, next: List[T] | null }` is fine. A compile error at the declaration is
`type N[A, B] = { kids: Array[N[B, Box[A]]], names: Map[string, A | B] }`, since `N[int, string]`
would hold `N[string, Box[int]]`, which holds `N[Box[int], Box[string]]`, whose `A | B` repeats a
tag (see Unions), and so is `type Chain[T] = { next: Chain[Box[T]] | null }`: a use is checked
against every instantiation it reaches, and with the rule there are finitely many. Only a record's
field can lead a generic type back to itself, so the rule is a record's alone.

A `type` in a block keeps a shape next to its one use, since a record value always needs a named
type. It is visible throughout its block, as a top-level type is throughout its module, so the types
of one block may refer to each other in any order, and it follows the shadowing rules of section 3.
As a statement it is `void`. Each declaration has one tag for the whole run, made once and not each
time the block runs, so every call of `tally` below builds values of one type, which `==` compares
as usual. Its body may not mention a type parameter of the enclosing function, which would make the
one tag stand for a different type in each call, and its name may not be one, which is a syntax
error like shadowing a prelude name. For the same reason its field defaults may name the block's
types but none of its variables (see Field defaults). A local type is never exported and has no
functions declared on it, since `export` and `func` appear only at the top level. Its values may
still leave the block, as the inferred return type of `origin` below, and code outside then uses
them without naming the type.

```ant
func tally(words: Array[string]): Array[string] {
  type Count = { word: string, n: int }
  var counts: Map[string, Count] = Map{}
  for w in words {
    var c = counts[w] ?? Count{ word: w, n: 0 }
    c.n += 1
    counts[w] = c
  }
  Map.values(counts) | Array.sortBy({ -x.n }) | Array.map({ "${x.word}: ${x.n}" })
}

func origin() {
  type Origin = { x: int, y: int }
  Origin{ x: 0, y: 0 }
}

var o = origin()                           // o.x is 0; Origin cannot be named here

func wrap[T](v: T): Array[T] {
  type Box = { value: T }                  // compile error: Box cannot mention T of wrap
  [v]
}
```

A type name is also a namespace holding the functions declared on it (section 6, Functions on types;
section 10, Namespaces). It is an expression only as the head of a record literal, as the target of
`is`, as the left side of `.` naming one of its functions, or, for a named primitive type, as its
constructor. Anywhere else it is a compile error, since a type has no value. A type as a value is
written `type(T)` (see Types as values), which takes any type, not only a name. There are no classes
or prototypes; an interface is a declaration of its own (Interfaces, below).

### Interfaces

`interface` declares a name at the top level of a module, and `export interface` exports it. The
body lists signatures, one per line, each in the syntax of a function type with parameter names. The
first parameter of each is the receiver and has the type `Self`, exactly: the satisfying type. A
signature whose first parameter has another type is a syntax error, a parameter takes no default,
and a signature declares no type parameters of its own, though the interface may. The body has at
least one signature, so no interface is satisfied by everything and none is a top type. An alias may
name an interface, `type Drawable = Shape`, and stands for it as any alias does.

```ant
interface Shape {
  area(s: Self): float64
  name(s: Self): string
}

interface Container[T] {
  get(c: Self, i: int): T | null
  size(c: Self): int
}
```

A type `S` **satisfies** `I` when, for each function `f` of `I`, the call `.f(…)` on an `S` resolves
to a namespace function, not a field (section 5, Calls through `.`), visible where the checker asks,
whose type with `Self` replaced by `S` is assignable to `f`'s signature. That is: `S` satisfies `I`
when every call the interface promises checks on an `S`. Nothing declares that it does, as in Go. A
generic type satisfies an interface for each instantiation its functions cover:
`func Box.show[T](b: Box[T]): string` makes every `Box[X]` a `Show`. Built-in types satisfy
interfaces by the same rule, so `string`, `Array[T]`, and `Bytes` are all
`interface Sized { length(s: Self): int }`, and a `File.Handle` is a `Sink` below without a wrapper.

Visibility is the checker's, at the place it asks: where a value is widened to the interface, a
bound is solved, or one interface is assigned to another. A type whose `writeLine` is not exported
is therefore a `Sink` inside its module and not outside it. The interpreter checks no privacy, so
the function is still called through the interface from any module the value reaches.

Satisfaction is checked as assignability is (Assignability, below): a pair under test counts as
satisfied, so `interface Node { next(n: Self): Node | null }` holds for
`func Tree.next(t: Tree): Tree | null`. Type arguments stay invariant inside it, which is the first
thing a tree runs into: `Array[Tree]` is not an `Array[Node]`, so a `children` that returned the
field as it is would not satisfy `Node`, and the copy widens, as every container does.

```ant
interface Node {
  children(n: Self): Array[Node]
}

type Tree = { kids: Array[Tree] = [] }

func Tree.children(t: Tree): Array[Node] { [...t.kids] }   // a Node; returning t.kids, an Array[Tree], would not be
```

**As a type.** An interface whose signatures mention `Self` only as the receiver is a type. A value
of a satisfying type is assignable to it, as is a union whose every member satisfies it, and so is a
value of an interface that has all of its functions. Containers stay invariant: `Array[Circle]` is
not an `Array[Shape]`, and `[...circles]` widens. An interface value is the value itself, with no
box: `==`, `String.from`, and `Json.stringify` see the value. `is` narrows it to a satisfying type,
and the `else` branch keeps the interface, since the set of satisfying types is open (section 5,
`is`).

```ant
var shapes: Array[Shape] = [Circle{ radius: 1.0 }, Rect{ width: 2.0, height: 3.0 }]
var total = shapes.map({ x.area() }).sum() ?? 0.0

for s in shapes {
  if s is Circle { println(s.radius) }
}
```

**As a bound.** Every interface is a bound. One that mentions `Self` beyond the receiver is only a
bound, since a value of it could pass a `Circle` and a `Rect` to one `compare`:

```ant
interface Compare {
  compare(a: Self, b: Self): int
}

type Job = { priority: int, name: string }

func Job.compare(a: Job, b: Job): int { b.priority - a.priority }

func sorted[T: Compare](xs: Array[T]): Array[T] { xs.sortWith(func(a: T, b: T): int { a.compare(b) }) }

var queue: Array[Compare] = []       // compile error: Compare is a bound only
```

A union solves an interface bound only when the interface is a type, matching the rule that a union
bound takes a single type, never a union (Generics).

**Type or bound.** For an interface that is a type, both forms are legal and behave the same at run
time, where types are erased. They differ only in what the checker accepts. `xs: Array[Shape]` takes
a mixed array but not an `Array[Circle]`, since containers are invariant, and its results are
`Shape`s. `[T: Shape](xs: Array[T])` takes either, `T = Shape` for a mixed array, and its results
keep `T`, so `largest` of an `Array[Circle]` is a `Circle`. The guide is the one Generics gives for
union bounds, `choose(a: Number, b: Number)` beside `bigger[T: Ordered]`: take the interface, and
use a bound when the result must keep the caller's type.

**What an interface is not.** It is not a value or a namespace: `Shape.area` and `is Shape` are
compile errors. `is` cannot test an interface, because at run time it could test names but not
signatures. It has no discriminator, so a union holds it only beside `null` and `void` (Unions). It
is declared only at the top level, since only top-level types have functions. It is not data either:
a type expression may not reach an interface, so `type(Shape)` and `type(Scene)` with
`type Scene = { shapes: Array[Shape] }` are compile errors, and `Reflect` has no shape for one
(Types as values). The interpreter keeps nothing of an interface: the declaration is parsed and
discarded, like an annotation, so in an unchecked program `Shape` is a name nothing binds, and every
dynamic call goes through `.`.

**Choosing between the tools.** A closed set of variants is a union, narrowed with `is` and checked
for exhaustion. An open set is an interface, called with `.`. A function from the receiver's own
namespace may be called with `.`, `xs.map(f)`, or through the namespace, `xs | Array.map(f)` and
`Array.map(xs, f)`: all three are legal, the language treats them alike, and `ant fmt` keeps the one
the author wrote; which reads best depends on context. Any other function, a module's or another
namespace's, is called plainly or through `|`: `xs | Iter.fromArray()`, `v | Json.stringify()`,
`n | Port()`. State captured at construction, such as a handler and its configuration, stays a
record of closures.

### Types as values

`type(T)` is a **type expression**: the type `T` as a value. `T` is any type an annotation could
hold, and the parentheses end it, so `type(int | null)` is the union and `type(int) | f()` pipes a
type value. `type` followed by `(` is always a type expression, and `type` followed by a name is
always a declaration, since a declaration cannot start with `(`. One token decides, wherever the
form appears, so a block can end in one, as in `func elem(): Reflect.Type[int] { type(int) }`. An
`if` that picks a type at run time erases both branches,
`if wide { Reflect.erase(type(int64)) } else { Reflect.erase(type(int32)) }`, since
`Reflect.Type[int64]` and `Reflect.Type[int32]` are two types that no union may hold (section 11,
Reflect). It is a keyword form, not a call: its contents are type syntax, `type` alone is not a
value that could be passed or piped, and it takes a type, never a value. Unlike Python's `type(x)`
or JavaScript's `typeof x`, it does not ask what a value is, and `type(config)` on a variable is a
compile error that says so. `T` may not reach an interface, directly or through the fields and
bodies of the declarations it names, since an interface has no run-time identity and no members a
format could decode into (Interfaces); typed decoding targets a union, whose members it can name.

```ant
type Config = { name: string }

var a = type(int)                          // Reflect.Type[int]
var b = type(Array[Config])                // Reflect.Type[Array[Config]]
var c = type(int | null)                   // Reflect.Type[int | null]
println(b)                                 // Array[Config]
println(a == type(int64))                  // true: int is int64
```

- **Static type.** `type(T)` has type `Reflect.Type[T]` (section 11, Reflect), an opaque generic
  type of the prelude. It is invariant like every generic type, and `T` is solved from the argument
  as usual, so `func decode[T](text: string, t: Reflect.Type[T]): T` called as
  `decode(text, type(Config))` returns a `Config`. A call solves type parameters from its arguments
  left to right (Inference), so a function that takes both a `Reflect.Type[T]` and a value of type
  `T` takes the type first. Then the token fixes `T` and the value is checked against it:
  `Reflect.valueOf(type(int | null), 42)` and `Reflect.valueOf(type(Array[int]), [])` both check,
  where with the value first `42` would fix `T` as `int` and `[]` would have no element type.
- **Closed types only.** `T` may not mention a type parameter of an enclosing function or type,
  since the runtime has nothing bound to that name. That is a compile error, which says to take a
  `Reflect.Type[T]` parameter instead and to build larger types from it with the builders below. A
  generic type needs its arguments, as in an annotation: `type(Box)` is a compile error and
  `type(Box[int])` is fine.
- **A type name alone is still not a value.** The rule of Type declarations stands: `Config` in
  expression position is a compile error except as a literal head, an `is` target, a namespace, or a
  constructor. `type(Config)` is the value.
- **Evaluation.** The runtime resolves the names in `T` as `is` resolves its target (section 12):
  the primitive names, `null`, `void`, `never`, `Array`, `Map`, `Set`, `Bytes`, `Html`, and `func`
  by name, and any other path by evaluating it in the scope where `T` is written, which must give a
  tag or a constructor. That is the scope the checker resolves `T` in, so a local that hides a type
  is a compile error there rather than a different type (section 3). A name that gives neither
  panics in an unchecked program. Names in a type resolve to the same tags at every evaluation
  (section 12, Names and scopes), so each type expression yields one value for the whole run, as a
  regular expression literal does, and an implementation computes it once.
- **Equality.** A type value is immutable. Two are `==` when they denote the same type in the sense
  of this section: aliases expanded, unions flattened and compared as sets of members, named types
  compared by tag and type arguments, anonymous record types by field names and types, and function
  types by parameters and result. A recursive alias such as `Json.Value` is compared as a cyclic
  value is: a pair already under comparison counts as equal. Hashing agrees, so a type value can be
  a map key, which is how a library keeps a table of per-type codecs. `String.from` renders the type
  in annotation syntax, with a declared alias by the name it was written with and `int64` and
  `uint8` as `int` and `byte` (Primitives): `Array[Config]`, `int | null`, `Json.Value`. A union
  does not render a member that an alias member already covers, so with
  `type MaybeInt = int | null`, both `type(MaybeInt | null)` and `Reflect.nullable(type(MaybeInt))`
  render as `MaybeInt`, and `Reflect.nullable(type(Json.Value))` as `Json.Value`.
- **Kept bodies.** A `type` declaration keeps its body, with its type parameters, their bounds, and
  the scope it was declared in, as the syntax the parser built (Type declarations). The body is
  resolved to a type only when a type expression first reaches the declaration, and the result is
  kept. So a recursive type such as `type Tree = { value: int, children: Array[Tree] }` needs no
  value of itself to build, and a program that never reflects pays nothing beyond keeping syntax it
  had parsed anyway. A local type's body names only the types of its block, whose tags are the same
  on every run, so resolving the body once is correct for every run. Prelude types have bodies too,
  the declarations of `prelude.d.ant` (section 10, Declaration files), so `type(Result[int, Error])`
  and `type(Json.Value)` can be taken apart; an opaque type, declared with no body, stays opaque.
  Annotations on variables, parameters, and results are still discarded, so a function value cannot
  report its signature: a function is reflected only at a type the program writes, as in
  `Reflect.valueOf(type(func(int): string), f)`.

`Reflect.ErasedType` is a type value whose static type is not known, and `Reflect.erase(t)` is the
conversion from a `Reflect.Type[T]`. The conversion is always written: `Reflect.Type[T]` is not
assignable to `Reflect.ErasedType`, since Ant converts nothing implicitly, and the call marks where
the static type is given up, as `Reflect.to` marks where it comes back. Code that walks a type
recurses on erased types, since the element type of an `Array[E]` is not known statically one level
down; the typed form is needed at the two ends only, the caller's `type(T)` and the final
`Reflect.to`.

Closedness means a generic function holds a `Reflect.Type[T]` but cannot write `type(Array[T])`.
Four builders compose a type value from smaller ones and keep the static type:

```
Reflect.arrayOf[T](t: Reflect.Type[T]): Reflect.Type[Array[T]]
Reflect.setOf[T](t: Reflect.Type[T]): Reflect.Type[Set[T]]
Reflect.mapOf[K, V](k: Reflect.Type[K], v: Reflect.Type[V]): Reflect.Type[Map[K, V]]
Reflect.nullable[T](t: Reflect.Type[T]): Reflect.Type[T | null]
```

Each result is `==` to the type expression it stands for: `Reflect.arrayOf(type(int))` is
`type(Array[int])`, and `Reflect.nullable(type(int | null))` is `type(int | null)`, since unions
flatten. There is no builder for a user's generic type, because `Box` without arguments is not a
type and no value stands for it. A function generic over `Box[T]` takes a `Reflect.Type[Box[T]]`
from its caller, who writes `type(Box[Config])`.

```ant
func listOf[T](t: Reflect.Type[T]): Reflect.Type[Array[T]] { Reflect.arrayOf(t) }

println(listOf(type(int)) == type(Array[int]))      // true
println(Reflect.nullable(type(int | null)))         // int | null
```

### Assignability

A value of type `S` can be used where `T` is expected when one of these holds:

- `S` and `T` are the same type. Primitives never widen: `int8` is not an `int`, and a named
  primitive type is neither its base nor another type over that base.
- `T` is a union and `S` is assignable to one of its members, or `S` is a union and every member of
  `S` is assignable to `T`. Members flatten and deduplicate, so `T | null | null` is `T | null`.
- `S` is `never`. `void` is assignable only to `void`, and `null` only to a type that includes it.
- `T` is an anonymous record type and `S` is a record type with at least the fields of `T`, each
  with exactly the type `T` gives it. A named record type accepts only its own tag.
- `S` and `T` are the same generic type with identical type arguments. Type arguments are invariant
  because contents are mutable: if `Array[Circle]` were an `Array[Shape]`, a widened alias could
  store a `Rect` among the circles for a later read to panic on, and the checker's guarantee would
  be gone.
- `T` is an interface and `S` satisfies it (Interfaces): a type with the functions, a union whose
  every member has them, or an interface that has all of `T`'s functions.
- `S` and `T` are function types with the same number of parameters, each parameter of `T`
  assignable to the corresponding parameter of `S`, and the result of `S` assignable to the result
  of `T`. A function with default parameters is also assignable to a type that lists its required
  parameters plus any prefix of the optional ones. There is no exception for a `void` result: a
  value of static type `void` is always the value `void`, because the interpreter would return a
  lambda's value whatever the type said. A callback that must return `void` discards its last value
  with `_ = ...`, which is an assignment and therefore `void`.

A recursive alias is related as `==` compares it (Types as values): a pair already under test counts
as assignable. With `type F = func(): F | null` and `type G = func(): G | int | null`, an `F` is a
`G`, since its result `F | null` is a `G | int | null` once an `F` is taken to be a `G`. So the
relation holds or fails by structure alone, at any depth, with no limit on how deep types nest. An
interface that names itself in a signature is satisfied the same way.

There is no top type: no `any` or `unknown` that every value is assignable to, and no union that
could serve as one, since arrays, maps, sets, and records have one discriminator each. A function
that accepts every type is generic, `func show[T](v: T)`, and data whose type is not known
statically is a union written out, such as `Json.Value` in the library, narrowed with `is`. `never`
is the bottom type and is assignable to everything.

Widening a container is therefore always by construction, which also makes the copy visible:

```ant
var circles = [Circle{ radius: 1.0 }]
var shapes: Array[Shape] = circles          // compile error: Array[Circle] is not Array[Shape]
var widened: Array[Shape] = [...circles]    // ok: a new array; the expected type widens the elements

var f: func(Circle): float64 = area         // ok: area takes any Shape
var g: func(Shape): float64 = circleArea    // compile error: circleArea takes only a Circle
```

For a `Result`, `try` is the widening step (section 8).

### Inference

Inference is local and bidirectional. Every expression either synthesizes a type or is checked
against an expected type. Expected types come from annotations, parameter types, declared return
types, the field types of a record literal, the element types of an expected array or map, and the
branches of an `if` whose whole has an expected type. The right side of `??` takes the expected type
of the whole; without one, a right side that fixes nothing, as below, takes the left side's type
without `null`, so `groups[k] ?? []` is an `Array[int]` when `groups` is a `Map[int, Array[int]]`,
and a right side that is a call takes that type as a hint (below), so `cached ?? Result.ok(0)` is a
`Result[int, Error]` when `cached` is a `Result[int, Error] | null`. Nothing is inferred across
statements: an unannotated `var` takes exactly the type of its initializer. `var s = Active{}` has
type `Active`, and a later `s = Suspended{ reason: "x" }` is a compile error unless the declaration
says `var s: Status`.

A generic call solves its type parameters in a fixed order: from the expected type first, then from
the non-lambda arguments left to right, then from the lambdas. The expected type goes first because
type arguments are invariant: `Result.err(NotFound{ id: from })` under an expected
`Result[void, TransferError]` sets `E` to `TransferError` and then checks the argument against it. A
solution from the expected type that breaks the parameter's bound, or that leaves an argument not
assignable to its parameter, is skipped, and the arguments solve that parameter instead; the result
must then be assignable to the expected type. Under `var r: int | string = bigger(1, 2)`, with
`bigger` from Generics, the expected type would set `T` to `int | string`, which is not a single
member of `Ordered`, so the arguments set `T` to `int`, and the `int` result is assignable to
`int | string`. Under `var n: int | string = r.unwrap()`, with `r` a `Result[int, Error]`, the
expected type would ask for a `Result[int | string, Error]`, which `r` is not, so `r` sets `T` to
`int`. An argument checked against an interface whose arguments name an open parameter, such as
`Container[T]`, solves it from the functions a call through `.` reaches on the argument's type,
matched to the interface's functions as an argument to a parameter: a `Stack` whose `get` returns
`string | null` sets `T` to `string`. A call argument whose parameter type is only partly solved, as
`Result[T, Error]` is while `T` is open, has that type as a hint: a type that solves, after the
call's own arguments, only the type parameters they leave open, where a part still open solves
nothing and a hint that does not fit is no error. So `Result.wrapErr(Result.ok(1), "x")` checks: the
hint sets `Result.ok`'s `E` to `Error`, its argument sets `T` to `int`, and that solves `wrapErr`'s
`T`. An empty literal, `[]` or `Map{}` or an array of only those, fixes nothing, and neither does a
call whose arguments are only those and lambdas, such as `Set.of([])`. Such an argument waits for
the other non-lambda arguments and is then checked against what they solved, so
`Array.concat([], [1])` sets `T` to `int` and `Set.isSubset(Set.of([]), Set.of([1]))` checks. An
array literal with no expected type has the union of its elements' types as its element type, as an
`if` has the union of its branches; an element that fixes nothing waits for the others in the same
way, so `[Set.of([]), Set.of([1])]` is an `Array[Set[int]]`. A map literal with no expected type has
the union of its keys' types as its key type and of its values' types as its value type, and a key
or value that fixes nothing waits for the others in the same way. If they leave its type open, it is
typed on its own: a literal is then an error, as `var zs = []` is (annotate it), and a call is typed
as any call is, so `Set.of([])` reports its `[]` while `ints([])`, for a
`func ints(xs: Array[int]): Array[int]`, is an `Array[int]`. Lambdas go last so that the other
arguments have fixed the type their `x` depends on, which is also what lets an editor complete `x.`
inside a lambda. A type parameter that nothing fixes is a compile error: annotate the result, or use
`func` with annotated parameters. Inside a generic function its own type parameters are types the
caller chooses, so a call in its body binds nothing to them: a lambda whose body has another type is
an error there, as `var t: T = 1` is.

An argument checked against a union parameter solves it member by member. Each member of the
argument's type pairs with the parameter's member that has the same discriminator, a kind, a tag or
a shape, or for a sync type its own declaration, and a member that is a bare type parameter takes
whatever is left. So `Array[Job]` against `Array[T] | Channel[T]` sets `T` to `Job`, as
`Channel[Job]` does, and `string | null` against `T | null` sets `T` to `string`.

A lambda inside an array literal argument is checked in that argument's turn, against the element's
function type once the other arguments have fixed its parameter, and its body solves the result as a
lambda argument's does: in `Parallel.race([{ 1 }, { 2 }])` the first lambda sets `T` to `int` and
the second is checked against it.

```ant
Array.map([1, 2, 3], { x * 2 })           // T = int from the array, U = int from the body
var ys: Array[string] = []                // the expected type fixes the element type
var zs = []                               // compile error: annotate
```

Every function parameter is annotated, except lambda parameters. A lambda needs an expected function
type with zero or one parameter; its result type is synthesized from the body, and when the expected
result mentions an unsolved type parameter, as `U` in `Array.map` or `Array[U]` in `Array.flatMap`,
the body solves it. A function's return type is inferred from its body unless the function is
exported or recursive. Exported functions state it so that a module's interface reads without its
bodies. Recursion is found on demand: the checker infers a callee's type when it meets a call, and
meeting a function whose inference is already in progress is a compile error asking for an
annotation.

The branches of an `if` are each checked against the expected type when there is one. Otherwise the
expression has the union of the branch types, with `never` dropped, so
`if n > 0 { "positive" } else { null }` has type `string | null`. Each branch is typed on its own: a
branch of `[]` or `Map{}` takes nothing from the others, so it needs an expected type, and
`let keys: Array[string] = if v is Map { v.keys() } else { [] }` annotates.

Literals get no help from context: an integer literal is `int`, a float literal `float64`, and a
string literal never carries a tag. `var id: UserId = "u-1"` is a compile error and `UserId("u-1")`
is the spelling, because the interpreter never sees the expected type (see Named primitive types).

One case is settled by the parser instead, so that both commands see it: a declaration that writes a
numeric type beside a number literal. When the initializer of an annotated `let` or `var`, a field
default, or a parameter default is a number literal, alone or after a unary `-`, in parentheses or
not, and the written type is one of the numeric type names, `int8` to `int64`, `uint8` to `uint64`,
`int`, `byte`, `float32`, or `float64`, the literal has the written type. Prelude names cannot be
shadowed (section 10), so the name alone says which type it is. An integer literal takes any of
them, a float literal only a float type.

```ant
type Deploy = {
  replicas: uint16 = 1,          // a uint16
  ratio: float32 = 0.5,          // a float32
  timeoutSeconds: float64 = 30,  // a float64
}

let mask: byte = 0xFF
let low: int8 = -128
func wait(retries: uint8 = 3) { ... }
```

The value is the literal's, and it must be one the type holds: an integer in the range of an integer
type, an integer that a float type holds exactly, and a float that rounds to neither an infinity
nor, unless its digits are all zero, to zero, as section 2 asks of a `float64`. Otherwise the
literal is a syntax error, so `let b: byte = 300`, `let f: float32 = 16777217`, and
`let g: float32 = 1e39` stop both commands. A float literal for an integer type is left alone and is
the compile error it is anywhere: `let n: int8 = 1.5`. Anything else keeps the rule above: `1 + 2`
is an expression, not a literal; a union, `uint8 | null`, or a named type, `Port`, is not a numeric
type name; and an argument, a field of a record literal, an element, an assignment such as `b = 0`,
and a `return` have their type on another declaration, so they keep the conversion,
`wait(uint8(5))`.

## 5. Expressions

Every construct is an expression with a type. Statements are expressions whose value is `void`. A
type expression `type(T)` is an expression as well, whose value is the type `T` (section 4, Types as
values). It is a primary expression, as a literal or a parenthesized expression is, so a postfix
chain or a pipe may follow it: `type(int) | f()`.

Evaluation is strictly left to right: the callee before its arguments, arguments in written order,
and record fields, array elements, and map entries in written order. An assignment evaluates the
target's sub-expressions, such as the index in `xs[i()] = f()`, before the right-hand side. `&&`,
`||`, and `??` short-circuit. `a | f(b)` evaluates `a`, then `f`, then `b`.

### Operators

From tightest to loosest binding:

| Level          | Operators                    | Notes                                                                                                                                                                                             |
| -------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| postfix        | `a.b` `a?.b` `a[i]` `f(x)`   |                                                                                                                                                                                                   |
| prefix         | `-a` `!a` `try a`            |                                                                                                                                                                                                   |
| multiplicative | `*` `/` `%`                  | integer `/` truncates toward zero; `%` is the truncated remainder with the dividend's sign, for floats too; a `/` that does not follow an operand begins a regular expression literal (section 2) |
| additive       | `+` `-`                      | `+` also concatenates strings                                                                                                                                                                     |
| comparison     | `<` `<=` `>` `>=` `is`       | numbers and strings; `is` tests a union member                                                                                                                                                    |
| equality       | `==` `!=`                    | one operand's type must be assignable to the other's, so `x == null` checks when `x` is nullable; structural (section 4)                                                                          |
| logical        | `&&` then `\|\|`             | short-circuit, `bool` only                                                                                                                                                                        |
| null           | `??`                         | cannot mix with `&&`, `\|\|`, a comparison, or an equality test without parentheses, so `a ?? b > c` is a syntax error                                                                            |
| pipe           | `\|`                         | left associative; in a type, `\|` is a union (section 4)                                                                                                                                          |
| assignment     | `=` `+=` `-=` `*=` `/=` `%=` | type `void`                                                                                                                                                                                       |

There is no `===`, no `+` between different types, and no truthiness: a condition must be a `bool`.
An arithmetic or comparison operator needs both operands of the same type, and that type must be a
single numeric kind, `string` where strings are allowed, or one named primitive type over such a
base. An arithmetic result has the operands' type, tag included; a comparison or an equality test is
a plain `bool`. A union such as `Number` is not a kind, so `a > b` on two `Number` values is a
compile error until they are narrowed. Every binary level groups to the left, so `10 - 4 - 3` is
`(10 - 4) - 3` and `a == b == c` is `(a == b) == c`. Integer overflow panics, including unsigned
subtraction below zero and the kind's minimum divided by `-1`, whose remainder is `0`, as in Go.
Division by zero panics for integers and follows IEEE 754 for floats. Wrapping arithmetic is
`Bits.wrapAdd`, `Bits.wrapSub`, and `Bits.wrapMul`. A shift count outside the operand's width
panics, but `Bits.shiftLeft` drops the bits it shifts out, into the sign bit too, without an
overflow panic, as in Go.

Bitwise operations are functions in the `Bits` namespace:

```ant
let flags = Bits.or(READ, WRITE)
let high = Bits.shiftRight(word, 8)
```

### Calls through `.`

`x.f(a, b)` keeps its meaning when `x` has a field `f`: read the field, call its value. When it has
none, the call goes to the namespace of `x`'s type and passes `x` first. So
`users.filter({ x.active }).map({ x.name }).sort()` chains, and `p.norm()` is `Point.norm(p)`.

At run time a call whose callee is `x.f`:

1. evaluates `x`;
2. reads the field `f` of `x` when there is one, which covers records, module namespaces
   (`Geometry.distance(p, q)`), tags (`Point.origin()`), and prelude namespaces
   (`Array.map(xs, f)`), evaluates the arguments and calls the field's value with them, as for any
   call;
3. otherwise finds the value's namespace in the table below, reads `f` from it, evaluates the
   arguments, and calls `f` with `x` first. A value with no namespace, or a namespace without `f`,
   panics: `int has no field or function abs`, `Point has no field or function nrom`. A tag, a
   constructor, or a namespace record holds its functions as fields, so a miss on one keeps the
   message of a field read, `Point has no function nrom` (section 12).

| Value                                                         | Namespace                                                                                                                                      |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| a record or named primitive value of a user type              | its type: the tag, which holds the functions declared on it (section 6, Functions on types)                                                    |
| a string, `Bytes`, `Html`, an array, a map, a set             | `String`, `Bytes`, `Html`, `Array`, `Map`, `Set`                                                                                               |
| `Ok`, `Err`                                                   | `Result`                                                                                                                                       |
| a value of a prelude type `N`, or of a type `N.T` it declares | `N`: `Mutex`, `Channel`, `Error`, …; `File` for `File.Handle`, `Time` for `Time.Instant`, `Regex` for `Regex.Pattern`, `Cmd` for `Cmd.Process` |
| a function                                                    | `Iter`, for sequences (section 11, Iter)                                                                                                       |
| a number, `bool`, `null`, `void`                              | none                                                                                                                                           |

That is the whole run-time rule. Only the call form changes: `x.f` outside a call is a field read,
so a namespace function is reached only by calling it. `var g = p.norm` is a compile error and a
panic, `{ p.norm() }` is the function value, and `(p.norm)()` is a field read followed by a call.
The table's rows for the prelude are a list the prelude fixes, as it fixes its names, and a host's
declaration file adds rows for the types it declares (section 10, Declaration files). `p.norm()` and
`Point.norm(p)` call the same function when `p` is a `Point`, and a namespace's name stays the way
to call any other function: `Point.origin()`, `Net.peer(h)`, `Json.stringify(v)`. The interpreter
checks neither signatures nor privacy, as for any field read of a tag; an unchecked `h.write("x")`
on a handle calls `File.write`, which takes a path, and panics there as any wrong call does.

The checker resolves `x.f(…)` by the static type of `x`, fields first:

| Type of `x`                                   | `f` is                                                                                                                                 |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| a type with a field `f`                       | the field, called as a function value                                                                                                  |
| a type with a namespace in the table          | the function `f` of that namespace, if it is visible here and its first parameter accepts `x`; the call is then checked as `N.f(x, …)` |
| a union whose members share a namespace       | the function `f` of that namespace, checked as `N.f(x, …)` with the union as the receiver                                              |
| any other union whose every member has an `f` | `f` for every member, field or function; each must accept the arguments, and the result is the union of results                        |
| an interface                                  | the interface's `f`, with `Self` as the interface                                                                                      |
| a type parameter                              | as for its bound, with the parameter as the receiver                                                                                   |
| anything else                                 | a compile error: numbers, `bool`, anonymous record types without the field                                                             |

The checker and the interpreter agree because no value has both a field and a function of one name:
section 6 forbids it for user types, the prelude's types have none (section 11), and a field never
satisfies an interface function (section 4, Interfaces), so a value that reaches `x.f(…)` through an
interface has the function and not the field. Width subtyping cannot add the field behind the
checker's back either: an anonymous record type has no namespace, so the checker accepts only a
field call through it.

The call is checked as the direct call it stands for, `Array.sort(points)` for `points.sort()`, with
the same inference and the same errors, bounds included. A receiver that fixes nothing (section 4,
Inference) waits as that first argument would. Its namespace is known without its type: an array
literal is an array, `Map{}` a map, and a call has the namespace of its declared result type, so
`Set.of([]).isSubset(s)` checks as `Set.isSubset(Set.of([]), s)` does. The first-parameter condition
decides only whether `f` is offered on `x` at all, which makes the few namespaces that mix receivers
safe: `File` holds functions on paths and on handles, and `h.writeLine(line)` resolves while
`h.write(text)` is a compile error that says `File.write` takes a path. A function with no
parameters, such as `Point.origin()`, is never reached through a value. The condition is loose on
purpose: a generic first parameter accepts anything, so `s.from()` on a string is `String.from(s)`
and `a.new()` on an `Atomic` is `Atomic.new(a)`, correct calls nobody writes.

The same condition makes the function row safe. Every function value's namespace is `Iter`, and
every function of `Iter` that takes a receiver takes a `Seq[T]`, so
`Iter.range(0, 9).filter(f).take(5)` checks while `handler.map(f)` on a `func(Request): Response` is
a compile error that says the function is not a sequence. On an array `.filter` is `Array.filter`,
eager; on a sequence it is `Iter.filter`, lazy. The receiver's type decides.

The union rows are the field rule of section 4, Tagged unions, applied to functions. A union whose
members share a namespace is one call, checked as the direct call: a `Result` is a union of `Ok` and
`Err`, both of which the table sends to `Result`, so `r.unwrapOr(0)` is `Result.unwrapOr(r, 0)`,
which solves `E` from the union; resolved per member it could not, since an `Ok[int]` alone fixes no
`E`. `Cmd | Cmd.Pipeline` calls into `Cmd` the same way. Any other union resolves `f` per member, a
field on one member and a function on another included, since each value does its own lookup at run
time: a union of types that each have `area` can call `s.area()` without an interface. Every member
must have an `f`, and the result must be a valid union. `.` never does more than the direct call it
stands for, so a bound that rejects the union rejects the call: `[T: Time.Point]` takes a single
member, so `t.add(d)` on a `Time.Instant | Time.PlainDate` fails as `Time.add(t, d)` does, and the
value is narrowed first.

A function a user declares on an alias, `func Shape.area` with `type Shape = Circle | Rect`, is not
reached through a value: a `Shape` value carries `Circle`'s tag, and the interpreter looks there. It
is still called as `Shape.area(s)` (section 6, Functions on types). Only the prelude routes a
union's members to one namespace, for `Result`. A named primitive value uses its own type's
namespace, not its base's: `id.length()` on a `UserId` looks in `UserId`, as library functions take
the base kinds; `string(id).length()` unwraps first.

Named arguments apply when the checker knows the one function called: a field, or a namespace
function found through a single type or a union whose members share a namespace, so
`ch.receive(ctx: c)` and `r.unwrapOr(fallback: 0)` work (section 6, Calling). Through a union of
several namespaces, an interface, or a type parameter the call is positional, since each
implementation may name its parameters differently and the interpreter binds names against the
function it finds.

`x?.f()` yields `null` when `x` is `null` and calls `f` otherwise, as `?.` does for fields. A chain
may break before `.` or `?.` under the continuation rule (section 2). With a pipe, `a | x.f(b)` is
`x.f(a, b)`: the receiver is the first argument and the pipe's left side the second, while `a` still
evaluates before `x`, as the left side of any pipe does (section 12).

### Pipes

`a | f(b, c)` means `f(a, b, c)`. The right side must be a call. `.` chains calls of a value's own
namespace (Calls through `.`); the pipe chains calls of any other function. It binds looser than
every other operator but assignment, so a pipeline used as an operand is parenthesized:
`(s | String.trim()) == ""`. A binary operator after a pipe stage, as in `s | String.trim() == ""`,
is a compile error that says so.

```ant
var names = users
  | Array.filter({ x.age >= 18 })
  | Array.map({ x.name })
  | Array.sort()
```

### Blocks

A block is a sequence of expressions separated by newlines or semicolons. Its value is the value of
the last expression. A block that ends in a declaration or assignment has type `void`.

Braces mean one of three things, decided by the token before them:

- After a type name, including `Map`, they build a value of that type.
- After `func(...)`, `else`, `go`, or `defer`, at the end of an `if`, `while`, or `for` header, and
  at the end of a `select` clause's head, they are a block.
- Anywhere else they are a lambda (section 6).

So `{}` after one of those keywords is an empty block of type `void`, and elsewhere it is a lambda
that returns `void`. A record or map literal inside a block needs no extra braces:
`if c { Point{ x: 1.0, y: 0.0 } } else { origin }`.

A header has no parentheses, as in Go. It ends at the first `{` that is not an operand: one that
directly follows an identifier path, a literal, or a closing `)` or `]`. A `{` directly after an
operator or an opening bracket starts a lambda. A record or map literal in a header would put `{`
after an identifier path, so it must be parenthesized, as in Go:
`if u == (User{ name: "ada" }) { ... }`. The `{` must sit on the same line as the header, because a
newline would end the header expression (section 2). That holds inside parentheses too, where
newlines are otherwise ignored: `(if c` followed by `{ 1 } else { 2 })` on the next line is an
error.

### `if`

```ant
var label = if n < 0 { "negative" } else if n == 0 { "zero" } else { "positive" }
```

The branches are checked against the expected type, or the `if` has the union of their types
(section 4, Inference). An `if` without `else` has an implicit `else` branch of type `void`. That
branch disappears when the condition narrows its subject to `never`, as at the end of a complete
chain of `is` tests (section 4, Tagged unions); an explicit `else` there cannot run and is a compile
error.

In the header of an `if`, `while`, or `for`, a record or map literal must be parenthesized, since
its `{` would otherwise begin the body: `if p == (Point{ x: 1 }) { ... }` and
`for e in (Map{ a: 1 }) { ... }`.

### `is`

`x is T` is `true` when the value of `x` belongs to `T`. `T` is a name from the `is` column of the
table of Kinds (section 4), written without type arguments, because the runtime has only tags and
kinds to look at: a primitive kind, `null`, `void`, `Bytes`, `Html`, `Array`, `Map`, `Set`, `func`,
a named record or primitive type, a time type, or `Regex.Pattern`. An alias is not accepted. With
`type Id = int | string`, the checker sees `Id` as the union, while the runtime would see a tag no
value carries. So `x is Id` is a compile error that says to test the members, and a panic in an
unchecked program.

A member of the static type of `x`, or the type itself when it is not a union, may hold a `T` when
it is `T`, an anonymous record type to which the named record type `T` is assignable, an interface
that `T` satisfies (section 4, Interfaces), or a type parameter whose bound has such a member
(section 4, Generics). The test needs a member that may hold a `T` and a member that may hold
something else, which may be the same one; otherwise it is always true or always false, which is a
compile error. When the test holds, `x` narrows to what its members hold of `T`; when it fails, a
member that is `T` drops out and the others stay, since other types fit them too: with
`x: { name: string } | null`, `x is Person` gives a `Person` when true and leaves the type as it was
when false. Through an anonymous record type the test narrows to the one instantiation of `T`
assignable to it, and it is a compile error when the anonymous type does not determine every type
argument of `T`. Through an interface it narrows to the one instantiation of `T` that satisfies the
interface, which the interface's signatures together determine, and it is a compile error when they
do not: `s is Box` is an error on a `Shape` and gives a `Box[int]` on a `Container[int]`. An
interface is never the target: `is Shape` is a compile error.

A discriminator carries no type arguments, so it does not tell one `Box` from another, nor one
array, map, set, or function from another. When `T` takes type arguments, or is `Array`, `Map`,
`Set`, or `func`, the members that may hold a `T` must therefore hold the same one, and where type
parameters share the union (section 4, Unions), each of them must hold it, since the type a
parameter stands for is not known in the body; otherwise the test is a compile error. With
`x: A | B`, `x is Box` gives a `Box[int]` under `[A: { value: int }, B: { value: int }]`. It is an
error under `[A: { value: int }, B: { value: string }]`, where a `Box` is a `Box[int]` through `A`
and a `Box[string]` through `B`, and under `[A, B: { value: int }]`, where `A` may be a
`Box[string]`. A `T` without type arguments is one type whichever member holds it, so there a type
parameter that holds none leaves the test to the other members.

`is` binds like a comparison, so `!(x is Circle)` and `x is Circle || x is Rect` read as expected.
As the condition of an `if` on a local variable or a parameter, it narrows (section 7).

```ant
Array.filter(shapes, { x is Circle })
if s is Circle && s.radius > 1.0 { ... }          // s: Circle after the &&
```

### Loops

`for` iterates over an array, a map, a set, a string, `Bytes`, or a sequence function; over a map it
yields each `Entry`, over a set each member, over a string each code point as a one-character
string, and over `Bytes` each byte as a `byte`. Each iteration binds a fresh `let`, so a closure
created in the body keeps that iteration's value, and assigning the loop variable is a compile
error: `for x in xs { x = x * 2 }` would not change `xs`, so it is rejected rather than allowed to
look as if it did. `while` repeats while a condition holds. Both have type `void`, except that a
`while` whose condition is the literal `true` and whose body contains no `break` has type `never`,
since only `return` or a panic can leave it. `break` and `continue` work as in JavaScript, without
labels.

```ant
for user in users {
  if user.banned { continue }
  notify(user)
}

for { key, value } in ages {  // destructures each Entry[string, int]
  println("${key}: ${value}")
}

for i in Iter.range(0, 10) { ... }

while !done { done = step() }
```

A sequence is a function that pushes elements to a callback, as in Go: `Seq[T]` is the prelude alias
`func(func(T): bool): void`. `for x in seq` calls `seq` with a `yield` function. Each call of
`yield` runs the body once and returns `true`, or `false` after a `break`, after which the sequence
must return. `return` and panics in the body propagate through the sequence as through any call, and
a panic in the body ends the loop: a sequence that catches it may not call `yield` again, nor return
as though the loop had finished (section 12). The body runs on the loop's goroutine, since only
there can a `return` or a `try` in it leave the function the loop is in, so a sequence calls `yield`
on that goroutine alone; one whose elements come from goroutines of its own has them send the
elements on a channel and yields what `Channel.values` receives. Writing a sequence is an ordinary
loop that calls `yield`, so user types and lazy ranges need no other protocol.

```ant
func evens(limit: int): Seq[int] {
  func(yield: func(int): bool) {
    var i = 0
    while i < limit {
      if !yield(i) { return }
      i += 2
    }
  }
}

for n in evens(10) { println(n) }
Iter.range(0, 1000) | Iter.filter({ x % 7 == 0 }) | Iter.take(5) | Iter.toArray()
```

### `select`

A `select` waits for the first of several things, with a block for each:

```ant
select {
  var line = Channel.receive(lines) { println(line ?? "closed") }
  Channel.send(out, batch) { batch = [] }
  Time.sleep(1s) { flush() }
  Context.wait(ctx) { return }
  else { idle += 1 }
}
```

A clause is a head and a block, one clause per line; a `;` between clauses is a syntax error. A head
is one of five blocking calls of section 11 and `stdlib.md`, written as the call would be and not
performed: `Channel.receive(c)`, `Channel.send(c, v)`, `Context.wait(ctx)`, `WaitGroup.wait(wg)`, or
`Time.sleep(d)`. A head is always written in this namespace form: `c.receive()` is the same call
elsewhere, but it is not a head. `var x =` or `let x =` before a head binds the call's result in the
block: a receive binds `T | null`, `null` when the channel is closed, a send binds `bool`, and a
binding on a head that returns `void` is a compile error. A head takes no context, since the context
is its own clause, and a head given one is a compile error. An `else` block, written last, runs when
no head can proceed at once, so a `select` with `else` never waits. The block begins at the head's
`{`, which the header rule above finds: a `{` after a `)` ends a header.

The heads' operands evaluate first, in order, once. Then the `select` waits until one head can
proceed, performs it, binds its result, and runs its block, whose value is the value of the
`select`. A head can proceed when its channel holds a value or is closed, when its channel can take
the value or is closed, when its context is done, when its group's counter is zero, or when its time
has passed. When several can proceed at once, one is chosen uniformly at random, each time anew; no
order among them is promised and no bound on how long one waits. A `select` without `else` whose
heads can never proceed waits until the run is cancelled, as any wait does. A closed channel's
receive is always ready, so a loop that keeps one in its `select` spins until the block leaves the
loop on `null`. A closed channel's send is always ready too, and when it is chosen it panics, as
`Channel.send` does (section 12), so a `select` with `else` panics rather than taking `else`.

A `select` is an expression: its blocks are checked against the expected type, or it has the union
of their types with `never` dropped, as an `if`, each block typed on its own. A block's `return`,
`break`, and `continue` act on the function or loop around the `select`, since the block belongs to
that body; a bound variable is a local of its block and narrows there.

```ant
var event: Event = select {
  var line = Channel.receive(lines) { if line == null { Closed{} } else { Line{ text: line } } }
  Time.sleep(1s) { Timeout{} }
}
```

A `select` needs at least one head. A body with no clause or with `else` alone, two `else` clauses,
an `else` that is not last, a binding on `else`, a head that is not a call of one of the five, and a
`{` on a line after its head are each a syntax error.

### Destructuring

`var`, `let`, and `for` accept a destructuring on the left side instead of a name. A record
destructuring `{ x, y }` binds the fields `x` and `y`, and `{ x: px }` binds the field `x` as `px`;
fields not mentioned are ignored. An array destructuring `[a, b]` binds elements by position and
ignores extra elements, and `[head, ...tail]` binds the rest as a new array. Each position holds a
name, `_` to discard, or another destructuring, so they nest. A destructuring has at least one field
or position, so `var [] = xs` and `var {} = r` are syntax errors.

Destructuring is binding plus indexing, and it fails the way indexing does. An array with fewer
elements than the fixed positions panics, as `xs[1]` would on a one-element array. A nested record
destructuring that meets a non-record such as `null` panics as a field read would. The checker types
each binding from the source, `T` for an element of `Array[T]` and `Array[T]` for the rest, and
cannot know lengths. An array literal on the right is no exception: `var [n, s] = [1, "t"]` gives
both `n` and `s` the type `int | string`, the element type of the literal; two values of two types
want two declarations.

```ant
var { x, y } = origin
var { address: { city } } = user
var [first, second] = xs             // panics when xs has fewer than two elements
var [head, ...tail] = xs             // tail is a new array; panics only when xs is empty
var [_, y] = pair
for { key, value } in ages { println("${key}: ${value}") }
for [a, b] in pairs { println(a + b) }
```

An array destructuring is also an assignment target. Its positions are assignable places or nested
array destructurings, and `=` is the only operator allowed, so `[a, b] = [b, a]` swaps and
`[xs[0], p.x] = f()` stores into any places. Evaluation follows the assignment rule: the targets'
sub-expressions left to right, then the right side, then the stores left to right. There is no
record destructuring assignment, because a `{` at the start of a statement is a lambda; use `var`.

### `return`, `break`, `continue`

These have type `never`, so they can appear anywhere an expression is expected. `return` takes the
whole expression to its right, so `x ?? return y + 1` returns `y + 1`; parenthesize it to end
earlier. `break` and `continue` take no operand, since a loop has no result. `panic` is an ordinary
function of type `never` (section 8).

A function body, a script body (section 10), a lambda, a `go` block, and a `defer` block are the
five boundaries. `return` leaves the innermost one; inside a `go` or `defer` block it takes no
value, since neither has a result. `break` and `continue` target the innermost loop inside the same
boundary, so a `break` in a lambda or a `go` block cannot leave a loop outside it. A `break` or
`continue` with no loop to target is a syntax error, as is a `return` outside any boundary, which
can only be in a library's top-level initializer or a field default (section 4). The parser enforces
all of this.

```ant
var user = Map.get(users, id) ?? return Result.fail("no such user")
```

### HTML expressions

An HTML expression is markup written in code: `<p>Hello, {name}</p>` is a value of the built-in type
`Html` (section 11), a tree of elements, text, and trusted markup. A string interpolated with
`{...}` becomes text, which the renderer escapes; an `Html` value is inserted as it is. Where `<`
begins one is a lexical rule (section 2, Literals).

```ant
func card(post: Post): Html {
  <article class="card">
    <h2>{post.title}</h2>
    <p>{post.summary}</p>
  </article>
}
```

The feature escapes by default. It does not make every page safe: `Html.unsafe` passes anything
through, a URL with a safe scheme can still point somewhere hostile, `<meta http-equiv="refresh">`
and SVG's `<animate attributeName="href" values={...}>` are not checked, and literal text the author
writes is trusted. Ant does not validate HTML either: content models, such as a `<div>` inside a
`<p>`, and element or attribute names are the browser's to judge, and a page the browser repairs
still renders.

**Elements.** An element is a start tag, content, and an end tag that names the same element, or a
self-closing tag:

```ant
<p class="lead">Hello, {name}.</p>
<img src="/logo.png" alt="Ant" />
```

- A name starts with an ASCII letter and continues with ASCII letters, digits, and `-`, so custom
  elements such as `my-widget` work. Case is kept as written, for SVG's `foreignObject` element and
  its `viewBox` attribute. An end tag repeats its start tag's name exactly, so `<div></DIV>` is a
  syntax error, as are an end tag that names another element, an element never closed, and an end
  tag with nothing to close.
- Every fixed list in this section, the void elements, the elements with special content, the
  attributes that run code, the URL attributes, the boolean attributes, and `key`, is matched
  ignoring ASCII case, since browsers fold case on HTML names. `<SCRIPT>`, `ONCLICK`, and `Href`
  follow the same rules as `<script>`, `onclick`, and `href`. The lists follow the WHATWG HTML
  standard and are named in this section only.
- A **void element**, one of `area base br col embed hr img input link meta source track wbr`, is
  written self-closing and renders without the slash: `<br />` gives `<br>`. `<br></br>` is a syntax
  error. Any other element written self-closing renders with an end tag: `<div />` gives
  `<div></div>`, which is also what SVG wants for `<circle />`.
- `xmp`, `plaintext`, `noembed`, and `noframes` are syntax errors: they are obsolete, and their
  content is raw text a renderer would show escaped. `<iframe>` takes no content, since browsers
  never show it; write `<iframe src={url} />`. `<noscript>` is an ordinary element.
- Inside `<svg>` and `<math>`, outside a `<foreignObject>`, the browser parses foreign content,
  where `<script>` and `<style>` hold ordinary text and `<title>` is an ordinary element. So there
  `<script>` is a syntax error; `<style>` still takes only literal text, which the renderer escapes
  rather than writing raw, and `<![CDATA[` in it is a syntax error, since it would reach the CSS as
  text; and `<title>` may hold elements.
- `<!--`, `<!doctype`, and `<?` are syntax errors. A comment in markup is `{/* ... */}`, which
  renders nothing (see White space below). The doctype is written where the page becomes a response.

The element's value is an element node with the name, the attributes, and the children, built from
left to right: attributes in order, then content in order.

**Text and interpolation.** Between tags, text is written as in an `.html` file. The parser decodes
it into a string: a character reference such as `&amp;`, `&nbsp;`, or `&#8212;` becomes the
character it names, so the text node holds `&`, and the renderer escapes it again on the way out.

- A reference is `&`, a name or `#` with decimal digits or `#x` with hexadecimal ones, and `;`. The
  `;` is required: `&copy=2` is the text `&copy=2`. An `&` that does not begin a reference is a
  plain `&`.
- The names are six: `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;`, and `&nbsp;`. Any other name is a
  syntax error whose message says to write the character itself or a numeric reference. Source is
  UTF-8, so a character is written as itself, and only an invisible one needs a number.
- A numeric reference must name a scalar value other than U+0000, and not one from U+0080 to U+009F,
  which browsers remap to other characters; `&#0;`, `&#xD800;`, `&#x110000;`, and `&#128;` are
  syntax errors.

Three characters are special: `<` begins a tag, `{` begins an interpolation, and `}` alone is a
syntax error. A literal brace is `&#123;` and `&#125;`, or `{"{"}`. Nothing else is: `//` and `/*`
are text between tags, so `<p>see https://ant.dev</p>` holds the URL.

`{expr}` interpolates any expression; braces nest inside it as in `${...}` of a string, so lambdas
and record literals can appear there, and it may span lines. The value goes in by its kind:

| Value    | Becomes                                                    |
| -------- | ---------------------------------------------------------- |
| `Html`   | its nodes, unchanged                                       |
| `string` | a text node                                                |
| a number | a text node holding `String.from(n)`                       |
| `void`   | nothing                                                    |
| an array | each element in order by these rules, nothing between them |

The checker accepts a union of these types, and arrays of them at any depth. Any other type is a
compile error: `null`, `bool`, a record, a map, a set, a function, and a named primitive type, whose
rendering as a constructor call would put `UserId("u-1")` on a page; write `{string(id)}`. `null` is
excluded because a nullable value on a page is usually a case the author has not decided: write the
decision, `{user?.name ?? "guest"}`, or an `if`. `void` renders nothing so that an `if` without
`else` is the conditional, and an array renders its elements so that `Array.map` is the loop:

```ant
<nav>
  <a href="/">Home</a>
  {if user != null { <a href="/account">{user.name}</a> }}
</nav>
<ul>
  {Array.map(tasks, { <li>{x.title}</li> })}
</ul>
```

**Attributes.** An attribute is one of:

- `name="text"`: literal text. `"` ends it, and character references are decoded as in content.
  There is no interpolation inside the quotes, so `{` and `}` there are syntax errors whose message
  points at `name={...}`. Single quotes are not accepted.
- `name={expr}`: a value. A `string` is the value as it is; a number is `String.from(n)`; `null`
  leaves the attribute out. A `bool` is accepted only on a boolean attribute (below). Any other type
  is a compile error.
- `name` alone: the attribute with an empty value, on any element and under any name.
- `{...attrs}`: every entry of a map of type `Html.Attributes`, which is
  `Map[string, string | bool | null]`, in the map's order, as if each were written there as
  `name={value}`.

A name starts with an ASCII letter or `_` and continues with letters, digits, `-`, `_`, `:`, and
`.`, so `data-id`, `aria-label`, `hx-get`, and `xlink:href` work. A name written twice on one
element, compared ignoring ASCII case, is a syntax error. `key` is reserved: `key="..."` and
`key={...}` are syntax errors, so that a later client renderer can give it the meaning every
framework gives it.

The **boolean attributes** are `allowfullscreen`, `async`, `autofocus`, `autoplay`, `checked`,
`controls`, `default`, `defer`, `disabled`, `formnovalidate`, `hidden`, `inert`, `ismap`,
`itemscope`, `loop`, `multiple`, `muted`, `nomodule`, `novalidate`, `open`, `playsinline`,
`readonly`, `required`, `reversed`, and `selected`. On these `true` gives the empty value and
`false` leaves the attribute out; a string works on them too, as `hidden="until-found"` needs. On
any other name a `bool` is a compile error, since many attributes take the words and mean the
opposite of what presence would: `aria-hidden` is hidden only when it is `"true"`. Write the string,
`aria-hidden={if open { "false" } else { "true" }}`. A custom attribute that is present or absent is
`name={if on { "" } else { null }}`.

`class={...}` also takes an array of `string`, `null`, and `void`: the non-empty strings joined with
one space, the rest dropped, and the attribute left out when nothing remains.

A spread is checked when the element is built, since its names are data: a name that is not an
attribute name by the rule above, one that runs code (below), or `key` panics, and so does a `bool`
on a name that is not a boolean attribute. URL attributes are checked as when written. Where a
spread and another attribute, or two spreads, give one name, compared ignoring ASCII case, the later
value wins and the attribute keeps the earlier position and the earlier spelling of its name, as a
later field wins in a record literal: `<p TITLE="a" {...Map{ title: "b" }} />` is
`<p TITLE="b"></p>`. Names are resolved first and `null` values dropped after, so a later `null`
removes an attribute: `<button disabled {...Map{ disabled: null }} />` has no `disabled`.

```ant
<input type="checkbox" name={field} checked={task.done} disabled />
<li class={["task", if x.done { "done" }]}>{x.title}</li>

func button(label: string, attrs: Html.Attributes = Map{}): Html {
  <button class="btn" {...attrs}>{label}</button>
}
```

**Unsafe contexts.** Escaping makes a string safe as text and as a quoted attribute value, not as
JavaScript, as CSS, or as a URL. These rules take those cases away from interpolation, by name:

1. `<script>` and `<style>` hold literal text up to their end tag. Neither `{` nor `<` is special
   inside, so JavaScript and CSS are written as in an `.html` file, braces and all. Their attributes
   follow the ordinary rules, so `<script src={bundle} defer />` works.
2. Attributes that run code take only literal text: every name that starts with `on`, `style`, and
   `srcdoc`. `onclick={handler}` and `style={css}` are syntax errors whose message names the
   alternative: a `data-` attribute that a script reads, or a class.
3. The URL attributes are `action`, `archive`, `background`, `cite`, `classid`, `codebase`, `data`,
   `formaction`, `href`, `icon`, `longdesc`, `manifest`, `poster`, `profile`, `src`, `usemap`, and
   `xlink:href`. An interpolated value is checked when the element is built. A relative URL, or one
   whose scheme is `http`, `https`, `mailto`, or `tel`, is kept; any other scheme, `javascript:` and
   `data:` among them, is replaced by `about:invalid#ant`, and the page still renders. The value is
   read as the URL standard reads it: leading and trailing U+0000 to U+0020 removed, every tab and
   line break removed, then a scheme is `[A-Za-z][A-Za-z0-9+.-]*` followed by `:` before the first
   `/`, `?`, or `#`, compared ignoring case. A value with no scheme is relative. `srcset` and
   `imagesrcset` hold a list: the value is split at commas into candidates, each a URL and an
   optional descriptor such as `2x` after white space; each URL is checked as above, and the
   descriptors are kept as written. Literal text is never checked.
4. `<title>` and `<textarea>`, outside `<svg>` and `<math>`, hold text only: their content may
   interpolate strings, numbers, `void`, and arrays of them, but not `Html`, and a child element is
   a syntax error.

Data reaches a script through an attribute, which is escaped like any other:
`<div id="chart" data-points={Json.stringify(points)}></div>`.

**Fragments.** `<>...</>` is an `Html` value with no element around it. It holds content like an
element and takes no attributes. It is how a function returns several siblings. A fragment is not a
node: inserting one into content splices its nodes in, and `<></>` is the empty `Html`.

**White space.** Inside content, outside `<pre>`, `<textarea>`, `<script>`, and `<style>`:

- A run of white space on one line is kept as written.
- A run of white space that contains a line break is removed when it is the first or the last thing
  in the content, and otherwise becomes one space.
- An interpolation that holds only comments is removed first, and the runs on either side of it then
  count as one run.

The rule applies to the characters as written, before references are decoded, so `&#32;` and `&#10;`
survive. It follows the browser's habit of showing white space as one space, but it is applied when
the expression is parsed, so the source is indented to match the code around it and the output
carries no indentation. A line break between a word and a tag stays a space:

```ant
<ul>
  <li>a</li>
  <li>b</li>
</ul>
// <ul><li>a</li> <li>b</li></ul>
```

Inside `<pre>` and `<textarea>` the text is kept exactly, in every descendant too, with one
exception that HTML makes: a line break right after the `<pre>` or `<textarea>` start tag belongs to
the tag and is dropped, as the browser drops it. Inside `<script>` and `<style>` the text is kept
exactly.

**Components.** A component is a function that returns `Html`. Parameters are its properties, named
arguments name them, defaults make them optional, and a parameter of type `Html` takes children:

```ant
func card(title: string, children: Html, footer: Html | null = null): Html {
  <section class="card">
    <h2>{title}</h2>
    {children}
    {if footer != null { <footer>{footer}</footer> }}
  </section>
}

var page = card(title: "Tasks", children: <ul>{Array.map(tasks, { <li>{x}</li> })}</ul>)
```

**Statements.** An HTML expression is evaluated for its value. One that is a statement of a block
but not its last item, or a statement of a script's top level, whose value is discarded too (section
10, Scripts), is a syntax error. Two siblings at the end of a function need a fragment around them.

## 6. Functions

`func` declares a named function at the top level of a module; inside a block, bind a function with
`let` or `var`. Such a function, and a function value bound at the top level, may call itself, since
the closure finds the name when it runs, but its type must be stated before its body is checked, by
a return type on the `func` or a type on the binding: inferring it from a body that calls it would
meet its own inference in progress. Parameters are annotated and are `let` bindings: a body reads
them and may change their values through them, but assigning a parameter is a compile error, so a
body that normalizes one binds a new name, as in `var c = ctx ?? Context.new()`. The return type is
inferred unless the function is exported or recursive (section 4, Inference). The body is a block,
so the last expression is the result and `return` is only needed to leave early.

```ant
func clamp(value: int, low: int, high: int): int {
  if value < low { return low }
  if value > high { return high }
  value
}
```

### Calling

Arguments are positional, named, or positional followed by named. A parameter with a default value
may be omitted. A default that is a number literal takes a numeric parameter type, as in
`retries: uint8 = 3` (section 4, Inference).

```ant
func connect(host: string, port: int = 443, tls: bool = true): Connection { ... }

connect("example.com")
connect("example.com", 8080)
connect("example.com", tls: false)
connect(port: 80, host: "example.com")
```

Named arguments apply only to a direct call of a declared function, by its name, through a
namespace, or through a value when the checker knows the one function the call reaches (section 5,
Calls through `.`). A call through a function value is positional, because the value may be a lambda
whose only parameter is `x`, and the interpreter resolves names against the callee's own parameter
list. There are no variadic parameters; pass an array.

### Anonymous functions

An anonymous function is `func` without a name. Its parameters are annotated and it may state a
return type, exactly like a declaration. A lambda is a bare block with one implicit parameter named
`x`. At run time a lambda accepts zero or one argument, so it also serves where a zero-parameter
function is expected; the checker gives it the arity of the expected function type. In a lambda of
arity zero, `x` is not in scope, and reading it is a compile error; at run time a lambda called
without an argument binds `x` to `void`. An anonymous function's parameters and a lambda's `x` are
`let` bindings, as a declaration's parameters are.

```ant
var add = func(a: int, b: int) { a + b }
var double: func(int): int = { x * 2 }
var isAdult: func(User): bool = { x.age >= 18 }

Array.map([1, 2, 3], { x * x })
Mutex.withLock(lock, { counter += 1 })
```

A lambda's parameter type comes from the function type the context expects. With no expected type,
as in an unannotated `var`, a lambda is a compile error. Nested lambdas each bind their own `x`; use
`func` when you need both.

### Closures and first-class values

Functions are values. They capture variables by reference, with JavaScript semantics: a closure sees
later assignments to captured variables, and `return` inside a lambda returns from the lambda only.

```ant
func counter(): func(): int {
  var n = 0
  func() { n += 1; n }
}

var next = counter()
next()    // 1
next()    // 2
```

### Functions on types

`func Point.distance(a: Point, b: Point)` declares `distance` in the namespace of `Point`: a type's
name is a namespace (section 10, Namespaces), and this is how a module declares into one. The call
is `Point.distance(p, q)`, `p | Point.distance(q)` through the pipe, or `p.distance(q)` through the
value (section 5, Calls through `.`). The type must be declared at the top level of the same module
and may be a record, a named primitive type, or an alias, including an alias of a union, since a
module owns only its own types. A type's namespace is therefore closed, and the prelude's types
cannot be extended. A function declared on any other name, such as a prelude type, a type of another
module, a type declared in a block, or a name that is no type, is a syntax error, as a redeclaration
is (section 3): the namespace a declaration goes into is known before anything runs. An interface
declares its functions in its body and takes none (section 4, Interfaces).

The function is an ordinary function. It need not take the type as a parameter, which is how
`Point.origin()` and `UserId.parse(s)` are written; it is a value like any other; and named
arguments apply to it as to any declared function. It is reached through the type name or, when it
takes the type first, through a value of the type, never bare. Two functions on one type may not
share a name, a function may not share its name with a field of the type, since `p.f` could then
mean either, and an exported function needs an exported type. A function declared on an alias of a
union is reached only through the alias's name: `s.area()` below does not find `Shape.area`, since
`s` carries `Circle`'s tag and the call looks there.

```ant
type Point = { x: float64, y: float64 }

func Point.origin(): Point { Point{ x: 0.0, y: 0.0 } }

func Point.distance(a: Point, b: Point): float64 {
  Math.sqrt((a.x - b.x) * (a.x - b.x) + (a.y - b.y) * (a.y - b.y))
}

func Point.norm(p: Point): float64 { p.distance(Point.origin()) }

type Circle = { radius: float64 }
type Rect = { width: float64, height: float64 }
type Shape = Circle | Rect

func Shape.area(s: Shape): float64 {
  if s is Circle { 3.14159 * s.radius * s.radius } else { s.width * s.height }
}

type Box[T] = { value: T }

func Box.map[T, U](b: Box[T], f: func(T): U): Box[U] { Box{ value: f(b.value) } }

var lengths = Array.map(points, Point.norm)
var box = Box{ value: 2 } | Box.map({ x * 10 })        // Box{ value: 20 }
```

At run time the functions are fields of the type's tag or constructor (section 12), so
`Geometry.Point.norm` is a field read like `Array.map`, `Point.norm` is a function value, and
`p.norm()` reads the same field of `p`'s tag. The standard library is written this way: `Result.ok`,
`Mutex.new`, and `Atomic.load` are functions on the types `Result`, `Mutex`, and `Atomic` (section
11).

## 7. Nullability

`null` is a value of type `null` and nothing else. There is no `undefined`. A variable of type
`string` can never hold `null`; a variable of type `string | null` can. There is no `Option`
wrapper: a nullable type is a union with `null`, so `T | null | null` is `T | null`. Where the
difference between absent and null matters, ask the container instead of the value: `Map.has(m, k)`
tells a missing key from a stored `null`.

```ant
func find(users: Array[User], id: int): User | null {
  Array.find(users, { x.id == id })
}
```

Three constructs handle nullable values, and together they replace the combinators other languages
attach to an option type:

```ant
var user = find(users, 7)

var city = user?.address?.city          // string | null: null if any link is null
var label = user?.name ?? "anonymous"   // string: right side when left is null

if user != null {
  println(user.name)                    // user: User here
}
```

`?.` applies to field access, indexing, and calls, spelled `a?.b`, `a?.[i]`, and `f?.(x)`; each
yields `null` when the left side is null. `??` takes any expression on the right, including `return`
and `panic`, so `value ?? panic("unreachable")` unwraps and `value ?? return null` propagates. Both
operators require a left side whose type includes `null`; on any other type they are dead code and a
compile error. A `null` left side skips the rest of the postfix chain, so the links after `?.` see
the type without `null`: in `user?.name.length()` the `.length()` applies to a `string` and the
whole is an `int | null`, and `user?.name?.length()` is a compile error. A second `?.` is needed
only where the link itself is nullable, as `address` is in `user?.address?.city`.

### Narrowing

The checker narrows after a test, as in the last example, but only for a local variable, a
parameter, or a top-level `let` (below):

- A condition narrows after `x is T`, `x == null`, or `x != null`, through `&&`, `||`, and `!`. The
  `else` branch gets the complement: the union minus the tested member. A test through an interface,
  an anonymous record type, or a bounded type parameter narrows the `then` branch to `T` and leaves
  that member in the `else` branch, since it holds other types too (section 5, `is`).
- When an `if` has no `else` and its branch has type `never`, because it ends in `return`, `break`,
  `continue`, or an expression of type `never`, such as `panic(...)`, `Panic.raise(p)`, or a call of
  a function declared to return `never`, the complement applies to the rest of the block, so
  `if user == null { return }` leaves `user` a `User` below it. `x ?? return ...` and
  `x ?? panic(...)` narrow the same way, and so does `assert(cond)`, as `if !cond { panic(...) }`
  (section 8, `assert`).
- After a `while` whose body contains no `break`, the complement of its condition holds, whatever
  the body assigned, because the condition was evaluated last.
- An assignment narrows the variable to the type of the assigned expression, and where branches
  meet, the variable has the union of the branch types, so `if c == null { c = load() }` leaves `c`
  a `Config`. In that union, and in the type of an `if` or of a body whose branches it joins, a
  member that satisfies an interface among the members is absorbed by it, and so is a named record
  type assignable to an anonymous record type among them: a `Shape` narrowed to a `Circle` in one
  branch is a `Shape` again where the branches meet (section 4, Interfaces). The narrowing holds
  even when it makes a later test dead: with `v: UserId | string`, after `v = "plain"` the test
  `v is UserId` is a compile error, since `v` is then a `string`.
- Otherwise a narrowing lasts until the next assignment to the variable. Inside a loop, an
  assignment anywhere in the body cancels it from the loop head on.

A field path such as `user.address` never narrows, because any call between the test and the use may
reassign it. Bind it to a local first, or use `?.` or `??`. A top-level `var` of a library,
including an imported one, never narrows either, because any call may reassign it; read it into a
local first in the same way.

A top-level `let`, of a library or a script, and an imported `let` narrow in any function, lambda,
or block that tests them, like a local `let`. Nothing can reassign them, and reading one before its
initializer has run panics rather than returning a stale value, so the narrowing is sound. A test
outside a `func` declaration does not reach into it: the declaration is hoisted and has no position,
so it may run before the test.

```ant
// settings.ant
export let Override: Settings | null = loadOverride()
```

```ant
// app.ant
import "./settings.ant" { Override }

func port(): int {
  if Override != null { Override.port } else { 8080 }    // ok; with var, a compile error
}
```

A script's top-level `var`s are different: a script cannot be imported, so only its own code assigns
them, and they are locals of the script body (section 10). They narrow in its top-level code like
any local, and the script's `func` declarations, like its lambdas, are nested bodies under the rule
below, so a `var` never narrows inside them.

Narrowing is limited to locals because a local can go stale in only one way, by reassignment: a
record's tag never changes and a reference never becomes `null` on its own. Another goroutine can
reassign a local only through a closure that captures it, so one rule about closures makes narrowing
sound under concurrency. A nested body is a lambda, an anonymous `func`, a `go` block, or a `defer`
block, and the rule has two directions:

- A local assigned inside a nested body never narrows in the enclosing function, since the
  assignment may run at any moment.
- Inside a nested body, an outer `var` never narrows: it has its declared type, and a test there
  does not narrow it either, since a call or another goroutine may assign it between the test and
  the use. An outer `let` or parameter keeps its narrowing there and narrows after a test there,
  because nothing can change it, so the narrowing holds whenever and wherever the body runs. Bind a
  `var` to a `let` to narrow it inside a nested body.

```ant
let user = find(id)                          // User | null
if user != null {
  Mutex.withLock(lock, { println(user.name) })  // ok: user keeps its narrowing
}

var current = find(id)
Mutex.withLock(lock, {
  if current != null { println(current.name) }  // compile error: an outer var never narrows here
})

var hit: User | null = null
go { hit = find(id) }                        // assigned in a go block
if hit != null { println(hit.name) }         // compile error: hit never narrows
```

```ant
if user.address != null { println(user.address.city) }   // compile error: a path does not narrow
var address = user.address
if address != null { println(address.city) }             // ok
```

## 8. Errors

### `Result`

Expected failures are values of `Result[T, E]`, a tagged union of two records:

```ant
type Ok[T] = { value: T }
type Err[E] = { error: E }
type Result[T, E] = Ok[T] | Err[E]
```

`Result.ok(value)` and `Result.err(error)` are plain functions that build the two records;
`Ok{ value: 1 }` is the same value as `Result.ok(1)`. The error type is whatever the author chooses.
The standard library uses `Error`, a record of a message and a kind (Error kinds, below) that
context can be added to (see Wrapping errors); user code often declares a tagged union of its own.
`Result.fail(message)` is `Result.err(Error{ message })` typed `Result[T, Error]`, the short way to
fail with a message. It fits only where the error type is `Error` itself: under a wider one, such as
`ParseError | Error`, it is a compile error, since type arguments are invariant (section 4), and
`Result.err`, which takes its error type from the expected one, is the form to write.

```ant
type EmptyInput = {}
type BadDigit = { at: int }
type ParseError = EmptyInput | BadDigit

func parseInt(s: string): Result[int, ParseError] {
  if String.isEmpty(s) { return Result.err(EmptyInput{}) }
  ...
  Result.ok(n)
}

var parsed = parseInt(input)
if parsed is Ok { println("parsed ${parsed.value}") }
else {
  var error = parsed.error                 // parsed: Err[ParseError] here
  if error is EmptyInput { println("nothing to parse") }
  else { println("bad digit at ${error.at}") }   // error: BadDigit here
}
```

Because unions are flat, error types compose without wrapping. A function that parses a file can
return `Result[Config, ParseError | Error]` and `try` both kinds of call. The narrower
`Result[Config, ParseError]` is not itself assignable to the wider type, since type arguments are
invariant (section 4): `try` widens on the way out, and `Result.mapErr(r, { x })` widens explicitly
where `try` does not apply.

**Error kinds.** `Error` carries a kind beside its message, for the few failures a program tells
apart:

```
type Error = { message: string, kind: Error.Kind | null = null }
type Error.Kind = Error.NotExist | Error.Exist | Error.Permission
```

The message is for a person and the kind is for the program. `Error.Kind` is an enumeration (section
4, Tagged unions), tested with `is`: `r.error.kind is Error.NotExist` holds when what the call named
is not there, whatever words the platform has for it. `stdlib.md` says when the library sets each
kind, and a built-in package's page when the package does. Most failures have none, and their `kind`
is `null`, as it is in `Error{ message: "..." }` (section 4, Field defaults).

```ant
func readOr(path: string, fallback: string): Result[string, Error] {
  let text = File.read(path)
  if text is Err && text.error.kind is Error.NotExist { return Result.ok(fallback) }
  text
}
```

A program may set a kind on an `Error` it builds, and the kind then claims the library's meaning. It
cannot add kinds: a failure a program names in its own terms is a type of its own, as `ParseError`
is. `text.error.kind` is a field path and does not narrow (section 7), so a chain meant to cover
every kind binds the kind to a local and has an arm for `null` beside one for each member. The field
shares only its name with the kind that every value carries (section 4, Kinds).

### `try`

`try` unwraps a `Result`. Its operand must have a `Result[T, E]` type. On `Ok{ value }` it evaluates
to the value, of type `T`; on an `Err` it returns a fresh `Err` carrying the same error from the
enclosing function, typed by that function's return type. The enclosing function must therefore
return a `Result` whose error type accepts `E`, or such a `Result` or `null`, since `Err[E]` is
assignable to `Result[U, E] | null` too; an inferred return type must come out one of the two. A
`go` or `defer` block has no result, so `try` directly inside one is a compile error. Outside every
boundary (section 5), in a library's top-level initializer or a field default outside a lambda,
there is no function to return from, so `try` there is a syntax error, as `return` is; in a script's
top-level code it returns from the script body (section 10); a parameter default evaluates in the
called function, which a `try` in it returns from. `try` reads only the outer tag, so on an
`Ok[Ok[int]]` it yields the inner `Ok[int]`. It has no nullable form: `x ?? return null` propagates
`null` (section 7), and a `Result[T, E] | null` operand needs that first. An operand of type
parameter type is a compile error, since it is not a `Result`; under erasure a second meaning chosen
by static type would be unsound.

```ant
func loadConfig(path: string): Result[Config, Error] {
  var text = try File.read(path)
  Json.decode(text, type(Config), rejectUnknown: true)
}
```

`try` binds like a prefix operator: `try f(x) | g()` means `(try f(x)) | g()`, which unwraps the
first stage and pipes the value onward. To propagate the error of a whole pipeline, parenthesize it:
`try (xs | Array.map(parse) | Result.all())`.

Besides the two constructors and `Result.fail`, `Result` provides `Result.map`, `Result.mapErr`,
`Result.wrapErr`, `Result.unwrap` (panics on an error), `Result.unwrapOr`, `Result.isOk`, and
`Result.all` (section 11).

### Wrapping errors

`Error.wrap(e, context)` returns a new `Error` whose message is `context`, `: `, and the message of
`e`, as Go's `fmt.Errorf("%s: %w")` writes it, and whose kind is `e`'s; `e` is untouched, and an
empty `context` is joined like any other. `Result.wrapErr(r, context)` returns `r` itself when it is
an `Ok`, and an `Err` holding `Error.wrap(r.error, context)` when it is an `Err`. Under `try`, a
`wrapErr` stage is parenthesized together with the call it wraps, as any pipeline is (see `try`):

```ant
func loadConfig(path: string): Result[Config, Error] {
  var text = try File.read(path)
  Json.decode(text, type(Config), rejectUnknown: true) | Result.wrapErr("parse ${path}")
}

var config = try (loadConfig("app.json") | Result.wrapErr("load config"))
println(config)
```

On a truncated `app.json` the script ends with the message
`load config: parse app.json: unexpected end of JSON input` (section 10, Scripts). A wrapped error
keeps its text and its kind and nothing else: it is a fresh record, so `Record.same` with the
original is false, and there is no chain of causes to walk. An error that code branches on is a type
of its own (see `Result`), where a cause is an ordinary field, and `Result.mapErr` turns it into an
`Error` when a person is to read it; for the library's errors it is the `kind`.

A kind says what failed, not which call failed, and it travels as far as the error does: if
`loadConfig` also read the files that a config includes, its `Err` for a missing one would be
`Error.NotExist`, as for a missing `app.json`. So a program tests a kind on the result of the call
it is about, and a function whose `Err` should not pass a kind on drops it with `Result.mapErr`,
building an `Error` of the message alone.

Messages follow one convention, so that the joined text reads as one line:

- A message is lowercase and has no closing punctuation, since it may end up inside a longer one.
- A context names the operation and the argument that matters, `parse app.json`, not
  `failed to parse the config!`. Words like "error" and "failed" add nothing to an error.
- A function adds the arguments it knows. A library call that takes a path, an address, or a URL
  names it in its message (`stdlib.md`), so a caller of `File.read` does not repeat the path.
- A caller adds what it was doing, which the callee cannot know. It adds the target too when the
  error comes from a handle, such as `File.readLine` on standard input, or is a context's reason
  such as `cancelled`, since neither names one (section 9, Waiting).

### `panic`

`panic(message)` is a prelude function of type `never`. It stops the current goroutine immediately.
It is for bugs and impossible states, never for expected failures. A panic in the main goroutine
ends the program with a non-zero exit status; a panic in any other goroutine ends only that
goroutine (section 9). `Panic.catch` stops one on its way and makes it a value (see Catching a
panic).

Section 12 lists every operation that panics. The common ones: integer overflow, integer division by
zero, array index out of range, lossy numeric conversion, and `unwrap` on the wrong case.

### `assert`

`assert(cond, message)` panics when `cond` is `false`, with a message that quotes the condition and
shows the values it was computed from. `message` is optional. It is always on: no flag or build mode
removes it.

```ant
func pop[T](stack: Array[T]): T {
  assert(len(stack) > 0, "pop on empty stack")
  ...
}
```

```
panic: assertion failed: len(stack) > 0 (0 > 0): pop on empty stack
  stack = []
  at pop (stack.ant:2:9)
  at module main.ant (main.ant:14:9)
```

- **Evaluation.** `cond` is evaluated once. If it is `true`, `assert` returns `void` and `message`
  is never evaluated, as the message of `if !cond { panic(message) }` is not. If it is `false`,
  `message` is evaluated and the goroutine panics as `panic` does. The innermost frame of the trace
  is the `assert` call.
- **The message.** The panic message is `assertion failed: `, then the condition as `ant fmt` prints
  it on one line, then the comparison's values in parentheses when there are any, then `: ` and
  `message` when it is not empty. The parts follow, one per line (below). Comments and line breaks
  in the source do not appear.
- **The comparison.** When the outermost operator of `cond` is `==`, `!=`, `<`, `<=`, `>`, `>=`, or
  `is`, its two values follow the condition, so they stand next to the text they belong to:
  `total == expected (9 == 10)`. For `is`, the right side is the tag the left value carries, or its
  kind when it has none: `shape is Circle (Square{ side: 2 } is Square)`. A failed `!=` against the
  literal `null` names the other side instead, since both values are `null`:
  `user != null (user is null)`.
- **The parts.** On the following lines comes `text = value`, indented by two spaces, for each name,
  field access, index, and call inside `cond` that ran, in the order it finished:
  `assert(isSorted(xs))` shows `xs = [3, 1, 2]`. Left out are literals, the callee of a call, the
  object of a field access or an index (the access is shown), the comparison's two operands (already
  in parentheses), the whole condition, the bodies of lambdas, and a part whose value is a function.
  In `x.f(…)` the callee is `f`: when `x` is passed as the first argument (section 5, Calls through
  `.`), it is shown as one, so `assert(xs.contains(5))` shows `xs = [1, 2]` as
  `assert(Array.contains(xs, 5))` does; a namespace, or a record whose field `f` is called, is not.
  A text that repeats is shown once, with its first value. A part that `&&`, `||`, `??`, or `?.`
  skipped did not run and is not shown.
- **Values.** Every value is rendered by `String.from`, as inside an array, so a string is quoted:
  `name == "Anne" ("Ann" == "Anne")`. The comparison's values are shown in full. A part's value
  longer than 200 code points shows its first 100 and its last 100, joined by an ellipsis with a
  space on each side, so that one large input does not bury the report. These are the values the
  evaluation already produced; nothing is evaluated a second time.
- **Narrowing.** After `assert(cond)`, the rest of the block is narrowed as after
  `if !cond { panic(...) }` (section 7, Narrowing), so `assert(user != null)` leaves `user` a
  `User`.
- **Not a value.** `assert` may only be called by name, since its message needs the condition as
  written, which exists only at a call site. Any other use of the name, such as
  `Array.map(flags, assert)`, is a syntax error. It is the one prelude name that is not a value.

```ant
assert(lo <= mid && mid < hi)
// panic: assertion failed: lo <= mid && mid < hi
//   lo = 0
//   mid = 5
//   hi = 5
```

`assert` states something the program believes is true, so that a bug shows where it is made instead
of where it is noticed: a documented precondition of a function ("panics if n < 0"), an invariant of
a data structure or a loop, a value that cannot be `null` here, or the expectation of a test. Input
from a user, a file, or the network is never asserted; it is a `Result`. If the program can recover
by doing something else, it is a `Result`; if the only fix is to change the code, it is an `assert`.
A message names the reason the condition should hold, not the condition again. In a test, a failed
`assert` fails the test, and the report shows the same message (section 10, Tests).

### `defer`

`defer` schedules a block to run when the enclosing block exits, whether by falling off the end,
`return`, `break`, `continue`, or panic. Deferred blocks run in reverse order of registration.
`Os.exit` ends the process without unwinding, so no deferred block runs.

```ant
func copy(src: string, dst: string): Result[void, Error] {
  var input = try File.open(src)
  defer { File.close(input) }
  var output = try File.create(dst)
  defer { File.close(output) }
  try File.pipe(input, output)
  File.close(output)
}
```

The last line closes `output` explicitly, since a close can fail and a deferred block's value is
discarded; the deferred close then does nothing. `input` is only read, so its deferred close is
enough.

### Catching a panic

`Panic.catch(f)` calls `f` with no argument and returns `Ok` of its value. When a panic leaves `f`,
it returns an `Err` holding the panic instead, once the deferred blocks inside `f` have run. A panic
is a record of two prelude types:

```
type Panic = { message: string, trace: Array[Panic.Frame] }
type Panic.Frame = { function: string, path: string, line: int, column: int }
```

The trace is the goroutine's stack when the panic began, innermost first, the frames the runtime
writes to standard error for a panic it reports. A frame names a function, the path of its module,
and the line and column, counted from 1, where that function was: the panic itself in the first
frame, a call in the others. The column is that of the token that does the operation: the `(` of a
call, a conversion included, the `[` of an index, the operator of an arithmetic panic, so that in
`f(a)(b)` or `a[i][j]` it names the one that failed. A declared function's frame is named as
declared, `pop` or `Point.norm`; a lambda's or an anonymous `func`'s is named `func`, a `go` block's
`go block`, a module body's `module` and the module's path, and a test body's `test "name"` (section
12). A `defer` block has no frame of its own: a panic in one is reported in the frame of the body
that registered it. The prelude is not written in Ant, so a call of a prelude function has no frame:
a lambda the prelude calls, as `Array.map` calls its argument, is a frame directly above the one
that called the prelude function. A callback the prelude calls on a goroutine of its own, as
`Parallel` does, has no caller there, so arguments that do not fit it panic in a frame of the
function that called the prelude function, at that call. A path is the module's path as the program
was given it: the entry file as on the command line, an imported module joined to its importer's
directory. A module of a package (section 10, Packages) is named by its package instead, as
`github.com/ant-src/yaml@1.2.0/parser.ant`: the package's path, `@`, its version, and the file's
path from the package root, not its place in the store, so a trace reads the same on every machine.
The trace runs past `f` to the goroutine's root. A panic in a deferred block replaces the one in
progress (section 12), so `catch` sees the last. A caught panic is not reported. `Panic.raise(p)`
panics with `p`'s message and trace, the trace unchanged, so a panic that a caller does not handle
goes on as though it had not been caught; a later `catch` returns a new record equal to `p`, so
`Record.same` with `p` is false. Left unhandled, it is reported where it ends a goroutine.

```ant
type Job = { id: int, input: string }

func runAll(jobs: Array[Job]) {
  for job in jobs {
    var done = Panic.catch({ handle(job) })
    if done is Err { println("job ${job.id}: ${done.error.message}") }
  }
}
```

`catch` belongs at the edge of a unit of work that must not take the others down with it: a job, a
request, a test, a plugin. It is not a second way to fail. A panic carries only a message, so there
is nothing to branch on, and a failure a caller is meant to handle is a `Result` (see `Result`).
Only a panic is caught: `Os.exit` and the end of a run the host cancels (section 9) pass through,
and a goroutine started inside `f` panics on its own (section 9, Panics in goroutines). A panic can
leave shared data half changed. `Mutex.withLock` releases its lock as the panic leaves the block,
but what the block wrote before the panic stays written, and the code that catches it decides
whether that data can still be used.

## 9. Concurrency

### Goroutines

`go` runs a block on a new goroutine and returns immediately, with type `void`. There is no handle
to join or to read a result from: results come back through shared memory (see Sharing results),
completion through a `WaitGroup`, and a goroutine's panic is reported, not returned. Goroutines are
cheap, and any function can start one or block inside one; there are no `async` functions or colored
call chains. Blocking library calls such as file and network I/O block only the calling goroutine.

```ant
go { sendReport(report) }
```

The main goroutine is the one that loads the program and runs its script (section 10). The program
exits when the script body ends, regardless of other goroutines.

The host can end a run before that: the `ant` command on an interrupt the program did not ask for
(`stdlib.md`, `Os.interrupt`), a Go program by cancelling the context it gave `Run`. Every goroutine
then ends at its next call or loop iteration, a blocking call returns with the reason `cancelled`,
and the process exits after a short grace. That is an end, not an event a program handles; the
interrupt a program asks for is the event. The run's context has no deadline under `ant run` and
`ant test`, whose `-timeout` ends the run as an interrupt does; a Go host's context gives the run
its deadline, if it has one. A program whose goroutines all wait on each other waits until the host
ends it: nothing detects a deadlock.

### Synchronization

Goroutines coordinate through shared memory guarded by the sync objects of the standard library,
`Mutex`, `RwMutex`, `WaitGroup`, `Once`, `Cond`, and `Atomic[T]`; through channels, `Channel[T]`,
which carry values from goroutine to goroutine and block the side that is ahead; and through
contexts, `Context`, which bound a wait with a deadline or end it with a cancellation. Each is a
reference value created by its `new` function, and section 11 lists their operations. A `select`
(section 5) waits on several of them at once, and Waiting, below, shows how a program waits for
several things.

Work whose shape is known when it starts, every element of an array, every job on a channel, or a
few different tasks, runs through `Parallel` (section 11). Each of its calls starts the goroutines,
at most `limit` at once where it takes a limit, waits for all of them, and raises a callback's panic
in the caller:

```ant
func fetchAll(urls: Array[string], ctx: Context): Array[Result[Http.Response, Error]] | null {
  Parallel.map(urls, func(url: string, work: Context) { Http.get(url, ctx: work) }, limit: 20, ctx: ctx)
}
```

### Waiting

A context becomes done once: when a call cancels it, when its deadline passes, or when its parent is
done. Every context descends from the run's, so a cancelled run ends every wait. Every library call
that waits for another goroutine, a process, a peer, or the clock takes a context as its last
parameter, `ctx: Context | null = null`, and gives up when the context is done. What giving up means
follows the call's return type: a `Result` is `Err` with the context's reason as its message, a
value-or-null is `null`, and a `void` call returns early, so the program asks `Context.isDone` when
it needs to know. With `null` the call waits until its condition holds or the run is cancelled.
Locks and conditions take no context, nor do `Context.wait`, which waits on its own context, and
`Once.do`, which waits for the first run. A call that waits only for the OS to read or write takes
none either, as in Go: a call on a path and a write to a handle. A read of a handle whose other end
may wait, such as a connection or a pipe, takes one (`stdlib.md`, File).

```ant
var ctx = Context.new(2s)
var reply = Channel.receive(replies, ctx) ?? return Result.fail("no reply")
```

A goroutine that waits on several channels writes a `select` (section 5) in a loop, one clause per
source, and a transition is the block's own `return` or `break`:

```ant
func generating(s: Session, ctx: Context): void {
  while true {
    select {
      Context.wait(ctx) { return }
      Channel.receive(s.speechStarted) {
        flushRenderer(s)
        Context.cancel(s.generation)
      }
      var message = Channel.receive(s.userMessages) {
        if message != null { Array.push(s.pendingMessages, message) }   // deferred to the next state
      }
      var interrupt = Channel.receive(s.interrupts) {
        if interrupt != null { s.turn.interrupt = interrupt }
        return
      }
    }
  }
}
```

When the producers are the program's own, one channel can carry them all: a mailbox whose element
type is a union of the events, and a loop over it with an `is` chain. Every event then reaches
whatever state is current, in arrival order across all sources, and a state defers what it cannot
handle. The first of several things is the mailbox's shape too: a goroutine per source, one receive,
and a context that stops the rest.

```ant
type Line = { text: string }
type Timeout = {}

func lineOrTimeout(input: File.Handle, wait: Time.Duration): Line | Timeout {
  var events: Channel[Line | Timeout] = Channel.new()
  var ctx = Context.new()
  go {
    var got = Result.unwrapOr(File.readLine(input, ctx), null)
    if got != null { Channel.send(events, Line{ text: got }, ctx) }
  }
  go {
    Time.sleep(wait, ctx)
    Channel.send(events, Timeout{}, ctx)
  }
  var event = Channel.receive(events) ?? Timeout{}
  Context.cancel(ctx)
  event
}
```

A worker pool is `Parallel.each` over a channel of jobs, and the first of several tasks to end, or
to succeed, is `Parallel.race` or `Parallel.any` (section 11). A ticker is `Time.ticker`
(`stdlib.md`), a channel that a `select` reads beside the others. A goroutine that should stop
checks `Context.isDone` between steps and passes the context into its waits; one that ignores its
context runs until the run ends.

### Data races

Reading and writing the same memory from two goroutines without synchronization is a data race. A
data race is a program error. The runtime guarantees memory safety in its presence, but not any
particular result:

- A racy read of a variable, field, or element observes some value that was stored there, never a
  mix of two or a value from nowhere. Since every store into a slot has the slot's declared type,
  the checker's types stay true in a racing program.
- A racy array, `Bytes`, map, or set operation observes the state before or after each concurrent
  mutation, or panics with the ordinary index error, or finds the key absent, never a corrupted
  structure. An operation over many elements, such as `Array.map`, may see some of several racing
  stores and not others, and one over many bytes, such as `Bytes.read` of a `uint32` or
  `Bytes.copy`, may see or leave a mix of two states. A store of a byte that races with growth may
  land in the storage being replaced and be lost. Each operation on a `Random` generator (section
  11), a whole `shuffle` included, comes before or after every racing one, so its values are those
  of some order of the draws.
- The interpreter itself never crashes.

An implementation may also detect a race and end the program with a report and exit status 1, since
the state of a racy program is not worth continuing.

A `let` is written once, by its initialization, and a goroutine whose `go` comes after the
declaration is ordered after that write (Visibility, below), so its reads of a local `let`, a
parameter, or a loop variable never race. A top-level `let` can race only with its own
initialization, when a goroutine started during module initialization reads it before the
initializer runs, which is already a program error for a `var`. The guarantee covers the binding
alone: whether its value can race is the value's business.

_Implementation note._ The guarantee costs one word per value, so that a variable, field, or element
store is a single machine word and cannot tear, plus an atomic header load per array or `Bytes`
operation with `push` and `pop` under a lock, and one lock per map or set operation, shared between
reads, since a read during a resize is not safe with mutations alone locked. An implementation in a
language whose strings or dynamic values span two words boxes them.

### Visibility

Within one goroutine, effects happen in program order. Across goroutines, a read observes the write
that happens before it when no other write to that location is ordered between them; a read that
nothing orders against a write may or may not see it, and observes some write that is not ordered
after it and is not hidden by another write ordered before the read. These are the orderings, in the
sense of Go's memory model:

- The `go` expression happens before the first action of the goroutine it starts.
- `Mutex.unlock`, and the release at the end of `withLock`, happen before every later `lock` of the
  same mutex. For an `RwMutex`, a write unlock happens before every later read or write lock, and a
  read unlock before every later write lock.
- A `WaitGroup.done`, or a `WaitGroup.add` that brings the counter to zero, happens before the
  return of the `wait` it unblocks.
- The completion of the function given to `Once.do` or `Once.value` happens before any call of them
  returns.
- All operations on all `Atomic` objects form one total order, and a `store` happens before every
  `load` that observes it.
- A send on a channel happens before the receive that takes its value completes, and a close happens
  before a receive that returns `null` because of it. On a channel of capacity 0, a receive happens
  before the send it takes from completes. On a channel of capacity `c` above 0, the `k`th receive
  happens before the `k + c`th send completes, so a buffered channel can count, as a semaphore does.
  A clause of `select` that is performed is a send or a receive.
- `Context.cancel`, and the passing of a deadline, happen before the return of every wait the
  context ends.
- Every action of a `Parallel` callback, its deferred blocks included, happens before the call
  returns or raises the callback's panic (section 11).

`Cond` adds nothing; its mutex supplies the order. A goroutine's exit is ordered with nothing, so a
program that needs a goroutine's result waits on a `WaitGroup`, not on the goroutine being gone. A
data race is then exactly two accesses to one variable, field, or element, or to the length of an
array, the key set of a map, or the members of a set, from different goroutines, at least one of
them a write, with no ordering between them.

### Sharing results

A local assigned inside a `go` block never narrows (section 7), so a goroutine does not hand back a
result by reassigning a local of its parent, even when a `WaitGroup` makes that safe. The checker
cannot see happens-before and does not try. Share through containers instead. Write into an array
slot, a map entry, a record field, or an `Atomic`, and after the wait read the value into a fresh
local and narrow that. A fresh local is a snapshot, so the same idiom reads shared state under a
mutex.

```ant
var results: Array[Result[Http.Response, Error] | null] = Array.filled(n, null)
go { results[i] = Http.get(url) }            // an index write, not a reassignment
WaitGroup.wait(wg)
var r = results[i]                           // a snapshot
if r != null && r is Ok { println(r.value.status) }

var latest: Atomic[Result[Http.Response, Error] | null] = Atomic.new(null)
go { Atomic.store(latest, Http.get(url)) }
WaitGroup.wait(wg)
var v = Atomic.load(latest)
if v != null && v is Ok { println(v.value.status) }

var config = Once.value({ load() })          // lazy initialization without a nullable variable
println(config().name)
```

A `Parallel` callback hands back a result the same way: it writes an array slot or a record field,
and the caller reads it after the call with no lock, since the call orders every callback before its
own return (Visibility). `Parallel.map` itself is this pattern for a whole array. Written by hand,
it is a goroutine per element writing its own slot and a `WaitGroup` for the join, which starts
every goroutine at once and leaves a slot `null` when its goroutine panics:

```ant
func fetchAllByHand(urls: Array[string]): Array[Result[Http.Response, Error] | null] {
  var results: Array[Result[Http.Response, Error] | null] = Array.filled(len(urls), null)
  var wg = WaitGroup.new()
  for entry in Array.entries(urls) {
    WaitGroup.add(wg, 1)
    go {
      defer { WaitGroup.done(wg) }
      results[entry.index] = Http.get(entry.value)
    }
  }
  WaitGroup.wait(wg)
  results
}
```

### Panics in goroutines

A panic ends the goroutine it occurs in, after running that goroutine's deferred blocks. The runtime
reports the message and stack trace on standard error. Nothing else happens: no other goroutine is
interrupted, and the program continues. Code that waits on a goroutine must therefore account for it
never finishing its work; the `defer { WaitGroup.done(wg) }` above is the usual pattern. A goroutine
that a test owns reports its panic to the test instead, which fails (section 10, Tests).

A goroutine that runs many units of work, such as a worker reading jobs or a server's handler loop,
calls each through `Panic.catch` (section 8, Catching a panic), so that a bug in one unit ends that
unit and the goroutine goes on to the next.

A panic that leaves a `Parallel` callback is not reported where it occurs. The call cancels its
scope, waits for the other callbacks, and raises the panic again in the caller with its original
message and trace, as `Panic.raise` does. It is reported once, where it finally ends a goroutine,
and not at all when a `Panic.catch` stops it.

## 10. Modules

Each file is a module: a sequence of `import` declarations followed by items, which are `var`,
`let`, `func`, `type`, and `interface` declarations and statements, in any order. A declaration
prefixed with `export` is visible to other modules; everything else is private. The module's `//!`
lines, before its first `import`, document it (section 2).

```ant
// geometry.ant
export type Point = { x: float64, y: float64 }

export func distance(a: Point, b: Point): float64 {
  Math.sqrt((a.x - b.x) * (a.x - b.x) + (a.y - b.y) * (a.y - b.y))
}
```

A module is a record. Its top-level scope is a record whose fields are its declarations, and
`export` marks the fields other modules may see; a test file sees them all (Tests, below). `import`
destructures that record: a record destructuring brings chosen exports into scope, with the usual
`name: alias` renaming, and a bare name binds the whole record as a namespace (Namespaces, below),
so `Geometry.distance` is a field read followed by a call and `Geometry.Point{ x: 1.0 }` is a field
read that yields a tag.

```ant
import "./geometry.ant" { distance, Point }
import "./geometry.ant" { distance: dist, Point }
import "./geometry.ant" Geometry

var d = Geometry.distance(p, q)
```

The path names a file, extension included: one relative to the importing file, written from `./` or
`../`, or one of a package (Packages, below). A module is identified by its canonical path, so two
spellings of one file are one module. The path comes first so that an editor knows the module before
the names are typed.

Types and values import alike. A `type` export is its tag, so a record built in one module passes an
`is` test written against the imported name in another, under whatever local name it was given. The
exported functions declared on a type come with it: `import "./geometry.ant" { Point }` makes
`Point.distance` available and `Point: P` makes it `P.distance`. A function without `export` is a
compile error outside its module, like any other private field, except in a test file. An
`interface` export is a name for the checker alone: the interpreter binds nothing to it. An importer
must be able to name an interface it is asked to satisfy, so an interface of the module that an
export names needs to be exported too: in an exported function's parameters, result, or bounds, an
exported interface's functions or bounds, an exported type's fields, alias body, or bounds, and an
exported `var` or `let`'s type. The same holds in a file of a package for an interface of an
internal file of the package (Packages, below). An alias looks through to what it names, so an
exported alias of such an interface is the same error. Any other private type may appear in an
export: the importer holds such a value but cannot name its type.

Imports are live and read-only. `export var` and `export let` are allowed; an imported name reads
the exporting module's current value each time, and assigning to an imported name or to a field of a
namespace from outside the module is a compile error. Two imports binding the same local name, or a
top-level declaration that shadows an imported name, are syntax errors, so every name in a file has
one visible origin. The prelude names count as imports in every module: `print`, `println`,
`eprint`, `eprintln`, `panic`, `len`, the type and conversion names such as `int` and `Result`, and
the namespaces. Unlike other imports, a prelude name cannot be shadowed in an inner scope either, so
`int` and `x is int` mean one thing everywhere; the parser enforces it, since the prelude is a fixed
list. There is no re-export. An import cycle is an error in both commands, since no module in it
could be initialized after its imports: `ant run` stops before any module runs.

Imports are resolved depth first in source order, and each module is initialized once, after
everything it imports. Within a module, `func` and `type` declarations are hoisted, so functions may
refer to each other in any order. The other items, `var` initializers and statements alike, run in
source order. An initializer or statement that refers to a later `var` outside a nested function
body is a compile error; reading or assigning one through a function call before it is initialized
is a runtime panic, since the checker does not trace calls. A `var` declared in a block, such as the
body of a top-level `if` or `for`, belongs to that block, as anywhere; only top-level `var`s are
fields of the module record.

### Namespaces

A **namespace** is a record whose fields are declarations, read with `.`: `Geometry.distance`,
`Point.distance`, `Array.map`, and `Os.cwd` are one operation, a field read (section 12), and
`Geometry.Point` or `Time.Instant` is the same read in a type. Three things are namespaces, and
nothing else:

- A type. Its name holds the functions declared on it (section 6, Functions on types) and, in the
  prelude, the types declared on it, as `Panic` holds `Panic.catch` and `Panic.Frame`. An interface
  is not one: its functions are reached only through a value (section 5, Calls through `.`).
- A module imported under a name, which holds the module's exports. It is not a value, so
  `let g = Geometry` is a compile error.
- A namespace of the prelude, such as `Array`, `Os`, or `Time`, which holds the functions, types,
  and constants that `prelude.d.ant`, or a host's declaration file, declares on its name
  (Declaration files, below).

Who may declare into a namespace follows from what it owns. A module owns itself and its types, so a
`func` in a module is declared on one of the module's own types or on none, and a `type` is never
qualified. The prelude owns a name in every module, so its declarations name any owner, and an owner
that no `type` declares is a namespace and nothing more: `Os`, `Time`, and `Reflect` are reached
only through `.`, cannot stand in an annotation or after `is`, and are not values, so `var t = Time`
is a compile error. An owner that a `type` does declare is a type as well, so `Mutex` is a type in
an annotation and a namespace in `Mutex.new()`, with no conflict between the two, since a type is
not a value (section 4, Type declarations). The interpreter has no notion of a namespace beyond the
record: a module record, a tag, a constructor, and a prelude namespace all hold their declarations
as fields (section 12, Expressions), and it tells a prelude namespace apart only to refuse an
assignment to one of its fields. The checker keeps each module's export table and each namespace's
members so that `Geometry.Point` also resolves in a type.

### Packages

A **package** is a git repository of Ant files with an `ant.json` at its root, at a version
(`packages.md`). A program lists the packages it uses in its **project file**, an `ant.json` of its
own, each under a short name, and imports their files by that name. A program with no project file
writes the package and its version in the import.

```ant
import "yaml" Yaml                // the package's main file
import "yaml/schema.ant" Schema   // another file of it
import "./config.ant" { Config }  // a file of the program
```

The path of an `import` takes one of five forms, told apart by its first segment, the text before
the first `/`:

| First segment      | Path                                                 | Names                                                                         |
| ------------------ | ---------------------------------------------------- | ----------------------------------------------------------------------------- |
| `.` or `..`        | `./file.ant`, `../dir/file.ant`                      | A file, relative to the importing file                                        |
| A name             | `yaml`                                               | The `main` file of the dependency named `yaml`                                |
| A name             | `yaml/dir/file.ant`                                  | That file of the dependency                                                   |
| A host, with a `.` | `github.com/ant-src/yaml@1.2.0`, or with `/file.ant` | A pinned package, in a program with no project file (`packages.md` section 4) |
| `ant`              | `ant/image`, or pinned as `ant/image@1`              | A built-in package (`packages.md` section 12)                                 |

A name starts with a letter and holds letters, digits, `_` and `-`. In the pinned form the package
path runs to the `@`, and the version from there to the next `/` or to the end. A file may follow.
Without one the `main` file is meant. `packages.md` section 1 gives the exact form of a name, a
package path, a version and a file.

`ant` is not the name of a dependency. After it come `/` and one word, a lower-case letter and then
lower-case letters and digits, and the two together are the name of a dependency that is a built-in
package of that path. `@` and a version of one number pin it, in a program with no project file. No
file follows either: a built-in package is one module. A pinned path with a host and a version of
one number names a built-in package of the host that runs the program, and takes no file either.

Anything else is an error: an absolute path, a path that is not relative and has a `\` or a `:`, and
a path such as `"util.ant"`, whose message offers `"./util.ant"`.

- **The project file.** A program's project file is the `ant.json` in the directory of its root
  module or the nearest directory above, up to the root of the file system. The search starts from
  the root module's real path, so a symlink to a script finds the project of the script. A host that
  gives the sources as a file system has the search start at the root's path there and stop at the
  root of that file system (`packages.md` section 10). Every file of the program outside the store
  of packages and outside a project's `ant.vendor` reads names through it. A file of a package reads
  names through the `ant.json` at the root of its own package, `dependencies` only. So `yaml` may
  mean different packages in two packages.
- **The temporary directory.** An `ant.json` directly in the system's directory for temporary files
  is not a project file, and the search goes on above it: any user of a machine can write the file,
  and it would make one project of every script below. That directory is the one the environment
  names, as Go's `os.TempDir` gives it, and `/tmp` and `/var/tmp` as well, where they exist.
- **Containment.** A file in a package imports files of the same package by relative path, and its
  declared dependencies by name, and nothing else. A relative path may not leave the package root, a
  path after a name has no `..`, and a package holds no symlinks.
- **Internal files.** A file of a package is **internal** when a directory on its path from the
  package root is named `internal`, in any letter case: `internal/scan.ant` and
  `json/Internal/num.ant` are, and `internals/x.ant` and `internal.ant` are not. Only a file of the
  same package imports one, by relative path; an import of one through a name or a pin is an error.
  So a package splits its code across files and keeps every file under `internal/` out of its API.
  An export of a file that is not internal may not name an interface of an internal file (Modules,
  above). That rule also holds in the program's own files, read from the directory of the project
  file, since a package's repository is the project its author checks. A root is not imported, so
  `ant run` of an internal file runs it.
- **Identity.** A module in a package is identified by the package's path, the line of its version
  (`packages.md` section 2) and the file's path. Two names for one package are one module and one
  set of types, and two lines of one package are two.
- **Built-in packages.** A package that is compiled into the host is one module, bound from the host
  and read from no file. Its declarations are those of its declaration file (Declaration files,
  below), every one an export. It is imported as any module is, under a namespace or by
  destructuring, and a file of it cannot be named.
- **Errors.** An import of a package that cannot be resolved is a load error, as a missing module is
  (Scripts, below). `check.md` section 3 lists the cases under the codes `missing-module` and
  `import`. What is wrong with a project as a whole, such as a lock that is missing or out of date,
  is reported once and not at each import (`packages.md` section 5).

### Scripts

A module with a statement at its top level is a **script**; any other module is a **library**. A
program is one script, the module given to `ant run`, and the libraries it imports. Two rules keep
it that way, and both commands enforce them:

- An `import` that names a script is an error, reported at the import together with the script's
  first top-level statement.
- `export` in a script is a syntax error.

So importing a module never runs program logic, though a library's `var` initializers may still call
anything.

```ant
//! Counts the lines of the files given as arguments.

var total = 0
for path in Os.args() {
  var text = try File.read(path)
  var n = len(String.lines(text))
  total += n
  println("${n} ${path}")
}
println("${total} total")
```

The script is initialized last, and its top-level code is the **script body**: the body of a
function that only the runtime calls, with the script's top-level `var`s as its locals. It is a
boundary (section 5), so `return` leaves it early, `try` returns an `Err` from it, `?? return`
returns the value after it, and `defer` registers on it; its deferred blocks run when it ends, by
its last item, by `return`, or by a panic. Unlike a function body, its last expression is discarded:
only a `return`, written or reached through `try` or `?? return`, gives it a result. It may return
`void` or an `Err`, which the checker enforces, so `return 5` is a compile error. A library has no
script body, so `return` and `try` in its top-level initializers, outside a lambda, are syntax
errors. Command-line arguments come from `Os.args()`.

`ant file.ant`, with any arguments after it, is `ant run file.ant`, and so is `ant file` for any
existing file whose name is not a command's, so a script installed without its suffix still runs. An
argument in the form of a package, `path@version` with or without a file, is run only by `ant run`
(`packages.md` section 11); after `ant` alone it is an error that names `ant run`. So a script whose
first line is `#!/usr/bin/env ant` (section 2) and that may be executed runs as `./file.ant`, and
its arguments reach `Os.args()` as they would through `ant run`. A library may have the line too,
and runs as any library given to `ant run` does.

`ant version` prints the version of the `ant` command, as in `ant v0.1.0`: the release it was built
from, or for a build from another commit a version after the last release that names the commit, as
Go's pseudo-versions do (`ant v0.1.1-0.20261114133051-294775cc3c24`). It takes no arguments.
`ant --version` is `ant version`. `ant help`, `ant -h` and `ant --help` list the commands with what
each does. `ant help` before a command, or `-h` or `--help` right after it, prints that command's
usage, what it does, and the flags it takes, and `ant help code` takes a subcommand after it as
`ant code` does. Each writes to standard output and exits with `0`.

The exit status is `0` when the script body ends with its last item or returns anything but an
`Err`; `1` when it returns an `Err`, after its deferred blocks have run and the `Err`'s `error`
field and a newline have been written to standard error, an `Error` as its `message` alone and any
other error through `String.from`, or when the main goroutine panics; and `2` when the program could
not be loaded because of a syntax error, an import cycle, a missing module, an import of a script,
an import of a package that the project file does not declare, a lock that is missing or out of date
(`packages.md` section 5), a built-in package that the host does not have (`packages.md` section
12), or a read of a name that only a declaration file declares (Declaration files, below). `try` and
`Result.unwrap` both end a script on an `Err`: `try` as an expected failure, reported as the error
alone, and `unwrap` as a bug, reported as a panic with its stack trace. `Os.exit` ends the process
with the status it is given and skips deferred blocks. A library given to `ant run` is initialized,
and the program exits with `0`.

The REPL that a bare `ant` starts runs each input as a script body of its own, whose declarations
stay for the inputs after it: `return` ends the input, `try` returns an `Err` from it, `?? return`
returns the value after it, and `defer` registers on it, its deferred blocks running when the input
ends. An input that returns an `Err` has it written to standard error as a script's is, and the REPL
goes on; one that returns anything else has that value printed, as the value of its last expression
would be. So `var page = try Http.get(url)` binds the response, or reports why there is none. In the
REPL `_` read as a value is the result the last input printed, for one that printed any; written, it
still discards. A `let` holds for the rest of the session: a later input may declare other names
again, but not a name bound by `let`, and it cannot assign one.

The REPL has no root module. It reads the names of packages as a file in the current directory
would: through the `ant.json` there or the nearest above and that project's lock, or with pinned
imports when there is none (Packages, above). A relative path is resolved against the current
directory. The REPL writes neither file, and an import that fails ends the input and not the
session. A file read with `:load` is an input too: it reads names as the REPL does, and its relative
paths are resolved against its own directory.

An input that completes with a declaration or a result of type `void` prints nothing. Any other
result except an `Err` is written to standard output as `println` writes it, with `String.from` and
a newline: a string prints without quotes, while a string inside a container keeps them. On a
terminal the REPL may color the result and break it over lines when it does not fit. The REPL reads
each input after the prompt `> ` and each line that continues an unfinished input after `. `. Both
prompts go to standard output, even when standard input is a pipe or a file.

At the start of an input, a line whose first non-whitespace character is `:` is a command instead of
Ant code. `:help` lists the commands and the editing keys; `:type expr` prints an expression's type,
`:doc name` prints standard-library documentation, `:load file.ant` evaluates a file in the session,
`:reset` starts a new session, and `:quit` (also `:q` or `:exit`) ends it. The session ends with
status `0` at the end of its input, on Ctrl-D on an empty line in a terminal, or on a quit command.
`Os.exit` ends it with the supplied status, as in a script. In a terminal Ctrl-C drops the current
input; pressing it again on an empty line before entering another input ends the session with status
`130`. An interrupt that ends the session also exits with `130`. In a terminal the REPL edits and
highlights the line, completes names, and keeps a history in `~/.ant_history`; `:help` lists its
keys.

### Tests

A file whose name ends in `_test.ant` is a **test file**. It is a library that may also hold `test`
declarations, which `ant test` runs (`test.md`). `ant run` refuses a test file, and so does an
`import` in a file that is not one; a test file may import another of its own package, for shared
helpers.

```ant
// stack_test.ant
import "./stack.ant" { Stack, parse } // parse is private

test "push then pop returns the value" {
  var s = Stack.new()
  Stack.push(s, 1)
  assert(Stack.pop(s) == 1)
}

test "pop on an empty stack panics" {
  var r = Panic.catch({ Stack.pop(Stack.new()) })
  assert(r is Err)
  assert(String.contains(r.error.message, "pop on empty stack"))
}

type Case = { input: string, want: int }

test "parse" {
  var cases = [
    Case{ input: "1", want: 1 },
    Case{ input: "-7", want: -7 },
    Case{ input: "0x10", want: 16 },
  ]
  for c in cases {
    test "${c.input}" {
      assert(parse(c.input) == c.want)
    }
  }
}
```

**Test files.** A test file holds `import`, `func`, `type`, `var`, and `test` declarations, and no
top-level statement, which would make it a script. What it exports only another test file of its
package can import, so helpers shared by several test files live in one, such as `helpers_test.ant`.

A test file sees only what it imports, but its imports reach every top-level declaration of a
module, exported or not: a destructuring names private ones as it names exports, a namespace reads
them with `.`, and the functions declared on an imported type come with it, private ones included.
They do not reach the names that module imports, since there is no re-export. Any module of the test
file's own package may be imported so, wherever it lies, and nothing private leaks into a program,
since only a test file can import a test file. A script cannot be imported (Scripts, above), so
logic worth testing moves into a library the script imports.

**Packages.** A test file imports another test file, and reaches the names a module does not export,
only inside its own package (Packages, above). The files of a package in the store are one package
here, and the program's own files are another. From any other package a test file gets what every
file gets: the exports of files that are not test files. So the tests of a project do not lean on a
dependency's helpers or private names, which may change in any release. A name in the
`devDependencies` of the project file may be imported only from a test file, and the
`devDependencies` of a package are never read (`packages.md` section 1).

**The `test` declaration.** `test`, a string literal, and a block:

```
test "name" { body }
```

1. **Where.** At the top level of a test file it declares a test. Inside the body of a test, at any
   depth of blocks and loops but not inside a nested function, lambda, `go` block, or `defer` block,
   it is a statement that runs a **subtest**. Anywhere else it is a syntax error. `test` is a
   keyword in test files only, and there not after `.` or `?.` nor before `:` (section 2): elsewhere
   it is a plain name, and `Regex.test` is a field in every file.
2. **Name.** A top-level test's name is a string literal without interpolation, not empty, and
   unique in its file, so tools know every top-level test without running anything. A subtest's name
   may interpolate, and is evaluated when the statement runs; an empty one panics. When two subtests
   of one test get the same name, the second is named with ` #2` appended, the third with ` #3`, and
   so on. A test's **full name** joins the names from the top-level test down with `/`:
   `parse/0x10`.
3. **Body.** The body is a boundary, like a script body (Scripts, above): `return` ends the test,
   `defer` registers on it, `try` returns an `Err` from it, and `?? return` returns the value after
   it. Its last expression is discarded. It may return `void` or an `Err`, which the checker
   enforces. A subtest's body sees the variables of the blocks around it, as a lambda's does. A test
   is not a value: nothing can call it, and the statement that runs a subtest has type `void`.
4. **Outcome.** A test **fails** when a panic leaves its body, from an `assert` or any other; when
   its body returns an `Err`; when a goroutine it owns panics or outlives it (below); or when one of
   its subtests fails. It is **skipped** when it calls `Test.skip` and has not failed. Otherwise it
   **passes**. A failure ends the body at once, as any panic does, after its deferred blocks run:
   there is no failure that records and goes on. A failed subtest does not end its parent's body,
   which goes on, to the next row of a table, and fails when it ends.
5. **Order.** Top-level tests run one at a time in source order, after every module of the test
   file's program has been initialized, and subtests in the order their statements run, each to its
   end before the statement after it, except tests that call `Test.parallel` (section 11, Test).
   Each body runs on a goroutine of its own, which the test owns.

**Goroutines.** A goroutine started while a test is current belongs to that test, and so does every
goroutine it starts in turn; the current test of a goroutine is the test whose body it runs or that
owns it, and the `Test` functions act on it (section 11, Test).

- A panic in a goroutine the test owns fails the test, with the panic's message and trace, instead
  of being written to standard error (section 9, Panics in goroutines). The test's body is not
  interrupted; the test fails when it ends.
- When the body and its deferred blocks have finished, and its parallel subtests have ended, the
  runner waits a short grace for the goroutines the test owns. One still running after it fails the
  test with `goroutine started at path:line:column outlived the test`, and the runner ends it as a
  cancelled run ends every goroutine (section 9, Goroutines): at its next call or loop iteration,
  with every blocking call it is in returning `cancelled`. So a leaked goroutine cannot disturb the
  next test.

### Declaration files

A file whose name ends in `.d.ant` is a **declaration file**: the signatures of names that are bound
outside the language, written as the prelude listing of section 11 and `ant doc` write them. The
prelude itself is one, `prelude.d.ant`, which an editor opens for a prelude name, and a host that
adds a namespace to the prelude gives its signatures as one. A declaration file holds declarations
only, with doc comments as in a module (section 2):

```
// Panic.Frame is one frame of a panic's trace.
type Panic.Frame = { function: string, path: string, line: int, column: int }
type Regex.Pattern
func Regex.compile(source: string, flags: string = ""): Result[Regex.Pattern, Error]
let Math.PI: float64
```

- A declaration is qualified by its owner, `Owner.name`, or unqualified. The owner is a namespace
  (Namespaces): a type the file declares, as `Panic` owns `Panic.Frame` and `Panic.catch`, or a name
  that nothing declares, as `Os` and `Time`, which naming as an owner makes a namespace. The order
  does not matter: `type Panic.Frame` may come before `type Panic`.
- A `func` has a signature and no body. A parameter may carry a default, as in a declared function
  (section 6).
- A `type` with no body, `type Regex.Pattern`, is **opaque**: its values come only from the
  functions declared on it. In a host's declaration file and in a built-in package's, `is` cannot
  test them, as for the synchronization types (section 11). The prelude's own bodiless types are the
  exception the table of Kinds lists (section 4): `Bytes` and `Html` are kinds of their own, and
  `Regex.Pattern` and the time types carry a tag, so `is` tests them by name. A record type may give
  its fields defaults (section 4, Field defaults).
- A `let` is a constant of a namespace, `let Owner.NAME: T`, with a type and no initializer, and is
  always qualified. A `var` in a declaration file is a compile error.
- An unqualified `func` or `type` is a name of the prelude's own, as `print` and `Result` are.
- A namespace that nothing declares takes its doc from a **section label**: a comment line holding
  its name alone, an empty comment line, and a paragraph, set off from the declarations by blank
  lines, as `prelude.d.ant` documents `Os`. `ant doc` and an editor show it where a declaration's
  doc would be (`doc.md`).
- The namespace of a type the file declares, for a call through `.` on its values (section 5), is
  its owner, `Time` for `Time.Instant`, or the type's own name when it has none, as `Mutex` is. No
  field of a record type may take the name of a function its namespace offers on the type, or
  `x.f()` would read the field where the author meant the function.
- There is no `import`, no `export`, no `interface`, and no statement: every declaration is visible,
  and the file sees only the prelude and its own declarations.

**The declaration file of a built-in package** (`packages.md` section 12) is the source of the
package's one module, and is read as a module, not as a part of the prelude:

- An unqualified `type` or `func` is an export of the module and not a name of the prelude. Every
  declaration is exported, and none takes a prelude name.
- A `func` is declared on a type of the file, as `func Image.resize`, or on none, as in any module
  (section 6, Functions on types). No other owner can be named, a `type` is not qualified, and the
  file declares no constant.
- A `type` with no body, as `type Db` in `ant/sqlite` (`sqlite.md`), is opaque, as in a host's file:
  its values come only from the package's functions, and they are resources (section 4, Kinds). Its
  functions are declared on it, and a value reaches them through `.`.
- A `func` has no body, since the host implements it, and states its return type, as every exported
  function does.
- A default of a field or of a parameter is an expression as in a module, which names the prelude
  and the types of the file: `fill: Color = Color{ r: 0, g: 0, b: 0, a: 0 }`. It is evaluated at
  each use that needs it, as a module's is (section 4, Field defaults, and section 6).
- A call that panics inside such a function panics at the call, as a call into the standard library
  does: the function has no frame of its own in the trace.

A declaration file cannot be imported, and `ant run` refuses one. `ant check` checks its signatures:
every type they mention must resolve, every default must fit its type, a name may be declared once,
and no declaration may take a prelude name, except in a file named `prelude.d.ant`, which is checked
as the prelude's own source. `ant fmt` formats a declaration file as it does a module, and `ant doc`
lists every declaration in it, since all are visible.

A declaration file in the directory of a program's root module is a **host's declaration file** for
that program: it declares what a host adds to the prelude, so that a script written for a host is
checked, completed, and documented with no host at hand. `prelude.d.ant` is never one.

- Its declarations join the prelude of every module of the program, wherever the module is, as the
  host's own signatures do. `ant check`, `ant code`, and an editor read them for the program, and
  `ant check` and an editor report the file's own errors, those `ant check` of the file reports,
  with the program's.
- Only the directory of the root module is searched, and not the directories above it or those of
  the modules the root imports. A module that is checked as a root of its own, as an editor checks
  the file it has open, sees the declaration files beside itself.
- A package written for a host names what that host adds to the prelude. Its modules are checked as
  every module of the program is: with the host's own signatures, or with the declaration files
  beside the program's root. A declaration file inside a package is read only when a file beside it
  is the program's root.
- A name the host that loads the program provides is the host's: the checker takes the host's
  signatures for it, and what a declaration file declares on that name is not read. So a host may
  keep its signatures in such a file, give them to the program itself, and have them read once.
- An error in such a file is the checker's to report, and keeps no program from running: a file with
  a syntax error declares nothing for a run, so a program beside it that reads none of its names, or
  that runs in a host which provides them, runs as it would without the file.
- The file declares and does not implement. A program that reads a name which only a declaration
  file declares cannot run: `ant run` and `ant test` report it as a load error with the code
  `undefined` (`check.md` section 3), at the first place the name is read, and exit with status 2
  before any module is initialized. A program beside such a file that does not read its names runs
  as it would without the file.
- The REPL has no root module and reads no declaration files, also for a file that `:load`
  evaluates: a name that only such a file declares is not defined there.

## 11. Standard library

The standard library is a set of namespaces in the prelude (section 10, Namespaces). Each holds the
functions, types, and constants `prelude.d.ant` declares on its name, so a type a namespace declares
is written through it, as in `Http.Response`; none has methods or state. Some are types as well:
`Result`, `Error`, `Panic`, `Bytes`, `Html`, `Random`, `Cmd`, and the types of section 9, whose
functions are declared on the type (section 6), so the name is a type in an annotation and a
namespace in an expression. `Array`, `Map`, and `Set` hold the functions of the three built-in
container types, and `String` those of `string`. Every function takes its subject as the first
argument, so it composes with `|` and is reached through `.` on the subject (section 5, Calls
through `.`): `xs.map(f)`, `s.trim()`, and `r.unwrapOr(0)` are `Array.map(xs, f)`, `String.trim(s)`,
and `Result.unwrapOr(r, 0)`. The namespace a value reaches is its type's, or the namespace that
declares its type, and `Ok` and `Err` reach `Result`, the one exception to a prelude type's own
name. No record type of the prelude has a field named like a function its namespace offers on it.
This section is the complete core library. The I/O namespaces `File`, `Http`, `Net`, `Path`, `Time`,
`Os`, `Json`, `Csv`, `Encoding`, `Url`, and `Crypto`, and `Cmd`, which runs other programs, are
policy rather than language and live in `stdlib.md`.

Signatures are written in Ant's own notation with bounds (section 4, Generics), and a parameter may
carry a default, which a call omits or names as for a declared function (section 6). A callback
whose result the library ignores is typed with a type parameter, never with `void`, so any lambda
fits; the library discards the value itself. The one exception is `Parallel.run`, whose callbacks
are a list, so one type parameter would force one result type on all of them. A function marked
`mutates` changes its first argument and returns `void`, the removed element, or whether it changed
anything; every other function leaves its arguments untouched and returns a new value.

A function that takes an array or a map and a callback reads the elements or entries once, when it
is called, and calls the callback on those. A callback that changes the collection changes it, but
not what the call visits: `Array.map(a, { Array.push(a, x + 10); x * 2 })` on `[1, 2, 3]` is
`[2, 4, 6]`, and a later element set or removed by the callback is visited with the value it had at
the call. A `for` loop reads its collection as it goes instead (section 5), and so does a sequence,
which reads its source each time it runs, so `Iter.fromArray(a)` sees what was pushed to `a` before
or during the run.

A function that can panic on a particular value says so in its comment, as in "panics if n < 0" or
"panics on overflow". Every function also panics when an argument has a kind it does not take
(section 12).

### Prelude

The prelude is a declaration file (section 10, Declaration files), `prelude.d.ant`, which declares
every name of this section and of `stdlib.md` with its doc comment; `ant doc` and an editor show it.
Besides the namespaces below, the prelude declares these names in every module:

```
type Ok[T] = { value: T }
type Err[E] = { error: E }
type Result[T, E] = Ok[T] | Err[E]
type Error = { message: string, kind: Error.Kind | null = null }   // the library's error type; see Result, Error, Panic, and Record
type Error.Kind = Error.NotExist | Error.Exist | Error.Permission   // what failed, where the library can say (stdlib.md)
type Error.NotExist = {}                         // nothing is at the path
type Error.Exist = {}                            // something is at the path already, or a directory is not empty, or a row has the key
type Error.Permission = {}                       // the OS denied the operation
type Panic = { message: string, trace: Array[Panic.Frame] }   // a caught panic; see Result, Error, Panic, and Record
type Panic.Frame = { function: string, path: string, line: int, column: int }   // innermost first in a trace
type Entry[K, V] = { key: K, value: V }          // yielded by maps
type Indexed[T] = { index: int, value: T }       // yielded by Array.entries
type Seq[T] = func(func(T): bool): void          // a sequence: pushes elements to yield until it returns false
type Integer = int8 | int16 | int32 | int64 | uint8 | uint16 | uint32 | uint64
type Number = Integer | float32 | float64
type Ordered = Number | string

print[T](value: T): void                         // String.from(value) to standard output
println[T](value: T): void                       // String.from(value) and a newline; println() writes only the newline
eprint[T](value: T): void                        // as print, to standard error
eprintln[T](value: T): void                      // as println, to standard error
panic(message: string): never
assert(cond: bool, message: string = ""): void   // panics if cond is false; message is evaluated only then
int8[T: Number](x: T): int8                      // panics if out of range, NaN, or infinite; likewise the other nine; a named primitive over a number is accepted and unwrapped
string(x): string                                // x is a string or a named primitive over string: the payload
bool(x): bool                                    // likewise
len(x): int                                      // x is an array, a map, a set, a string, Bytes, or a channel: its size
```

The twelve conversion names are built into the checker. The signatures give their shape; each also
accepts a value of a named primitive type whose base is a kind it takes, and unwraps it, so
`int(count)` works on a `Count` declared over `int` although `Count` is not assignable to `Number`
(section 4, Named primitive types).

`len` is built into the checker as well. It counts an array's elements, a map's entries, a set's
members, a string's code points (as `String.length` does), the bytes of `Bytes` (as `Bytes.length`
does), and the values a channel buffers now (as `Channel.length` does). It also accepts a named
primitive over `string` and unwraps it, as the conversions do, and a union or a bounded type
parameter whose every member it accepts. Any other argument is a compile error. As a value, `len`
takes its parameter type from the function type expected, which must be one of these, so
`Array.map(words, len)` is an `Array[int]`. The namespace functions stay; `len(xs)` and
`Array.length(xs)` are the same count.

`assert` is built into the checker and the evaluator (section 8, `assert`). Unlike every other
prelude name it is not a value: it may only be called by name, because its message needs the
condition as written.

`println` and `eprintln` are built into the checker too, so that they may be called with no
argument, which writes an empty line. `print` writes no newline, so a prompt or a progress dot needs
nothing else. `eprint` and `eprintln` write a warning or a usage line to standard error. None of
them is buffered, so output comes out in program order (stdlib.md, Os). They return `void`, and a
write they fail is ignored, as Go programs ignore what `fmt.Println` returns, except a write to a
stream whose reader has gone, a broken pipe, which ends the program with status 141 as SIGPIPE does
(stdlib.md, Os); so `ant run gen.ant | head` stops when `head` has read enough. A program that must
know of any other failed write writes with `File.writeLine(Os.stdout(), …)`, which returns a
`Result`.

### Array

`Array[T]` is dense and growable. `xs[i]` reads and `xs[i] = v` writes, and both panic when `i` is
out of range; `Array.get` returns `null` instead. Indices are `int`s from `0` up to but excluding
the length, and ranges are half-open: `from` inclusive, `to` exclusive.

```
Array.length[T](xs: Array[T]): int
Array.isEmpty[T](xs: Array[T]): bool
Array.get[T](xs: Array[T], i: int): T | null
Array.first[T](xs: Array[T]): T | null                         // null when empty
Array.last[T](xs: Array[T]): T | null                          // the element at length − 1; null when empty
Array.push[T](xs: Array[T], v: T): void                        // mutates
Array.extend[T](xs: Array[T], ys: Array[T]): void              // mutates; ys's elements in order, as ys was at the call
Array.pop[T](xs: Array[T]): T | null                           // mutates; removes and returns the last element; null when empty
Array.insert[T](xs: Array[T], i: int, v: T): void              // mutates; v becomes element i; panics if i is outside 0 ..= length
Array.removeAt[T](xs: Array[T], i: int): T                     // mutates; the removed element; panics if i is out of range
Array.slice[T](xs: Array[T], from: int, to: int): Array[T]     // panics if from > to, or if either is outside 0 ..= length
Array.concat[T](xs: Array[T], ys: Array[T]): Array[T]          // xs's elements, then ys's
Array.map[T, U](xs: Array[T], f: func(T): U): Array[U]         // f of each element, in order
Array.flatMap[T, U](xs: Array[T], f: func(T): Array[U]): Array[U]   // the arrays f returns, concatenated
Array.filter[T](xs: Array[T], f: func(T): bool): Array[T]      // the elements f accepts, in order
Array.reduce[T, A](xs: Array[T], init: A, f: func(A, T): A): A   // from the left, acc = f(acc, x) from init; init when empty
Array.find[T](xs: Array[T], f: func(T): bool): T | null        // the first element f accepts
Array.findIndex[T](xs: Array[T], f: func(T): bool): int | null   // the index of the first element f accepts
Array.findLast[T](xs: Array[T], f: func(T): bool): T | null    // the last element f accepts
Array.findLastIndex[T](xs: Array[T], f: func(T): bool): int | null   // the index of the last element f accepts
Array.some[T](xs: Array[T], f: func(T): bool): bool            // whether f accepts some element; false when empty
Array.every[T](xs: Array[T], f: func(T): bool): bool           // whether f accepts every element; true when empty
Array.countWhere[T](xs: Array[T], f: func(T): bool): int       // how many elements f accepts
Array.contains[T](xs: Array[T], v: T): bool                    // by ==
Array.indexOf[T](xs: Array[T], v: T): int | null               // first index, by ==
Array.lastIndexOf[T](xs: Array[T], v: T): int | null           // last index, by ==
Array.min[T: Ordered](xs: Array[T]): T | null                  // null when empty; NaN when any element is NaN; -0.0 below 0.0
Array.max[T: Ordered](xs: Array[T]): T | null
Array.minBy[T, K: Ordered](xs: Array[T], key: func(T): K): T | null   // the first element with the least key
Array.maxBy[T, K: Ordered](xs: Array[T], key: func(T): K): T | null   // the first with the greatest
Array.sort[T: Ordered](xs: Array[T]): Array[T]                 // ascending by <, stable; NaN after every number; -0.0 and 0.0 equal
Array.sortBy[T, K: Ordered](xs: Array[T], key: func(T): K): Array[T]   // ascending by key and <, stable; a NaN key after every number; -0.0 and 0.0 keys equal
Array.sortWith[T](xs: Array[T], cmp: func(T, T): int): Array[T]   // cmp < 0 puts a before b, > 0 after, 0 keeps their order; stable
Array.reverse[T](xs: Array[T]): Array[T]                       // the elements in reverse order
Array.unique[T](xs: Array[T]): Array[T]                        // the first of each == value, in order
Array.uniqueBy[T, K](xs: Array[T], key: func(T): K): Array[T]  // the first of each == key, in order
Array.chunk[T](xs: Array[T], n: int): Array[Array[T]]          // in order, n elements each, the last fewer when the length is not a multiple of n; panics if n < 1
Array.groupBy[T, K](xs: Array[T], key: func(T): K): Map[K, Array[T]]   // keys in first-seen order, elements in order
Array.countBy[T, K](xs: Array[T], key: func(T): K): Map[K, int]   // how many elements have each key; keys in first-seen order
Array.entries[T](xs: Array[T]): Array[Indexed[T]]              // each element with its index, from 0, in order
Array.range(from: int, to: int): Array[int]                    // empty when to <= from; panics if to − from is above 2^31 − 1
Array.filled[T](n: int, v: T): Array[T]                        // the same v in every slot; panics if n < 0 or n is above 2^31 − 1
Array.flatten[T](xs: Array[Array[T]]): Array[T]                // the inner arrays' elements, concatenated in order
Array.sum[T: Number](xs: Array[T]): T | null                   // null when empty; adds from the left with +, so panics when a partial sum overflows
Array.same[T](xs: Array[T], ys: Array[T]): bool                // identity
```

`Array.sum` returns `null` on an empty array rather than zero because the interpreter never knows
`T` and so cannot produce the zero of the right kind (section 4, Checking and running). Write
`Array.sum(xs) ?? 0`, or `?? 0.0` for floats. `Array.min` and `Array.max` return `null` on an empty
array for the same reason. `minBy` and `maxBy` scan from the left and replace the element they hold
only when a key is strictly less, or greater, than its key by `<`, so of equal keys the first wins
and a `NaN` key never replaces one. `Array.chunk([1, 2, 3, 4, 5], 2)` is `[[1, 2], [3, 4], [5]]`,
and `Array.chunk([], 2)` is `[]`.

A function with a callback calls it once per element, from the first element to the last, except
that `find`, `findIndex`, `some`, and `every` stop at the first element that decides the result, and
`findLast` and `findLastIndex` go from the last element back and stop at the first that `f` accepts.
`sortWith` calls `cmp` as often as sorting needs, in no promised order; when `cmp` is not a
consistent order, the result holds the elements of `xs` in some order.

### Map

`Map[K, V]` is a hash map keyed by `==` that keeps insertion order (section 4). A function that
builds a map from another keeps the order of its source, and `Map.merge` appends the keys of `n`
that `m` lacks. `m[k]` reads `V | null`; `m[k] = v` inserts or replaces. When `V` itself includes
`null`, `Map.has` is the only way to tell a missing key from a stored `null`. Functions that take a
predicate or a mapper receive each `Entry[K, V]`; `map` and `filter` call `f` once per entry, in
insertion order. Each `Entry` that `entries` returns, a `for` loop visits, or `map` and `filter`
pass to `f` is a new record, so assigning to its fields does not change the map.

```
Map.size[K, V](m: Map[K, V]): int
Map.isEmpty[K, V](m: Map[K, V]): bool
Map.has[K, V](m: Map[K, V], k: K): bool
Map.get[K, V](m: Map[K, V], k: K): V | null
Map.set[K, V](m: Map[K, V], k: K, v: V): void                  // mutates; same as m[k] = v
Map.remove[K, V](m: Map[K, V], k: K): V | null                 // mutates; the removed value
Map.keys[K, V](m: Map[K, V]): Array[K]                         // insertion order, as are values and entries
Map.values[K, V](m: Map[K, V]): Array[V]
Map.entries[K, V](m: Map[K, V]): Array[Entry[K, V]]            // new Entry records
Map.fromEntries[K, V](entries: Array[Entry[K, V]]): Map[K, V]  // later entries win
Map.map[K, V, W](m: Map[K, V], f: func(Entry[K, V]): W): Map[K, W]
Map.filter[K, V](m: Map[K, V], f: func(Entry[K, V]): bool): Map[K, V]
Map.merge[K, V](m: Map[K, V], n: Map[K, V]): Map[K, V]         // entries of n win
Map.same[K, V](m: Map[K, V], n: Map[K, V]): bool               // identity
```

### Set

`Set[T]` is a hash set keyed by `==` that keeps insertion order (section 4). Adding a member that is
already there changes nothing, so it keeps its position; a member removed and added again goes to
the end. A function that builds a set from others keeps the order of its first argument. There is no
literal and no `Set.new`: the empty set is `Set.of([])`, whose element type comes from the expected
type, as for `[]`.

```
Set.of[T](xs: Array[T]): Set[T]                                // the first of each == value, in order
Set.size[T](s: Set[T]): int
Set.isEmpty[T](s: Set[T]): bool
Set.has[T](s: Set[T], x: T): bool
Set.add[T](s: Set[T], x: T): bool                              // mutates; true when x was not a member
Set.remove[T](s: Set[T], x: T): bool                           // mutates; true when x was a member
Set.values[T](s: Set[T]): Array[T]                             // insertion order
Set.union[T](a: Set[T], b: Set[T]): Set[T]                     // the members of a, then those of b that a lacks
Set.intersect[T](a: Set[T], b: Set[T]): Set[T]                 // the members of a that b has
Set.difference[T](a: Set[T], b: Set[T]): Set[T]                // the members of a that b lacks
Set.isSubset[T](a: Set[T], b: Set[T]): bool                    // every member of a is a member of b
Set.same[T](a: Set[T], b: Set[T]): bool                        // identity
```

`Set.add` of a value `==` to a member keeps the member the set has, as a map keeps its key.
`Set.add` and `Set.remove` say whether they changed the set, so a loop that keeps the first of each
value needs no separate test:

```ant
var seen: Set[string] = Set.of([])
for line in lines {
  if Set.add(seen, line) { println(line) }
}
```

### String

A `string` is immutable and stored as UTF-8. There is no `s[i]`: indexing by code point is linear,
so a loop over indices would be quadratic, and indexing by byte would be a trap. Lengths, indices,
and slices count code points, `for` iterates them (section 5), `String.chars` gives them as an array
to index, `String.toCodePoints` gives them as integers, and `String.toBytes` gives the bytes. There
is no character type: a character is a string of one code point. What a reader sees as one character
can be several code points, such as an `e` followed by a combining accent, or a family emoji joined
from three people; `String.graphemes` splits text into those units, and `String.normalize` brings
the two spellings of `é` to one.

Every string holds only scalar values. Text that reaches a program as a `string` from outside it, a
file, standard input, a network peer, an argument, the environment, or a child process, is decoded
as UTF-8 with each maximal subpart of an ill-formed sequence replaced by U+FFFD, as Unicode
recommends and the WHATWG Encoding standard does: the bytes `FF FE` become two U+FFFD, and `E2 82`,
a euro sign cut short, one. A byte order mark at the start is kept, as U+FEFF, as in the WHATWG
"UTF-8 decode without BOM"; `String.trimPrefix(s, "\u{FEFF}")` removes it. A program that must keep
the bytes as they were reads them as `Bytes`, which a file, a handle, an HTTP body, and a child's
output also give, and `String.fromBytes` tells it whether they are text. What the host gives only as
text has no such form: `Os.args`, `Os.env`, `Os.environ`, and the names `File.list` and `File.walk`
return. A file name that is not UTF-8, which some file systems allow, comes back with U+FFFD in it,
and a path built from that name does not reach the file. Two names that differ only in such bytes
become one, so `Os.environ` then holds one of the two variables.

```
type Cut = { before: string, after: string }                   // the two sides of String.cut

String.length(s: string): int
String.isEmpty(s: string): bool                                // true for "" only
String.slice(s: string, from: int, to: int): string            // panics as Array.slice does
String.concat(parts: Array[string]): string                    // the parts in order, nothing between; "" for []
String.split(s: string, sep: string): Array[string]            // the pieces around each sep, empty ones kept; [""] for ""; panics if sep is empty
String.join(parts: Array[string], sep: string): string         // sep between each two parts; "" for []
String.repeat(s: string, n: int): string                       // panics if n < 0, or n or the result's length in bytes is above 2^31 − 1
String.trim(s: string): string                                 // the code points String.isSpace accepts, at both ends
String.trimStart(s: string): string                            // at the start only
String.trimEnd(s: string): string                              // at the end only
String.trimPrefix(s: string, prefix: string): string           // prefix removed once, when present
String.trimSuffix(s: string, suffix: string): string           // suffix removed once, when present
String.padStart(s: string, width: int, pad: string = " "): string   // pad repeated on the left up to width code points; panics if pad is empty, or width or the result's length in bytes is above 2^31 − 1
String.padEnd(s: string, width: int, pad: string = " "): string     // on the right; panics as padStart does
String.contains(s: string, t: string): bool                    // true when t occurs in s
String.startsWith(s: string, t: string): bool                  // true when s begins with t
String.endsWith(s: string, t: string): bool                    // true when s ends with t
String.indexOf(s: string, t: string): int | null               // first code point index
String.lastIndexOf(s: string, t: string): int | null           // last code point index
String.count(s: string, t: string): int                        // non-overlapping occurrences; panics if t is empty
String.replace(s: string, old: string, new: string): string    // every occurrence, from the left; panics if old is empty or the result's length in bytes is above 2^31 − 1
String.replaceFirst(s: string, old: string, new: string): string   // the first occurrence only; panics if old is empty
String.cut(s: string, sep: string): String.Cut | null          // around the first sep; null when absent; panics if sep is empty
String.fields(s: string): Array[string]                        // the runs between code points String.isSpace accepts; [] when none
String.lines(s: string): Array[string]                         // split at \n, a \r before it dropped; no empty final line
String.toUpper(s: string): string                              // the full mappings, so "straße" gives "STRASSE"
String.toLower(s: string): string                              // likewise
String.foldCase(s: string): string                             // the full case folding: a key in which case does not matter
String.equalFold(a: string, b: string): bool                   // String.foldCase(a) == String.foldCase(b)
String.normalize(s: string, form: string): string              // form is "NFC", "NFD", "NFKC", or "NFKD"; panics on another
String.isDigit(s: string): bool                                // every code point is a decimal digit, Nd; false on ""
String.isLetter(s: string): bool                               // every code point is a letter, L; false on ""
String.isNumber(s: string): bool                               // every code point is a number, N: Nd, Nl such as Ⅻ, or No such as ½; false on ""
String.isSpace(s: string): bool                                // every code point is white space, the White_Space property; false on ""
String.isUpper(s: string): bool                                // every code point is an upper-case letter, Lu; false on ""
String.isLower(s: string): bool                                // every code point is a lower-case letter, Ll; false on ""
String.isPunct(s: string): bool                                // every code point is punctuation, P; false on ""
String.isSymbol(s: string): bool                               // every code point is a symbol, S; false on ""
String.isMark(s: string): bool                                 // every code point is a mark, M, such as a combining accent; false on ""
String.isControl(s: string): bool                              // every code point is a control character, Cc; false on ""
String.isGraphic(s: string): bool                              // every code point is in L, M, N, P, S, or Zs; false on ""
String.isPrint(s: string): bool                                // every code point is in L, M, N, P, or S, or is the space U+0020; false on ""
String.category(c: string): string                             // the two-letter general category of c, such as "Lu"; "Cn" when unassigned; panics unless c is one code point
String.inScript(c: string, script: string): bool               // whether c has the Script property script; panics unless c is one code point, or if script names no script
String.chars(s: string): Array[string]                         // one code point each
String.graphemes(s: string): Array[string]                     // one extended grapheme cluster of Unicode's UAX #29 each
String.toBytes(s: string): Bytes                               // UTF-8, in new Bytes
String.fromBytes(bytes: Bytes): string | null                  // null on invalid UTF-8; validates a copy, so a racing write cannot make the string invalid
String.fromBytesLossy(bytes: Bytes): string                    // each maximal subpart of an ill-formed sequence as U+FFFD, as outside text is
String.codePoint(c: string): int                               // the scalar value of c; panics unless c is one code point
String.fromCodePoint(n: int): string | null                    // the string of the one code point n; null when n is not a scalar value
String.toCodePoints(s: string): Array[int]                     // one scalar value per code point
String.fromCodePoints(points: Array[int]): string | null       // null when a value is not a scalar value
String.toInt(s: string, base: int = 10): int | null            // digits of base, optional sign, no prefix; null otherwise; panics if base is outside 2 ..= 36
String.toUint(s: string, base: int = 10): uint64 | null       // digits of base, no sign, no prefix; null otherwise; panics if base is outside 2 ..= 36
String.toFloat(s: string): float64 | null                     // a decimal number, or NaN or an infinity, below; null otherwise
String.fromInt[T: Integer](x: T, base: int = 10): string       // digits 0 to 9 then a to z, - in front when negative, no prefix; panics if base is outside 2 ..= 36
String.fromFloat(x: float64, digits: int): string              // fixed point with digits decimals, rounded half to even; panics if digits < 0 or is above 2^31 − 1
String.from[T](value: T): string
String.unicodeVersion: string                                  // the version of the Unicode tables, such as "17.0.0"
```

The padding of `padStart` and `padEnd` is `pad` repeated and cut to the code points `s` lacks, so
`String.padStart("7", 4, "ab")` is `"aba7"`, and a string already at or beyond `width` comes back
unchanged. The limit of 2^31 − 1 bytes guards the functions whose result can be many times the size
of their arguments, `repeat`, `padStart`, `padEnd`, and `replace`, so a wrong count fails at once
instead of exhausting memory; `concat`, `join`, `replaceFirst`, and `+` add up strings that already
exist and are bounded by memory alone. `String.lines` splits the text `File.read` gives at every
`\n`, drops a `\r` just before one, and omits the piece after the last `\n` when it is empty:
`"a\r\nb\n"` gives `["a", "b"]`, `"\n"` gives `[""]`, and `""` gives `[]`.
`String.cut("k=v=w", "=")` is `String.Cut{ before: "k", after: "v=w" }`. The class tests take a
string because Ant has no character type: `for c in s` yields one-code-point strings, so
`String.isDigit(c)` tests a character, and `String.isDigit(s)` tests that a whole field is digits.
Each names the Unicode general categories or property it follows. A decimal digit is one in any
script, `٣` among them, while `toInt` reads only `0` to `9` and the letters of a base above ten, `a`
to `z`, which it accepts in either case; so `String.isDigit("٣")` is `true` and `String.toInt("٣")`
is `null`. A number that does not fit an `int` is `null` too. `toUint` reads the same digits with no
sign, as Go's `strconv.ParseUint` does, and gives the whole `uint64` range, up to `Math.maxUint64`;
a narrower kind is reached by converting the result, as in `Math.toInt` or `Reflect.makeScalar`.
`toFloat` reads ASCII decimal digits with an optional sign, an optional fraction after `.`, and an
optional exponent after `e` or `E` with its own optional sign, so `-1.5`, `.5`, `5.`, and `1e+3` are
numbers; it rounds to the nearest `float64` and keeps the sign, so a tiny value is `0.0`, or `-0.0`
with a `-`, and `"-0"` is `-0.0`. As Go's `strconv.ParseFloat` does, it also reads `NaN`, and `Inf`
or `Infinity` with an optional sign, in any case, so every float that `String.from` writes reads
back. It returns `null` on a value beyond the range of `float64` and on anything else: white space,
`_`, and a prefix such as `0x`. `fromInt` writes an unsigned value as the number it is, so the
largest `uint64` is `18446744073709551615`. `fromFloat` rounds the binary value of `x`, not the
decimal it was written as: the `float64` nearest `1.005` is a little below it, so
`String.fromFloat(1.005, 2)` is `"1.00"`. A result that is zero has no sign, so
`String.fromFloat(-0.001, 2)` is `"0.00"`. `fromFloat` of `NaN` or an infinity renders as
`String.from` does. `${String.fromFloat(total, 2)}` and
`String.padStart(String.fromInt(n, 16), 8, "0")` are the fixed-point and zero-padded forms a format
string would give; there is no format string.

`contains`, `startsWith`, `endsWith`, `indexOf`, `lastIndexOf`, `count`, `replace`, `replaceFirst`,
`cut`, `split`, `trimPrefix`, and `trimSuffix` match `t` code point by code point, as `==` compares,
with no case folding or normalization. `count`, `replace`, and `split` take the occurrences of `t`
from the left, each starting after the end of the one before, so they never overlap:
`String.replace("aaa", "aa", "X")` is `"Xa"`. `lastIndexOf` gives the start of the rightmost
occurrence, which may overlap another: `String.lastIndexOf("aaa", "aa")` is `1`. The empty string
occurs at every index, so `contains`, `startsWith`, and `endsWith` are `true` for it, `indexOf`
gives `0`, `lastIndexOf` gives the length of `s`, and `trimPrefix` and `trimSuffix` return `s`; the
functions that count, replace, or cut at each occurrence panic on it instead.

`category`, `inScript`, and `codePoint` ask about one character, so they panic on any other string.
A script is named as in Unicode's `Scripts.txt`, in full: `"Latin"`, `"Han"`, `"Cyrillic"`,
`"Common"`, `"Old_Italic"`, and `"Unknown"`, the script of every code point no other script holds,
the unassigned among them. A name the tables do not know panics, so a typo such as `"latin"` or a
short code such as `"Latn"` is caught where it is written; so does a script that a later Unicode
version adds, until the implementation moves to that version. The test reads the Script property,
not Script_Extensions, so a character that several scripts share has one script: the Japanese
long-vowel mark `ー` is in `Common`, as most digits and punctuation are, a combining accent such as
U+0301 is in `Inherited`, and the Arabic-Indic digits are in `Arabic`, though Thaana uses them too.
A test for letters of a foreign script therefore runs per character:

```ant
func mixesScripts(host: string): bool {
  var latin = false
  var cyrillic = false
  for c in host {
    if String.inScript(c, "Latin") { latin = true }
    if String.inScript(c, "Cyrillic") { cyrillic = true }
  }
  latin && cyrillic                     // true for "pаypal.com", whose second letter is Cyrillic
}
```

`toUpper` and `toLower` apply Unicode's full case mappings that hold in every language, so a string
can change length: `String.toUpper("ß")` is `"SS"`. The mappings depend on context, as the Greek
sigma does at the end of a word, so a string is mapped whole, not one character at a time:
`String.toLower("ΣΟΦΟΣ")` is `"σοφος"`, while mapping each character gives `"σοφοσ"`. The rules for
Turkish and Lithuanian, which depend on the language, are not applied, so `String.toLower("İ")` is
`"i\u{307}"`, an `i` and a combining dot. `foldCase` maps every case variant of a string to one
form, so it is the key for grouping or deduplicating text without regard to case:
`String.foldCase("Straße")` and `String.foldCase("STRASSE")` are both `"strasse"`. It uses the
default folding, without the Turkic entries, so `String.foldCase("İ")` is `"i\u{307}"` and `ı` folds
only to itself. Neither it nor `==` normalizes: `"\u{E9}" == "e\u{301}"` is `false`, and text that
can arrive in either spelling is compared or keyed after `String.normalize(s, "NFC")`. `normalize`
takes the four forms of Unicode's UAX #15. `NFD` splits an accent from its letter, so dropping the
code points that `isMark` accepts strips accents; `NFKD` also replaces compatibility characters,
such as `ﬁ` with `fi`.

Code point indices can cut through what a reader sees as one character. `String.slice` can end
inside an emoji, and reversing `String.chars` moves an accent onto another letter and turns the flag
🇨🇭 into two loose letter symbols. `String.graphemes("👨‍👩‍👧e\u{301}")` is the two strings `"👨‍👩‍👧"` and
`"e\u{301}"`, so text cut, reversed, or counted for display goes through `graphemes`. Grapheme
splitting, normalization, case mapping and folding, the class tests, and the rendering of
`String.from` follow the Unicode version `String.unicodeVersion` names. A code point that a later
version assigns is unassigned, `"Cn"`, until the implementation moves to that version, and
`String.from` writes it as an escape inside quotes until then.

`String.from` renders any value. The four print functions and string interpolation use it, so this
is the format a program's output has. It is the only function the language calls implicitly, and
only inside `${...}` of a string and on a number in an HTML expression (section 5).

- Integers render in decimal. Floats render as the shortest decimal that reads back, at the value's
  own precision, to the same value, with `.0` added when integral, so `float32(0.1)` renders as
  `0.1`: `1.5`, `100.0`, `0.001`. A nonzero magnitude at or above `1e21` or below `1e-6` takes the
  exponent form of JavaScript, `1e+21` and `1.5e-7`, with no `.0`. `-0.0` keeps its sign and renders
  as `-0.0`, where JavaScript writes `0`. The non-finite values render as `NaN`, `Infinity`, and
  `-Infinity`.
- A string renders as itself at the top level and quoted with escapes inside a container. Inside the
  quotes, `"` and `\` are escaped, a `$` before `{` is written `\$`, `\n`, `\t`, and `\r` are
  written so, and every other code point that `String.isPrint` rejects, such as a control character,
  a non-breaking space, a zero-width joiner, or a bidirectional override, is written `\u{...}` in
  lower-case hexadecimal without leading zeros, as `\u{7f}`. So is a code point that would join the
  character before it into one grapheme cluster (UAX #29), such as a combining mark or an emoji
  modifier, when it comes right after the opening quote or an escape:
  `String.from(["\u{301}", "\n\u{301}"])` is `["\u{301}", "\n\u{301}"]`. The rendering reads back as
  a literal, and shows the code points an emoji is joined from: `String.from(["👨‍👩‍👧"])` is
  `["👨\u{200d}👩\u{200d}👧"]`. A combining mark after a base is written as itself, so `"e\u{301}"`
  and `"\u{e9}"` look the same, and `String.toCodePoints` tells them apart. `bool`, `null`, and
  `void` render as their literals.
- Arrays render as `[1, 2]`, maps as `Map{ "a": 1 }` with string keys always quoted, sets as the
  call that builds them, `Set.of([1, 2])`, and records as `Point{ x: 1.0, y: 2.0 }` with the name of
  their tag and the fields in declaration order. Entries are separated by `, `. An empty array, map,
  set, or record renders as `[]`, `Map{}`, `Set.of([])`, or `Empty{}`, with nothing inside the
  brackets.
- A named primitive renders as its constructor call, `UserId("u-1")`.
- `Bytes` renders as `Bytes(89 50 4e 47)`, two lower-case hexadecimal digits per byte separated by
  spaces, and `Bytes()` when empty.
- `Html` renders as its markup (see Html), and an empty one as `<></>` inside a container.
- Functions render as `func`, a constructor and a tag as their type's name, sync objects,
  generators, handles, listeners, and processes as their type's name, `Mutex`, `Random`,
  `File.Handle`, `Net.Listener`, or `Cmd.Process`, and time values as `stdlib.md` says: an RFC 9557
  string, or a zone's identifier.
- A regular expression pattern renders as a literal that reads back to it, `/a\/b/i`, as the Regex
  section says.
- A value already being rendered renders as `...`, so cyclic structures terminate.

### Bytes

`Bytes` is a mutable, growable sequence of bytes, for binary data: what a file, a connection, or a
child process gives that is not text, what a digest or an encoding works on, and what a program
builds to send. It holds one byte per byte, where an `Array[byte]` holds a value per element. A
`Bytes` value refers to one collection, as an array does: assignment, arguments, results, containers
and channel sends share it, and growth and truncation show through every name for it. `len(b)` is
the number of bytes; `b[i]` reads one as a `byte` and `b[i] = x` writes one, and both panic outside
`0 ..= len(b) - 1`, as an array index does; `for x in b` follows the current length, as a loop over
an array does. `==` compares the contents, and `Bytes.same` compares identity. A `Bytes` serves as a
map key under the rule for arrays: changing it while it is a key is a program error (section 4,
Arrays, maps, and sets).

```
Bytes.new(size: int = 0): Bytes                                // size zero bytes; panics if size < 0 or above 2^31 − 1
Bytes.clone(b: Bytes): Bytes                                   // a copy
Bytes.same(a: Bytes, b: Bytes): bool                           // identity
Bytes.length(b: Bytes): int
Bytes.push(b: Bytes, x: byte): void                            // mutates
Bytes.extend(b: Bytes, src: Bytes): void                       // mutates; src's bytes as they were at the call
Bytes.pop(b: Bytes): byte | null                               // mutates; removes and returns the last byte; null when empty
Bytes.truncate(b: Bytes, n: int): void                         // mutates; keeps the first n bytes; panics if n is outside 0 ..= length
Bytes.fill(b: Bytes, x: byte, from: int = 0, to: int | null = null): void   // mutates; to: the length when null; panics as Array.slice does, before writing
Bytes.copy(dst: Bytes, at: int, src: Bytes, from: int = 0, to: int | null = null): void   // mutates dst; to: src's length when null; panics if a range does not fit, before writing
Bytes.slice(b: Bytes, from: int, to: int): Bytes               // a copy; panics as Array.slice does
Bytes.concat(parts: Array[Bytes]): Bytes                       // in new Bytes, even of one part
Bytes.indexOf(b: Bytes, sub: Bytes, from: int = 0): int | null   // the first index of sub at or after from; from for an empty sub; panics if from is outside 0 ..= length
Bytes.startsWith(b: Bytes, prefix: Bytes, at: int = 0): bool   // whether prefix is there at at; panics if at is outside 0 ..= length
Bytes.endsWith(b: Bytes, suffix: Bytes): bool
Bytes.fromArray[T: Integer](xs: Array[T]): Bytes               // panics if an element is outside 0 ..= 255
Bytes.toArray(b: Bytes): Array[byte]
```

There is no literal and no capacity. Bytes come from I/O, from `String.toBytes`, from
`Encoding.fromHex` and `Encoding.fromBase64`, from `Bytes.new`, and from `Bytes.fromArray`, which
takes integers of any kind so that a constant is written with plain literals:
`Bytes.fromArray([0x89, 0x50, 0x4e, 0x47])` begins every PNG file. A string escape does not write a
byte: `String.toBytes("\u{89}")` is U+0089 in UTF-8, the two bytes `c2 89`. A collection grows by
amortized doubling, bounded by memory as an array is; a program that knows the size asks for it with
`Bytes.new(n)` and assigns by index.

`extend` appends `src` as it was at the call, so `b.extend(b)` doubles `b`. `truncate(0)` empties a
collection for reuse, and the bytes it drops are never visible again, since growth writes each byte
it makes visible. `copy` overwrites `to − from` bytes of `dst` from `at` and never grows it; before
writing anything, it panics unless `from` and `to` are a range of `src` as for `Array.slice`,
`0 <= at <= len(dst)`, and `to − from <= len(dst) − at`. It works as if the source range were read
before any byte is written, so `b.copy(1, b, 0, 3)` shifts three bytes right by one.

The offsets of `indexOf` and `startsWith`, with `Bytes.read` below and `copy`, let a parser walk its
input without slicing: it finds the next delimiter from where it stands, checks a magic number in
place, and reads integers where they lie. `slice` copies, so a parser that slices off the rest of
its input again and again does quadratic work.

**Numbers.** Fixed-size integers and floats are read and written by type value (section 4, Types as
values), in an order every call states:

```
type Bytes.Order = Bytes.BigEndian | Bytes.LittleEndian   // empty records, as the modes of Time

Bytes.read[T: Number](b: Bytes, t: Reflect.Type[T], at: int, order: Bytes.Order): T   // panics if at or at + size is outside 0 ..= length
Bytes.write[T: Number](b: Bytes, t: Reflect.Type[T], at: int, x: T, order: Bytes.Order): void   // mutates; panics as read does
Bytes.append[T: Number](b: Bytes, t: Reflect.Type[T], x: T, order: Bytes.Order): void           // mutates
Bytes.sizeOf[T: Number](t: Reflect.Type[T]): int               // 1, 2, 4, or 8
```

`read` takes `Bytes.sizeOf(t)` bytes from `at` and panics unless `at` and `at + size` are within
`0 ..= len(b)`; `write` overwrites them, panics the same way, and never grows `b`; `append` adds
them at the end. Integers are two's complement, and a float is its IEEE 754 bits; whether a NaN
keeps its payload is not specified. `T` is solved from the type value, and since `Number` is a union
it must be one member of it (section 4, Generics), so `type(uint16 | uint32)` and `type(Number)` are
compile errors, and in an unchecked program a type value that is not one number type panics. The
type value comes before the value, so it fixes the width and `x` is checked against it:
`b.append(type(uint32), len(p), order)` is a compile error, since `len` gives an `int`. A one-byte
type takes the order and ignores it.

```ant
let order = Bytes.LittleEndian{}
let width = b.read(type(uint32), 16, order)              // a uint32
b.write(type(uint16), 4, uint16(port), order)
b.append(type(float64), 1.5, Bytes.BigEndian{})
```

**Ownership.** Every library function that returns `Bytes`, a read, a digest, a decoding, or a field
of a record it returns, returns a new collection that nothing else holds, so the caller may write
into it. Every library function that takes `Bytes` only reads it, and is done with it when it
returns; where the runtime would go on reading after the call, as an HTTP client sending a body or a
server sending a reply, it copies the bytes first. A write from another goroutine during such a call
is a data race (section 9). This is Go's `io.Writer` contract, and it leaves the sharing of
assignment and channel sends as it is: a program that sends `Bytes` and goes on writing sends
`b.clone()`.

Strings stay immutable and valid Unicode, so they share no memory with `Bytes`: `String.toBytes`
copies, and `String.fromBytes` and `fromBytesLossy` copy and decode the copy.

`Bytes` renders as `Bytes(89 50 4e 47)`. `Json.stringify` panics on it, since JSON has no form for
bytes and its reader would have to know which encoding to undo; a program writes
`Encoding.toBase64(b)` or `Encoding.toHex(b)` into the JSON instead.

### Html

`Html` is the value of an HTML expression (section 5): an immutable list of nodes, each an element,
a text node, or a raw node of trusted markup. The list is kept in one normal form, so that two
values built differently but meaning the same are equal: fragments are spliced in, `void` leaves
nothing, adjacent text nodes are joined, and an empty text node or raw node is dropped.
`<p>{"a"}{"b"}</p>` and `<p>ab</p>` are one value. `==` compares the nodes, so `Html` serves as a
map key, and a test compares a component's output against an HTML expression:
`assert(badge(3) == <b>3</b>)`.

```
type Html.Node = Html.Element | Html.Text | Html.Raw
type Html.Element = { name: string, attributes: Array[Html.Attribute], children: Html }
type Html.Attribute = { name: string, value: string }
type Html.Text = { text: string }
type Html.Raw = { markup: string }
type Html.Attributes = Map[string, string | bool | null]     // what an attribute spread takes

Html.unsafe(s: string): Html              // s as markup, unescaped
Html.nodes(h: Html): Array[Html.Node]     // the top-level nodes, in order
```

`Html.unsafe(s)` returns a raw node holding `s`, which the renderer writes unescaped;
`Html.unsafe("")` is the empty `Html`. It is the one way to make markup from a string, so a search
for `Html.unsafe` finds every place a string becomes markup. Its use is markup a program trusts: the
output of a sanitizer or a Markdown renderer, or an SVG file shipped with the program. A raw node is
opaque: `Html.unsafe("<b>x</b>")` renders as `<b>x</b>` does but is not `==` to it. `Html` has no
constructor and no literal besides the HTML expression.

`Html.nodes` reads a value one level at a time: an element's `children` is an `Html`, read with
`Html.nodes` again. Names are as written, attributes in their final order, a boolean attribute that
is on with the empty value, and text decoded. The records are copies. No function builds `Html` from
records: `Html.Element{ name: "script", ... }` is a record, not markup. `Html.Node` is a closed
union, and a node kind added later will break exhaustive tests over it, on purpose.

`String.from(h)` renders the markup, so `println(page)` prints it and a string embeds it:
`"<!doctype html>${page}"` is a response body. An element renders as its start tag, its children,
and its end tag, none for a void element. Attributes are written in order, each after one space, a
value in double quotes and an empty value as the bare name. In a text node and an attribute value,
`&`, `<`, `>`, `"`, and `'` are written `&amp;`, `&lt;`, `&gt;`, `&quot;`, and `&#39;`. A raw node
and the text of `<script>` and `<style>` are written as they are, which is safe because the parser
allows those only literal text, except that `<style>` inside `<svg>` or `<math>` is escaped as text
is. When the text of a `<pre>` or `<textarea>` starts with a line break, one more is written after
the start tag, which the browser drops. An empty `Html` renders as the empty string, and as `<></>`
inside a container. The same tree gives the same bytes in every implementation.

`len`, indexing, and `for` do not take `Html`, and `Json.stringify` panics on it (`stdlib.md`).

### Regex

Regular expressions. A pattern in the source is a literal, `/.../flags` (section 2); a pattern from
data goes through `Regex.compile`, which returns a `Result`. Both build a `Regex.Pattern`, which is
opaque, immutable, and compared by value, so it serves as a map key. The syntax is RE2: Perl's
classes, repetition, alternation, and groups, including the named `(?<name>...)` and the flag groups
`(?i)`, `(?m)`, and `(?s)`, without lookahead, lookbehind, or backreferences, so that a match takes
time linear in the input. `\d`, `\w`, `\s`, and `\b` are ASCII; the Unicode classes are `\pL` and
`\p{Greek}`. Of the matches that start at the leftmost position, the one taken is the one a
backtracking matcher finds first, as in Perl and JavaScript: alternatives are tried left to right,
greedy repetition prefers more and lazy repetition fewer, so `Regex.find(/a|ab/, "ab")` matches `a`.

```
type Pattern                                                   // a compiled expression, from a literal or Regex.compile
type Match = { text: string, start: int, end: int, groups: Array[string | null], named: Map[string, string | null] }

Regex.compile(source: string, flags: string = ""): Result[Regex.Pattern, Error]   // Err on bad syntax or flags
Regex.test(p: Regex.Pattern, s: string): bool
Regex.find(p: Regex.Pattern, s: string): Regex.Match | null    // the leftmost match
Regex.findAll(p: Regex.Pattern, s: string): Array[Regex.Match] // every match, left to right, without overlap
Regex.replace(p: Regex.Pattern, s: string, replacement: string): string   // every match; $1 and ${name} expand
Regex.replaceFirst(p: Regex.Pattern, s: string, replacement: string): string   // the first match only, likewise
Regex.replaceWith(p: Regex.Pattern, s: string, f: func(Regex.Match): string): string   // every match, by f
Regex.split(p: Regex.Pattern, s: string): Array[string]        // the pieces between the matches
Regex.escape(s: string): string                                // s with every metacharacter escaped, to match it literally
Regex.source(p: Regex.Pattern): string                         // the normalized source
Regex.flags(p: Regex.Pattern): string                          // "", or some of i, m, s in that order
```

A pattern is its source and its flags. `Regex.compile` takes the flags as a string of the same
letters a literal takes, in any order, and is `Err` on any other letter or a repeated one. The
source is normalized: a `\/` loses its backslash, since RE2 reads `\/` and `/` alike, a line break
becomes `\n` or `\r` and an empty source becomes `(?:)`, which RE2 reads the same, and the flags are
sorted. The text of a `\Q...\E` span, which RE2 takes as itself, is kept as written, line breaks and
`\/` included; a span left open at the end gets its `\E`, and a span closed and reopened around a
single `/` or line break, written as itself or escaped, as in `\Qa\E\/\Qb\E`, becomes one span
holding that character, `\Qa/b\E`. Two patterns are `==` when their normalized sources and flags
are, so `/a/i == /a/i`, `/a/si == /a/is`, `Regex.compile("a+", "i") == Ok{ value: /a+/i }`,
`Regex.compile("a/b") == Ok{ value: /a\/b/ }`, `Regex.compile("a\nb") == Ok{ value: /a\nb/ }` and
`Regex.compile("") == Ok{ value: /(?:)/ }` all hold, and `Regex.source(/a\/b/)` is `"a/b"`. A
pattern renders as a literal that reads back to it: every `/` of the normalized source written `\/`
and every line break `\n` or `\r`, so `/(?:)/` for the empty pattern, as JavaScript renders it;
inside a `\Q...\E` span the span is closed and reopened around each, as `\E\/\Q`, `\E\n\Q`, or
`\E\r\Q`. `Json.stringify` writes that rendering as a JSON string, `Json.parse` gives it back as a
string, and `Json.decode` at `Regex.Pattern` gives back the pattern.

A `Match` is one match of the whole pattern: `text` is the matched text, `start` and `end` are its
code point indices into `s`, so `String.slice(s, m.start, m.end)` is `m.text`, `groups[0]` is the
whole match and `groups[n]` the `n`th group, `null` when the group took no part, and `named` has an
entry for each named group, in the pattern's order, `null` likewise. Capturing groups are numbered
by their opening parentheses from the left, nested and named groups included, so in `/((a)(b))(c)/`
group 1 is `ab` and group 4 is `c`. `findAll` takes successive matches from the left without
overlap, and skips an empty match that abuts the match before it. `replace`, `replaceWith`, and
`split` work on the matches `findAll` returns, and `replaceFirst` on the first of them, so
`Regex.replace(/a*/, "baaab", "-")` is `"-b-b-"`. `split` returns the pieces of `s` between the
matches, so a pattern that never matches gives `[s]`; with an empty `s` it gives `[""]`, whatever
the pattern. An empty match at the start or at the end of `s` adds no empty piece, as JavaScript's
`split` has it, so `Regex.split(/a*/, "baaab")` is `["b", "b"]`.

The `i` flag folds case one code point at a time, as RE2 does, so `/k/i` matches the Kelvin sign
`K`, but `/straße/i` does not match `"STRASSE"`, which `String.equalFold` accepts. Text compared
without regard to case is compared through `String.foldCase`.

In `replacement`, `$n` and `${n}` expand to group `n`, `${name}` to a named group, `$$` to one `$`,
and a group that took no part to `""`. A `$` that starts none of these, such as one at the end, one
before a character that cannot start a name, or a `${` with no name or no `}`, stays as written, as
in Go. A name after `$` is taken as long as it can be: `$1x` is `${1x}`, which is no group and so
expands to `""`; write `${1}x`. In a string `"$1"` needs no escape, but `${` interpolates: write
`"\${1}x"` or the raw string `` `${1}x` ``. `replaceWith` calls `f` with each `Match` in order and
puts its result in the match's place, as written, with no expansion.

`Regex.escape` puts a `\` before each of `\.+*?()|[]{}^$`, so the result matches `s` literally as a
pattern or part of one outside a character class; inside `[...]`, `-` keeps its meaning.

`Regex` is a namespace and not a type, like `Time` (section 10, Namespaces), so the annotation is
`Regex.Pattern`. `p is Regex.Pattern` tests a value for the kind, as `t is Time.Instant` does
(section 5).

### Iter

Lazy sequences (section 5, Loops). Every function here returns a new `Seq` without running the
source; `Iter.toArray` and `for` run it. A sequence may be run more than once if its source allows.
The `yield` an `Iter` function passes to its source behaves as the one `for` passes (section 12): it
panics when called on a goroutine other than the one running the source, after it returned `false`,
or after the source returned, and after a call on another goroutine the `Iter` function panics at
the next call or once the source returns.

```
Iter.range(from: int, to: int): Seq[int]                       // from inclusive, to exclusive; empty when to <= from
Iter.fromArray[T](xs: Array[T]): Seq[T]
Iter.map[T, U](s: Seq[T], f: func(T): U): Seq[U]
Iter.filter[T](s: Seq[T], f: func(T): bool): Seq[T]
Iter.take[T](s: Seq[T], n: int): Seq[T]                        // panics if n < 0, when called
Iter.toArray[T](s: Seq[T]): Array[T]
```

`map` and `filter` keep the order of `s` and call `f` once per element they take from `s`, as the
result runs, and again on each run. `take` stops `s` as soon as it has yielded `n` elements, and
does not run `s` when `n` is 0, so `Iter.range(0, 1000000) | Iter.map(f) | Iter.take(5)` calls `f`
five times.

### Math and Bits

```
Math.abs[T: Number](x: T): T                                   // panics on the most negative integer, whose absolute value does not fit
Math.min[T: Ordered](a: T, b: T): T                            // NaN when either is NaN; -0.0 below 0.0
Math.max[T: Ordered](a: T, b: T): T                            // NaN when either is NaN; -0.0 below 0.0
Math.pow(x: float64, y: float64): float64
Math.sqrt(x: float64): float64
Math.floor(x: float64): float64
Math.ceil(x: float64): float64
Math.round(x: float64): float64                                // half away from zero
Math.trunc(x: float64): float64                                // toward zero; int(Math.trunc(x)) is the explicit truncating conversion
Math.toInt(x: float64): int | null                             // int(x) without the panic: null on a fraction, out of range, NaN, or an infinity
Math.log(x: float64): float64                                  // natural logarithm
Math.log2(x: float64): float64
Math.log10(x: float64): float64
Math.exp(x: float64): float64                                  // e to the power x
Math.sin(x: float64): float64                                  // radians, as are the five below
Math.cos(x: float64): float64
Math.tan(x: float64): float64
Math.asin(x: float64): float64
Math.acos(x: float64): float64
Math.atan(x: float64): float64
Math.atan2(y: float64, x: float64): float64                    // the angle of the point (x, y), in -PI ..= PI
Math.hypot(x: float64, y: float64): float64                    // the square root of x² + y², without overflow in between
Math.cbrt(x: float64): float64                                 // cube root
Math.isNaN(x: float64): bool
Math.isFinite(x: float64): bool                                // neither NaN nor an infinity
Math.clamp[T: Ordered](x: T, lo: T, hi: T): T                  // x held within lo ..= hi; panics if lo > hi or a bound is NaN
Math.random(): float64                                         // uniform in [0, 1); the sequence cannot be seeded, which Random is
Math.randomInt(from: int, to: int): int                        // uniform, from inclusive, to exclusive; the same sequence; panics if to <= from
Math.PI: float64
Math.E: float64
Math.NaN: float64
Math.Infinity: float64                                         // positive; -Math.Infinity is the other
Math.maxFloat64: float64                                       // the largest finite float64
Math.minInt: int                                               // -2^63; not writable as a literal
Math.maxInt: int
Math.maxUint64: uint64                                         // 2^64 − 1; not writable as a literal

Bits.and[T: Integer](a: T, b: T): T                            // of the two's complement bits, as are or, xor, and not: Bits.or(-8, 3) is -5
Bits.or[T: Integer](a: T, b: T): T
Bits.xor[T: Integer](a: T, b: T): T
Bits.not[T: Integer](a: T): T
Bits.shiftLeft[T: Integer](a: T, n: int): T                    // drops the bits shifted out, into the sign bit too, never overflows; panics if n < 0 or n >= width
Bits.shiftRight[T: Integer](a: T, n: int): T                   // arithmetic for signed, logical for unsigned; panics as shiftLeft does
Bits.rotateLeft[T: Integer](a: T, n: int): T                   // by n mod the width, so n may exceed it; panics if n < 0
Bits.rotateRight[T: Integer](a: T, n: int): T                  // panics if n < 0
Bits.popCount[T: Integer](a: T): int                           // the set bits of a at its type's width, two's complement: Bits.popCount(int8(-1)) is 8
Bits.leadingZeros[T: Integer](a: T): int                       // at the type's width, of the two's complement bits; the width for 0
Bits.trailingZeros[T: Integer](a: T): int                      // likewise
Bits.wrapAdd[T: Integer](a: T, b: T): T                        // two's complement, never panics
Bits.wrapSub[T: Integer](a: T, b: T): T
Bits.wrapMul[T: Integer](a: T, b: T): T
```

The functions over `float64` follow IEEE 754 and never panic: `Math.log(0.0)` is `-Infinity`,
`Math.log(-1.0)` and `Math.sqrt(-1.0)` are `NaN`, and `Math.clamp(x, lo, hi)` with a `NaN` `x` is
`NaN`. `Math.min` and `Math.max` hold `-0.0` less than `0.0`, as `Array.min` and `Array.max` do,
though `-0.0 < 0.0` is `false`: `Math.min(0.0, -0.0)` and `Math.min(-0.0, 0.0)` are both `-0.0`, and
the two `max` calls are both `0.0`. `Math.abs` of a float clears its sign, so `Math.abs(-0.0)` is
`0.0`; `Math.clamp` compares with `<`, so `Math.clamp(-0.0, 0.0, 1.0)` is `-0.0`. As in Go, the
functions are not promised to be correctly rounded: a result may be off by one unit in the last
place, and which way can differ between platforms, so `Math.log10(1e15)` may be
`14.999999999999998`; the special values (`NaN`, the infinities, the zeros) are exact, and so is
`Math.log2` of a power of two. The rotations pair with the shifts and panic on a negative count as
they do, but a count at or beyond the width is taken modulo the width, since a rotation by the width
is the identity.

### Random

A seeded generator of pseudo-random numbers. The same seed gives the same values in the same order
on every implementation of Ant, so a simulation, a test, or a game can be run again exactly.
`Random` is a prelude type with its functions declared on it (section 6), as the sync types are: a
generator is a reference, compared by identity, and renders as `Random`. Every function but `new`
draws from the generator and so changes it, which makes two goroutines that draw from one generator
without a lock a data race, as two that push to one array are (section 9); `Random.fork` gives each
goroutine its own. `Math.random` stays the unseeded source, and neither is fit for keys or tokens,
which take `Crypto.randomBytes` (`stdlib.md`).

```
Random.new(seed: int | null = null): Random                    // without a seed, from the host's secure source
Random.int(r: Random, from: int, to: int): int                 // uniform, from inclusive, to exclusive; panics if to <= from
Random.float(r: Random): float64                               // uniform in [0, 1)
Random.bool(r: Random): bool                                   // true or false, each half the time
Random.pick[T](r: Random, xs: Array[T]): T | null              // a uniform element; null when empty, without a draw
Random.shuffle[T](r: Random, xs: Array[T]): void               // reorders xs in place into a uniform permutation
Random.fork(r: Random): Random                                 // a generator seeded from four draws of r
```

The values are fixed by what follows, and a later version of Ant may add functions here but never
change what these return. Arithmetic is on `uint64` and wraps modulo 2^64; `rotl(x, k)` rotates left
by `k` bits.

- **State and draw.** A generator holds four words `s0`, `s1`, `s2`, `s3`, and a draw is one step of
  `xoshiro256**` (Blackman and Vigna, 2018). Its value is `rotl(s1 * 5, 7) * 9`, and then, with
  `t = s1 << 17`, the words become `s2 ^= s0`, `s3 ^= s1`, `s1 ^= s2`, `s0 ^= s3`, `s2 ^= t`, and
  `s3 = rotl(s3, 45)`, in that order.
- **Seeding.** `Random.new` fills `s0` to `s3`, in order, with four outputs of SplitMix64 started
  from the seed's two's complement bits as `x`. Each output adds `0x9E3779B97F4A7C15` to `x`, takes
  `z = x`, then `z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9`,
  `z = (z ^ (z >> 27)) * 0x94D049BB133111EB`, and is `z ^ (z >> 31)`. SplitMix64 maps distinct
  values of `x` to distinct outputs, so at most one word is zero, and `xoshiro256**` needs only that
  not all four are. Without a seed, or with `null`, `Random.new` fills the words from the source
  `Crypto.randomBytes` reads (`stdlib.md`) instead, reading again in the case, one in 2^256, that
  all four are zero, so its values differ from run to run as `Math.random`'s do.
- **`float`** is one draw `d` as `(d >> 11) * 2^-53`, the top 53 bits as a fraction, exact in a
  `float64`. **`bool`** is whether the top bit of one draw is 1.
- **`int`** takes `n = to - from` as a `uint64`, which every pair of `int` bounds fits, and the mask
  `m = 2^k - 1` for the smallest `k` with `2^k >= n`. It draws `d` until `d & m < n`, which happens
  within two draws on average, and returns `from + (d & m)`. Each try is one draw, `n = 1` included,
  where `m` is 0 and the first try succeeds.
- **`pick`** is `xs[Random.int(r, 0, len(xs))]`, and on an empty array returns `null` and draws
  nothing.
- **`shuffle`** is Fisher-Yates from the end: for `i` from `len(xs) - 1` down to 1, it swaps `xs[i]`
  with `xs[Random.int(r, 0, i + 1)]`.
- **`fork`** draws four values `d0` to `d3` from `r`, in order, and returns a new generator whose
  word `si` is the first SplitMix64 output started from `di` as `x`; in the case, one in 2^256, that
  all four words are zero, it draws four more. The new generator's state is unrelated to `r`'s and
  to every other fork's, a fork of a fork included, so streams forked in any shape, a tree of
  goroutines that fork for their own workers among them, share no values but by a chance too small
  to matter.

These values check an implementation:

```ant
var r = Random.new(42)
Array.map(Array.range(0, 5), { Random.int(r, 0, 100) })   // [22, 33, 33, 56, 50]
var f = Random.new(42)
Random.float(f)                                           // 0.08386297105988216
var xs = Array.range(1, 11)
Random.shuffle(Random.new(42), xs)
xs                                                        // [6, 8, 10, 4, 3, 1, 5, 9, 2, 7]
var child = Random.fork(Random.new(3))
Array.map(Array.range(0, 3), { Random.int(child, 0, 100) }) // [56, 3, 72]
```

### Result, Error, Panic, and Record

```
Result.ok[T, E](value: T): Result[T, E]
Result.err[T, E](error: E): Result[T, E]
Result.fail[T](message: string): Result[T, Error]              // Result.err(Error{ message })
Result.isOk[T, E](r: Result[T, E]): bool
Result.map[T, U, E](r: Result[T, E], f: func(T): U): Result[U, E]       // Ok of f(r.value); an Err of r.error, f not called
Result.mapErr[T, E, F](r: Result[T, E], f: func(E): F): Result[T, F]    // Err of f(r.error); an Ok of r.value, f not called
Result.unwrap[T, E](r: Result[T, E]): T                        // panics if r is an Err, with a message that shows r.error
Result.unwrapOr[T, E](r: Result[T, E], fallback: T): T
Result.all[T, E](rs: Array[Result[T, E]]): Result[Array[T], E]   // the first Err, or Ok of every value
Result.wrapErr[T](r: Result[T, Error], context: string): Result[T, Error]   // r when Ok; else an Err of Error.wrap(r.error, context)

Error.wrap(e: Error, context: string): Error                   // Error{ message: "${context}: ${e.message}", kind: e.kind }, a new record

Panic.catch[T](f: func(): T): Result[T, Panic]                 // Ok of f's value, or Err of the panic that left f, after its deferred blocks ran
Panic.raise(p: Panic): never                                   // panics with p's message and trace

Record.same[T: {}](a: T, b: T): bool                           // identity; {} bounds T to any record
```

`Result.ok` and the others are functions declared on the `Result` type (section 6), so `Result`
names the alias in a type and its functions in an expression; `Error.wrap` is declared on `Error`
likewise, and `Error{ message: "..." }` is still a literal (section 8, Wrapping errors).
`Panic.catch` and `Panic.raise` are declared on `Panic`, and `Panic.Frame` is a type in its
namespace, as `String.Cut` is in `String`'s and `Error.Kind` and its three members are in `Error`'s
(section 8, Catching a panic). `Record` is a namespace.

### Synchronization

The sync objects of section 9. Each is a prelude type with its functions declared on it (section 6),
so `Mutex` is the type in an annotation and `Mutex.new()` creates one; objects compare by identity.
The `with` forms acquire, run the function, and release even if it panics; the release is `unlock`,
`readUnlock` or `writeUnlock`, so it panics if the function returned with the lock already released.
A lock has no owner: any goroutine may release a lock that another took, as in Go. A `Mutex` is not
reentrant: a goroutine that locks one it holds waits forever. Nor may a goroutine read-lock an
`RwMutex` it already holds for reading, since a writer waiting between the two calls blocks both. A
`ctx` parameter is the context of section 9, Waiting: the call gives up when the context is done.

```
Mutex.new(): Mutex                                             // unlocked
Mutex.lock(m: Mutex): void                                     // blocks while m is locked, by any goroutine, the caller included
Mutex.unlock(m: Mutex): void                                   // panics if m is not locked
Mutex.withLock[T](m: Mutex, f: func(): T): T                   // panics if f returns with m unlocked

RwMutex.new(): RwMutex                                         // unlocked
RwMutex.readLock(m: RwMutex): void                             // takes one read hold; blocks while a writer holds m or waits in writeLock
RwMutex.readUnlock(m: RwMutex): void                           // releases one read hold; panics if m is not read-locked
RwMutex.writeLock(m: RwMutex): void                            // blocks while any reader or writer holds m
RwMutex.writeUnlock(m: RwMutex): void                          // panics if m is not write-locked
RwMutex.withRead[T](m: RwMutex, f: func(): T): T               // panics if f returns with m not read-locked
RwMutex.withWrite[T](m: RwMutex, f: func(): T): T              // panics if f returns with m not write-locked

WaitGroup.new(): WaitGroup                                     // its counter starts at zero
WaitGroup.add(wg: WaitGroup, n: int): void                     // adds n, which may be negative, to the counter; panics if it would go negative or past the largest int
WaitGroup.done(wg: WaitGroup): void                            // subtracts one from the counter; panics if it is already zero
WaitGroup.wait(wg: WaitGroup, ctx: Context | null = null): void   // blocks until the counter is zero, or ctx is done

Once.new(): Once
Once.do[T](once: Once, f: func(): T): void                     // runs f the first time only and discards its value; later calls wait for it
Once.value[T](f: func(): T): func(): T                         // the returned function runs f once and caches the value; it panics if that run was left without a value and without a panic, by a `return` from a `for` body unwinding through f or by `Test.skip`
                                                               // for both: if f panics, the once is complete and every call, waiting or later, panics with the same panic, its trace included

Cond.new(m: Mutex): Cond
Cond.wait(c: Cond): void                                       // releases m, waits for a signal or broadcast, reacquires; panics if m is not locked
Cond.signal(c: Cond): void                                     // wakes one goroutine waiting on c, if any; which one is not specified
Cond.broadcast(c: Cond): void                                  // wakes every goroutine waiting on c
                                                               // signal and broadcast may be called with m locked or not; wait returns only after one, but
                                                               // another goroutine may take m and change the state first, so a waiter tests its condition in a loop

Atomic.new[T](v: T): Atomic[T]
Atomic.load[T](a: Atomic[T]): T
Atomic.store[T](a: Atomic[T], v: T): void
Atomic.add[T: Number](a: Atomic[T], d: T): T                   // returns the new value; panics on overflow, leaving a as it was
Atomic.compareAndSwap[T](a: Atomic[T], expected: T, v: T): bool   // compares with ==

Context.new(timeout: Time.Duration | null = null, parent: Context | null = null): Context
                                                               // a child of parent, or of the run; panics if the timeout has years, months or weeks, or is not positive
Context.cancel(ctx: Context): void                             // done now, with the reason "cancelled"; nothing when done already
Context.isDone(ctx: Context): bool
Context.reason(ctx: Context): string | null                    // null while running; "cancelled", "timeout", "interrupt", or the parent's reason
Context.deadline(ctx: Context): Time.Instant | null            // the earliest deadline of ctx and its parents, the run's included; null when none has one
Context.wait(ctx: Context): void                               // blocks until done

Channel.new[T](capacity: int = 0): Channel[T]                            // 0 is a rendezvous; panics if capacity < 0 or is above 2^31 − 1
Channel.send[T](c: Channel[T], v: T, ctx: Context | null = null): bool   // blocks until taken or buffered; false when ctx ends first; panics if c is closed or a ticker's
Channel.receive[T](c: Channel[T], ctx: Context | null = null): T | null  // blocks; null when closed and drained, or when ctx ends first
Channel.close[T](c: Channel[T]): void                                    // panics if c is closed already or a ticker's
Channel.isClosed[T](c: Channel[T]): bool
Channel.length[T](c: Channel[T]): int                                    // values buffered now
Channel.values[T](c: Channel[T], ctx: Context | null = null): Seq[T]     // every value until closed, or until ctx ends
```

A context's timeout converts as `Http.request`'s does, days at 24 hours and the smaller units exact,
but a calendar unit or a duration that is not positive makes it panic, since `Context.new` is
computation. A child of a done parent is done at once with the parent's reason. `Context.wait` is
how a main goroutine waits for the interrupt while a server runs.

An unbuffered channel hands a value over directly: `send` returns when a receiver has taken it. A
buffered one holds `capacity` values and blocks a sender beyond that. Closing lets receivers drain
what is buffered and then get `null`; a later `send` panics, and so does one waiting when the
channel closes, since a value with no receiver is the sender's bug. A `send`, `receive` or `values`
given a context that is done already gives up at once, without looking at whether it could proceed:
a send buffers nothing and a receive takes nothing. A `select` is the way to prefer a ready channel.
A send on a closed channel panics even when its context is done. `Channel.new` fixes `T` from
nothing, so a declaration annotates: `var jobs: Channel[Job] = Channel.new()`. `Channel.receive`
conflates a `null` value with the end of the channel when `T` includes `null`, as `Map.get` and
`Array.pop` do; a program with such a `T` wraps the value, and `Context.isDone(ctx)` tells a
cancellation from a close. `Channel.values` receives one value per `yield` and nothing ahead of it,
so values left after a `break` stay in the channel. It tells a `null` value from a close, as
`Parallel.each` does, so it is the way to drain a `Channel[T | null]`. A wait on several channels at
once, or on a channel and a context, a group or a timer, is a `select` (section 5), which takes
nothing from any channel until its choice is made.

### Parallel

Structured fan-out over goroutines (section 9). Each call runs its callbacks on goroutines of its
own, returns only after all of them have ended, and raises a callback's panic in the caller. Every
callback receives the call's scope context, which a callback passes to its waits; a callback that
waited on the caller's `ctx` instead would not see a sibling's panic or a `race` or `any` winner.

```
Parallel.map[T, U](xs: Array[T], f: func(T, Context): U, limit: int, ctx: Context | null = null): Array[U] | null
                                                               // f on every element, at most limit at once, results in input order; null when some element was never admitted; panics if limit < 1
Parallel.each[T, R](xs: Array[T] | Channel[T], f: func(T, Context): R, limit: int, ctx: Context | null = null): void
                                                               // f on every element, or on every value received until the channel closes, at most limit at once; panics if limit < 1
Parallel.run(fs: Array[func(Context): void], ctx: Context | null = null): void
                                                               // every f at once
Parallel.race[T](fs: Array[func(Context): T], ctx: Context | null = null): T | null
                                                               // the first value returned, Err included; null when cancelled first; panics if fs is empty
Parallel.any[T, E](fs: Array[func(Context): Result[T, E]], ctx: Context | null = null): Result[T, Array[E]] | null
                                                               // the first Ok; Err of every error, in input order, when all fail; null when cancelled first
```

A lambda has one parameter, so `map` and `each` take a two-parameter `func`; the callbacks of `run`,
`race`, and `any` are lambdas whose `x` is the scope context:

```ant
var fetch = func(url: string, work: Context) { Http.get(url, ctx: work) }
var responses = Parallel.map(urls, fetch, limit: 20, ctx: ctx) ?? return Result.fail("cancelled")
var pages = try (responses | Result.all())

Parallel.each(jobs, func(job: Job, work: Context) { process(job, work) }, limit: 8, ctx: ctx)

type Loaded = { user: User | null, orders: Array[Order] }
var loaded = Loaded{ user: null, orders: [] }
Parallel.run([
  { loaded.user = loadUser(id, x) },
  { loaded.orders = loadOrders(id, x) },
], ctx: ctx)

var reply = Parallel.any([
  { Http.get(primary, ctx: x) },
  { Http.get(mirror, ctx: x) },
], ctx: ctx) ?? return Result.fail("cancelled")
```

The rules:

1. **Scope.** Each call makes a scope context, a child of `ctx`, or of the run's context when `ctx`
   is `null`. The call cancels it on every exit, success included, and never cancels `ctx`. The call
   neither returns nor panics until every callback it started has ended, deferred blocks included.
   Cancellation is cooperative: a callback that ignores its context holds the call until it ends.
2. **Admission.** `map` and `each` admit array elements in index order, or channel values in receive
   order, at most `limit` at once; the limit is per call, so nested calls multiply. Each admitted
   callback runs exactly once, on a goroutine of its own, and holds its slot until its deferred
   blocks have run. The order callbacks run or finish in is unspecified. `run`, `race`, and `any`
   admit the whole list together, or none of it when `ctx` is done already. Admission stops when the
   scope context is done.
3. **Channels.** `each` receives only when a slot is free, and under the scope context. A value it
   receives is admitted, so cancellation never drops one. It neither closes nor drains the channel,
   and tells a `null` value from a close, so `Channel[T | null]` works. A producer blocked in
   `Channel.send` is not woken by `each` ending; it needs a context of its own.
4. **Outcome.** `map` returns `null` only when some element was never admitted; otherwise it returns
   every result, even when `ctx` ended after the last admission. `race` takes the first value
   returned, `Err` included, and `any` the first `Ok`; an `Err` in `any` cancels nothing, and when
   every callback fails, `any` returns `Err` of the errors in input order. Both cancel the scope
   once they have a winner, and return `null` when the scope ends before one. `each` and `run`
   report nothing; a program that needs to know which elements ran records it per element, or uses
   `map`. Library functions never look inside a callback's value beyond this: fail-fast on `Err` is
   `Context.cancel` on a context the program owns.
5. **Panics.** If a panic leaves a callback, the call cancels the scope, waits for the others, and
   then raises that panic in the caller, whatever rule 4 chose, as `Panic.raise` does (section 9,
   Panics in goroutines). A later panic in the same call is reported and dropped.
6. **Visibility.** Every action of a callback happens before the call returns or panics (section 9,
   Visibility), so a slot or field a callback wrote can be read after the call with no lock.
   Callbacks that touch the same location as each other still need synchronization.
7. **Empty input.** A `limit` below 1 panics even when `xs` is empty. Otherwise empty input never
   consults `ctx`: `map` returns `[]`, `each` and `run` return at once, `any` returns `Err([])`, and
   `race([])` panics, since it has no value to return.

`limit` is required: a program that wants a goroutine per element passes `len(xs)`, which keeps the
choice visible. `run`, `race`, and `any` take no limit, since their lists are written in the source.
A `race` whose `T` includes `null` cannot tell a `null` winner from cancellation, so a program wraps
such a value in a record; `any` needs no wrapper, since its winner arrives in `Ok`. A `run` callback
that ends in a value discards it with `_ = …`.

| Case                                                     | Result                                                                      |
| -------------------------------------------------------- | --------------------------------------------------------------------------- |
| `ctx` done already, non-empty input                      | No callback runs; `map`, `race`, and `any` return `null`                    |
| `ctx` ends while `map` still has elements to admit       | Admitted callbacks see their context end; after the join, `null`            |
| `ctx` ends after `map` admitted its last element         | Every result, possibly `Err` values with the context's reason               |
| `limit: 1` and a callback with `defer`                   | The deferred block ends before the next element starts                      |
| `ctx` ends just after `each` received a value            | That value's callback still runs, with a done context                       |
| A `race` or `any` loser panics after the winner returned | The call panics with the loser's panic                                      |
| Every `any` callback returns `Err`                       | `Err` of every error in input order, unless the scope ended before the last |

### Test

The functions a test body needs beyond `assert`, `Panic.catch`, and `defer` (section 10, Tests).
Each acts on the **current test**: the test whose body the calling goroutine runs, or the test that
owns the goroutine. Called outside any test, each panics, so a helper function can skip or make a
temporary directory without being given a handle.

```
Test.skip(reason: string): never      // ends the current test as skipped, after its deferred blocks
Test.parallel(): void                 // runs the current test alongside the other parallel tests of its parent
Test.tempDir(): string                // a new directory, removed with its contents when the test ends
Test.context(): Context               // done when the test's body ends, before its deferred blocks
Test.name(): string                   // the current test's full name, as "parse/0x10"
```

- **`Test.skip`** unwinds the goroutine as a panic does, running deferred blocks, but it is not a
  panic: `Panic.catch` does not stop it. In a subtest it skips the subtest. A test that is skipped
  after it failed stays failed. Called on a goroutine the test owns, it ends that goroutine and
  marks the test skipped. The test is skipped only when the skip ends the body or that goroutine: in
  a deferred block that runs while a panic unwinds, `Test.skip` is dropped and the panic goes on, so
  a test stays failed, and a body whose `Panic.catch` stops the panic goes on unskipped.
- **`Test.parallel`** may be called once, from the test's body and not from a deferred block or a
  goroutine, and panics otherwise. The test stops at the call until every test of the same parent
  that did not call it has ended (for a top-level test, every such test of the file), then runs
  alongside the parent's other parallel tests, at most `-parallel n` at a time (`test.md`). A
  parallel subtest resumes from its call only after its parent's body and deferred blocks have
  finished, and the parent ends after all of its parallel subtests have ended. Tests in different
  files never run at once.
- **`Test.tempDir`** returns a new directory at each call, made as `File.tempDir` makes one
  (`stdlib.md`), and fails the test with a panic when it cannot make one. The directory is removed
  after the test's deferred blocks have run and its goroutines have ended or been ended.
- **`Test.context`** is the context to give blocking calls that must stop when the test does, such
  as a server the test starts. It is the same context at every call within one test, and its reason
  is `cancelled`.

### Reflect

Reflection: types as values, taken apart one level at a time, and values boxed with a type they
belong to. A type expression `type(T)` makes a type value (section 4, Types as values); the
functions here read its structure, box and unbox values, and build new values of a type known only
at run time, checking each part. `Json.decode` and `Json.encode` are the library's own typed codec
for JSON, with its policy (`stdlib.md`, Json). With these functions, typed decoding and encoding for
another format, or another policy for JSON, are ordinary library code, and the format keeps every
policy: how a union is chosen, what a missing or unknown field means, how keys and numbers are
spelled.

```
type Reflect.Type[T]                     // opaque: the type T as a value, written type(T)
type Reflect.ErasedType                  // opaque: a type value whose static type is not known; Reflect.erase makes one
type Reflect.Decl                        // opaque: a named type's declaration, without its type arguments
type Reflect.Value                       // opaque: a value together with a type it belongs to

type Reflect.Shape = Reflect.Null | Reflect.Void | Reflect.Never | Reflect.Bool | Reflect.Int | Reflect.Float
  | Reflect.String | Reflect.Array | Reflect.Map | Reflect.Set | Reflect.Record | Reflect.Tagged
  | Reflect.Union | Reflect.Func | Reflect.Opaque
type Reflect.Null = {}
type Reflect.Void = {}
type Reflect.Never = {}
type Reflect.Bool = {}
type Reflect.Int = { bits: int, signed: bool }       // int8 … uint64; int is { bits: 64, signed: true } and byte { bits: 8, signed: false }
type Reflect.Float = { bits: int }                   // float32, float64
type Reflect.String = {}
type Reflect.Array = { element: Reflect.ErasedType }
type Reflect.Map = { key: Reflect.ErasedType, value: Reflect.ErasedType }
type Reflect.Set = { member: Reflect.ErasedType }
type Reflect.Record = { decl: Reflect.Decl | null, args: Array[Reflect.ErasedType], fields: Array[Reflect.Field] }
type Reflect.Field = { name: string, type: Reflect.ErasedType, hasDefault: bool }
type Reflect.Tagged = { decl: Reflect.Decl, args: Array[Reflect.ErasedType], base: Reflect.ErasedType }   // a named primitive type
type Reflect.Union = { members: Array[Reflect.ErasedType] }
type Reflect.Func = { params: Array[Reflect.ErasedType], result: Reflect.ErasedType }
type Reflect.Opaque = { decl: Reflect.Decl, args: Array[Reflect.ErasedType] }
type Reflect.Scalar = null | void | bool | int8 | int16 | int32 | int64 | uint8 | uint16 | uint32 | uint64 | float32 | float64 | string

Reflect.erase[T](t: Reflect.Type[T]): Reflect.ErasedType
Reflect.arrayOf[T](t: Reflect.Type[T]): Reflect.Type[Array[T]]                // type(Array[T]), for a T held as a type value
Reflect.setOf[T](t: Reflect.Type[T]): Reflect.Type[Set[T]]
Reflect.mapOf[K, V](k: Reflect.Type[K], v: Reflect.Type[V]): Reflect.Type[Map[K, V]]
Reflect.nullable[T](t: Reflect.Type[T]): Reflect.Type[T | null]
Reflect.shape(t: Reflect.ErasedType): Reflect.Shape                          // one level; aliases expanded, unions flattened
Reflect.assignable(from: Reflect.ErasedType, to: Reflect.ErasedType): bool   // section 4, Assignability, on two closed types

Reflect.valueOf[T](t: Reflect.Type[T], value: T): Reflect.Value              // the box; a union t is resolved to value's member
Reflect.to[T](d: Reflect.Value, t: Reflect.Type[T]): T                       // the value; panics if d's type is not assignable to T
Reflect.type(d: Reflect.Value): Reflect.ErasedType                           // d's type, never a union or an alias
Reflect.same(a: Reflect.Value, b: Reflect.Value): bool                       // one record, array, map, set, or Bytes, as Record.same and the other four report; == for any other kind

Reflect.scalar(d: Reflect.Value): Reflect.Scalar                             // the value; panics if d's type is not null, void, bool, a number, or string
Reflect.items(d: Reflect.Value): Array[Reflect.Value]                        // an array's elements or a set's members, in a new array; panics if d's type is neither
Reflect.entries(d: Reflect.Value): Array[Entry[Reflect.Value, Reflect.Value]]   // a map's entries, in a new array; panics if d's type is not a map
Reflect.field(d: Reflect.Value, name: string): Reflect.Value                 // the field name; panics if d's type is not a record type that lists it
Reflect.payload(d: Reflect.Value): Reflect.Value                             // the base value of a named primitive; panics if d's type is not one

Reflect.makeScalar(t: Reflect.ErasedType, v: Reflect.Scalar): Reflect.Value | null   // v boxed at the scalar type t, a number converted as the conversions do; null where t is not a scalar type, v is not of t's kind, the conversion would panic, or a finite v would round to an infinity
Reflect.makeArray(t: Reflect.ErasedType, items: Array[Reflect.Value]): Reflect.Value   // a new array; panics if t is not an array type, or an item's type is not assignable to its element type
Reflect.makeSet(t: Reflect.ErasedType, members: Array[Reflect.Value]): Reflect.Value   // a new set, duplicates collapsed; panics if t is not a set type, or a member's type is not assignable to its member type
Reflect.makeMap(t: Reflect.ErasedType, entries: Array[Entry[Reflect.Value, Reflect.Value]]): Reflect.Value   // a new map, a later entry with an == key replacing an earlier one; panics if t is not a map type, or a key's or value's type is not assignable to its slot
Reflect.makeRecord(t: Reflect.ErasedType, fields: Map[string, Reflect.Value]): Reflect.Value   // a new record, omitted fields from their defaults; panics if t is not a named record type, a key is not one of its fields, a field's type is not assignable to the field's type, or a field with no default is left out
Reflect.makeTagged(t: Reflect.ErasedType, payload: Reflect.Value): Reflect.Value   // a new tagged value; panics if t is not a named primitive type, or the payload's type is not its base
```

`Reflect` is a namespace nothing declares, like `Os` (section 10, Namespaces), and no program may
shadow it. Its four opaque types have no `is` discriminator, so a union holds at most one of them,
as for the sync types (section 4, Unions). A `Reflect.Type[T]` or `Reflect.ErasedType` is `==` to
another when they denote the same type and renders as the type; a `Reflect.Decl` is `==` to another
when they are the same declaration and renders as the declared name; a `Reflect.Value` is `==` to
another when the types are `==` and the values are `==`, and renders as `Reflect.Value(42: int)`.
`Json.stringify` panics on all four, as it does on a tag.

**Shapes.** `Reflect.shape` gives one level of a type's structure, with aliases expanded and unions
flattened, as a member of `Reflect.Shape` narrowed with `is`. Every call builds a fresh description
that nothing else holds, so a caller may keep it or change it:

- **Records.** `decl` is the declaration, which renders as the declared name, or `null` for an
  anonymous record type. `args` are the type arguments, and `fields` come in declaration order, with
  each field's type already substituted: in `Box[int]`, the field `value` has type `int`.
  `hasDefault` says whether a literal, and so `Reflect.makeRecord`, may leave the field out.
  Reflection does not give the default itself (see Defaults below).
- **Tagged primitives.** `base` is the base type. `Id[User]` and `Id[Account]` share a tag but are
  different type values, because their `args` differ.
- **Declarations.** `decl` is the declaration a named record, named primitive, or opaque type comes
  from, `null` for an anonymous record type. Two are `==` when they are the same declaration,
  whatever the type arguments, so `Box[int]` and `Box[string]` share one. A `Reflect.Decl` hashes,
  renders as the declared name, and does nothing else. It is the key for anything that applies to
  every instantiation of a generic type, such as a codec for all of `Box[T]` that reads the
  arguments from `args`. A declared name cannot be that key, because two modules, or two blocks, may
  each declare a `Config`.
- **Names.** `String.from` of a `Reflect.Decl` gives the name written after `type`, whatever name an
  import or a scope binds it to, and for a prelude declaration the name with its owner, as in
  `Panic.Frame`. A private declaration renders like an exported one, since privacy applies to names
  in source and not to data (section 10). The name is the same on every run and machine, so a text
  format may spell a declaration with it, as an element name or the tag of a union member. It names
  no module: a module is known only by its file path (section 10), and a path in the data would tie
  the data to where the source sits. So a name is unique only among the declarations a format
  chooses from, and a format that reads a declaration back by name checks that those candidates,
  such as the members of one union, have distinct names, and reports the type otherwise rather than
  picking one. `A.Circle | B.Circle` cannot be spelled by name; the program renames one, or gives
  the format a table from `Reflect.Decl` to a name of its own.
- **Unions.** Members are flattened and deduplicated, aliases are expanded, and the members come in
  the order they were written. The order is for display only: type values compare members as a set
  (section 4, Types as values), so `int | null` and `null | int` are `==` and list their members
  differently. `T | null` is a union with a `Reflect.Null` member, and `Result[int, Error]` is a
  union of the records `Ok[int]` and `Err[Error]`.
- **Opaque.** Everything whose values reflection does not take apart: `Bytes`, `Html`,
  `Regex.Pattern`, the time types, the sync, random, and resource types, the opaque types of a
  declaration file, and the four types of this section. `String.from(t)` renders the type. Every
  opaque type is declared, in `prelude.d.ant` or another declaration file, so `decl` is always set,
  and `args` are its type arguments, so a codec keyed by `decl` covers every `Channel[T]`. Code that
  handles a type specially tests for it by comparing type values, `t == Reflect.erase(type(Bytes))`,
  not by name.
- **One level.** Children are `Reflect.ErasedType` values, so a recursive type is a finite graph
  that a program walks as deep as it needs.

```ant
type Server = { host: string, port: int = 8080, tags: Array[string] = [] }

var s = Reflect.shape(Reflect.erase(type(Server)))
if s is Reflect.Record {
  for f in s.fields { println("${f.name}: ${f.type}, default: ${f.hasDefault}") }
}
// host: string, default: false
// port: int, default: true
// tags: Array[string], default: true
```

`Reflect.assignable` is section 4's relation applied to two closed types, so it has no inference, no
type parameters, and no default parameters to consider. It is the relation the readers, the
builders, and `Reflect.to` use, and it is exposed so that a library can test before it calls a
function that would panic.

**The invariant.** In a checked program, the value in a `Reflect.Value` belongs to the box's type.
Every function above keeps it:

- `Reflect.valueOf(t, v)` gets it from the checker, which has already checked that `v` is a `T`.
- A reader returns a child at the type the parent's type gives that child: the element type, the key
  and value types, the field's substituted type, or the base. When that type is a union, the reader
  resolves it to the member the child's value belongs to. The union rules guarantee there is exactly
  one, found from the value's kind or tag alone (section 4, Unions): an anonymous record member
  takes any record, since no named record type may stand beside it, and a value of a type `is`
  cannot test goes to the one such member. So `Reflect.type` is never a union, and an encoder never
  has to choose a member. The slot a child sat in is the parent's to say: an encoder whose format
  must mark which member a value is, because two members would be written alike, reads the slot from
  the parent's shape, the field's `type` or the `element`, `member`, `key`, or `value`, which it has
  in hand as it walks the children.
- A builder makes a new container or record, which nothing else refers to, and checks every part
  with `Reflect.assignable` against the slot's type. That relation is the checker's own, so the new
  value is one the checker could have built with a literal.
- `Reflect.to(d, t)` returns the value only when the stored type is assignable to `T`, which is the
  check an assignment would have made statically.

Nothing in the runtime inspects contents to decide a type, and that is what makes the design sound
with mutable containers. An empty `Array[int]` never becomes an `Array[string]`, because the box
remembers that it was an `Array[int]`. Nothing mutates through a `Reflect.Value`: a builder makes a
new value, and a value taken out with `Reflect.to` is written through its static type, as any value
is.

**Readers.** `items` and `entries` return a new array of boxes, read when they are called, as every
library function reads its arguments. The boxes refer to the original elements, which may be mutable
values the program goes on changing through their static types; that is the ordinary sharing of
section 4. So a walker over a value that may refer to itself keeps the boxes on its path and tests
each child against them with `Reflect.same`, which reports identity for a record, array, map, set,
or `Bytes`, as `Record.same` and the other four do (section 4, Records), and `==` for any other
kind. The readers never detect a cycle themselves: whether to panic, as `Json.stringify` does, or to
print `...`, as `String.from` does, is the walker's policy. `field` takes a name from the type's
field list, so through an anonymous record type it reaches only the fields that type lists, even
when the record has more. `scalar` gives a leaf in its own kind, so an encoder can render any number
with `String.from` without testing ten kinds.

**Builders.** `makeScalar` is the inverse of `scalar`: it boxes a leaf at the scalar type `t`, so a
decoder that holds only a slot's erased type boxes every leaf through one call. It returns `null`
where `t` is not a scalar type (null, void, bool, a number type, or string) or the value is not of
`t`'s kind, so the same call is the decoder's whole test that a leaf fits its slot. A leaf meeting a
slot of another type is a fault of the input, not of the library, so `makeScalar` reports it rather
than panicking, and a decoder needs no branch per scalar shape: it handles the unions, named
primitives, containers, and records it knows and gives every other type to `makeScalar`. A number
converts to any number type as the conversion functions do (section 12), except that a conversion
that would panic returns `null` too: a fraction, a value out of range, `NaN`, or an infinity for an
integer type. A float target rounds, and a finite value beyond its range, such as `1e300` for
`float32`, is `null` rather than an infinity, as Go's decoders refuse it, so a value the decoder
accepts is one an encoder can write. `NaN` and the infinities box as themselves. `makeArray`,
`makeSet`, and `makeMap` need an array, set, or map type; a later map entry with an `==` key
replaces an earlier one, and duplicate set members collapse, as in literals and `Set.of`.
`makeRecord` needs a named record type: an anonymous record type has no tag to put in the value, and
every record value has a name (section 4, Records). An anonymous record type is a constraint that
many named types meet, as a parameter type is, so a value is never made at it, by a literal or by
reflection. A decoder that reaches one builds the named record type its caller chose for that slot,
typically from a table keyed by type value, and the parent's builder checks that choice with
`Reflect.assignable`; with no choice it reports the slot, since the data does not say which type the
value had. Every key of `fields` must be a field of the type; each field the map leaves out takes
its default, evaluated as a literal evaluates it, and a field with no default must be given. The
record gets the tag, so `is` and `==` work on it as on any literal. `makeTagged` needs a named
primitive type and a payload whose type is its base. The other five builders panic, with a message
that names the type and the slot, when its contract is broken: the wrong shape of `t`, a part whose
type is not assignable to its slot, or a missing or unknown field. A library can test each of these
first with `Reflect.shape` and `Reflect.assignable`, so in a correct library they are bugs, which is
what a panic is for (section 8).

**Defaults.** A default belongs to literals and not to the type (section 4, Field defaults): it is
evaluated afresh wherever a record is built, and it may read a variable or call a function, so a
field has no one default value for reflection to report. Leaving a field out on encode is the
encoder's policy, as `omitempty` is in Go, and decoding fills an omitted field from its default as
it is then, not as it was when the data was written. An encoder that leaves out fields equal to
their defaults builds one record of defaults per type with `makeRecord`, from any values of the
required fields, since a default cannot see the other fields, and compares each field with it.

**Unchecked runs.** `ant run` does not check annotations, and it does not check `Reflect.valueOf`
deeply either. It checks that the value has the kind and tag that the type's discriminator names,
which it needs anyway to resolve a union, and trusts the rest as it trusts `var xs: Array[int]`.
Builders and `Reflect.to` compare type values, one `Reflect.assignable` test per argument, element,
or field, and a reader resolves a union from a child's kind or tag; none of them walks a value. So a
mistyped unchecked program fails where it uses a wrong element, not at the box, as it does with a
wrong annotation; `ant check` is what rules that out.

**Visibility.** Reflection reaches every type that a nameable type leads to. A field of an exported
`Config` may have a private type, and `Reflect.shape` will show it and the builders will build it.
That matches what the runtime already does: `==`, `String.from`, and `Json.stringify` walk every
field of every value whatever module declared its type, and every field of a record is readable and
writable by anyone who holds the record (section 4, Records). Privacy applies to names and not to
data (section 10), and a type whose invariant matters guards it with functions on the type (section
6). `makeRecord` and `makeTagged` build a value of such a type without those functions, as a literal
in the declaring module does, so an invariant they keep is a convention of the program's own code,
not one reflection upholds. Reflection cannot name a private type that the program cannot already
reach.

```ant
type Celsius = float64
type Reading = { sensor: string, value: Celsius, tags: Array[string] = [] }

// A value's structure, read along its type.
func render(d: Reflect.Value): string {
  var s = Reflect.shape(Reflect.type(d))
  if s is Reflect.Record {
    var parts = Array.map(s.fields, { "${x.name}=" + render(Reflect.field(d, x.name)) })
    "{" + String.join(parts, " ") + "}"
  } else if s is Reflect.Array {
    "[" + String.join(Array.map(Reflect.items(d), render), " ") + "]"
  } else if s is Reflect.Tagged {
    render(Reflect.payload(d))
  } else {
    String.from(Reflect.scalar(d))
  }
}

var r = Reading{ sensor: "a1", value: Celsius(21.5) }
println(render(Reflect.valueOf(type(Reading), r)))     // {sensor=a1 value=21.5 tags=[]}

// A value built from parts, each checked against its slot.
var t = Reflect.erase(type(Reading))
var built = Reflect.makeRecord(t, Map{
  sensor: Reflect.valueOf(type(string), "b2"),
  value: Reflect.makeTagged(Reflect.erase(type(Celsius)), Reflect.valueOf(type(float64), 19.0)),
})
var reading = Reflect.to(built, type(Reading))         // a Reading, tags filled from its default
println(reading.sensor)                                // b2
println(reading is Reading)                            // true
```

## 12. Dynamic semantics

This section is the contract of `ant run`. It defines what every construct does to values, and it is
the only part of the language the interpreter implements; every rule that mentions a type belongs to
the checker. Where the checker would have rejected a program, the rules below say "panic", and the
table at the end collects every such case. A program that passes the checker reaches only the
value-dependent rows of that table, and a data race (section 9).

### Values

Every value has a kind, fixed when the value is created. The table of Kinds in section 4 says which
types have which kind, how `==` compares them, and how they render; this one says only what a value
of each kind holds:

| Kind                             | Values                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| the ten numeric kinds            | a number carries its width, because overflow and conversion depend on it                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `bool`, `string`, `null`, `void` | as in section 4                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| array                            | a growable sequence of values                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| map                              | a hash table from values to values, keyed by `==`, that keeps its entries in insertion order; a key's hash depends on a bounded prefix of its structure, so hashing terminates on cyclic values and agrees with `==`                                                                                                                                                                                                                                                                     |
| set                              | a hash set of values, keyed by `==` and hashed as map keys are, that keeps its members in insertion order                                                                                                                                                                                                                                                                                                                                                                                |
| record                           | a tag plus a fixed set of named fields, in the order the type declares them                                                                                                                                                                                                                                                                                                                                                                                                              |
| tagged primitive                 | a value of one of the twelve primitive kinds plus a tag, made by calling the type's constructor (section 4)                                                                                                                                                                                                                                                                                                                                                                              |
| func                             | a declared function, an anonymous function, or a lambda, with the scopes it captured; or the constructor of a named primitive type, which carries that type's tag and base kind, and the functions declared on the type as fields (section 6)                                                                                                                                                                                                                                            |
| tag                              | the value a `type` declaration of a record or an alias binds (section 4), marked as one or the other, or the tag of a time type of `stdlib.md` or of `Regex.Pattern`; a record tag also lists the field names in declaration order and the default of each field that has one; every tag carries the functions declared on its type as fields (section 6), and keeps its declaration's type parameters and body, resolved once a type expression reaches it (section 4, Types as values) |
| sync                             | an object whose state only the functions of its type change (section 11, Synchronization)                                                                                                                                                                                                                                                                                                                                                                                                |
| time                             | the tag of its type plus the fields that type fixes (`stdlib.md`)                                                                                                                                                                                                                                                                                                                                                                                                                        |
| bytes                            | a mutable, growable sequence of bytes, by reference                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| html                             | an immutable list of nodes: elements, each a name, attributes, and a list of nodes; text; and raw markup                                                                                                                                                                                                                                                                                                                                                                                 |
| regex                            | the tag of `Regex.Pattern` plus the normalized source and the sorted flags; one is built for each literal when its module is loaded                                                                                                                                                                                                                                                                                                                                                      |
| random                           | four `uint64` words that each draw changes (section 11, Random)                                                                                                                                                                                                                                                                                                                                                                                                                          |
| resource                         | an open file, stream, or connection, or a listening socket, which its type's `close` ends                                                                                                                                                                                                                                                                                                                                                                                                |
| type                             | a closed type of section 4 (Types as values), built from kept declaration bodies; immutable, and compared and hashed by the type it denotes                                                                                                                                                                                                                                                                                                                                              |
| declaration                      | a `type` declaration, compared by identity, which the record, named primitive, and opaque shapes of section 11, Reflect carry                                                                                                                                                                                                                                                                                                                                                            |
| reflected value                  | a value together with a type value it belongs to, never a union or an alias (section 11, Reflect)                                                                                                                                                                                                                                                                                                                                                                                        |

Arrays, maps, sets, records, `Bytes`, functions, sync objects, generators, and resources are
references: a variable holds a reference, and copying the variable copies the reference. Numbers,
booleans, strings, `Html`, `null`, `void`, tags, time values, patterns, types, and declarations are
immutable, so for them the distinction never shows; a reflected value is immutable too, and refers
to its value.

### Names and scopes

A block opens a scope. `var` and `let` bind a name in the current scope from the declaration to the
end of the block, each name at most once per scope, which the parser enforces (section 3); a
function body's scope starts with the parameters. A binding records whether it is a `let`, as the
parameters and a `for`'s loop variables are, and assigning one panics. Lookup walks outward through
the enclosing scopes to the module scope and then to the prelude. A closure keeps a reference to the
scopes it was created in, so it sees later assignments to the variables it captured, and a closure
made in a `var`'s initializer sees that `var` once it is bound. The initializer runs first, so a
call that reaches the variable before it is bound panics, as for a top-level `var`. Each iteration
of a `for` opens a fresh scope for the loop variable. A `type` in a block is bound when the block
starts, so it is visible throughout the block, and every time to the same tag or constructor: one
per declaration for the whole run. A type parameter binds nothing, but it hides an outer name of its
spelling throughout its declaration (section 3), so that name is unbound there and evaluating it, as
the target of `is`, a literal head, or a callee, panics.

The module scope holds every top-level name from the start, so a function body can name a `var`
declared below it, and a function declared on a type is a field of its tag or constructor from the
start. Reading or assigning a top-level `var` whose initializer has not run yet panics (section 10).
A script's top-level code runs in the module scope, which is also the scope of the script body's
locals; a block in it opens its own scope. A module's scope is a record, and `export` is a checker
rule: at run time every field of a module record is readable.

### Expressions

Operands evaluate left to right (section 5). Below, "must be" means the operation panics otherwise.

- **Literals.** An integer literal is an `int`, a float literal a `float64`, except one that takes
  the numeric type its declaration writes (section 4, Inference), which is that type's value. A
  string evaluates each `${...}` in order and renders it with `String.from`. A regular expression
  literal yields the pattern built from it when its module was loaded, the same value at every
  evaluation.
- **Record literal `Head{ ... }`.** The head must evaluate to a record tag, not an alias tag.
  Entries evaluate in order; a spread copies every field of a value that must be a record; a later
  entry replaces an earlier one with the same name. Every name must be one the tag lists. Then each
  field the tag lists that has received no value takes its default, evaluated in declaration order
  in the scope of the type's declaration, as a call from the literal (section 4, Field defaults); a
  field without a default must have received a value. The result is a new record with that tag and
  those fields, in the tag's order whatever order the literal wrote them.
- **Map literal `Map{ ... }`.** A key that is a single word, an identifier or a keyword, is the
  string of that word, decided by the parser (section 4); other keys and all values evaluate in
  order; a later entry whose key is `==` to an earlier one replaces its value and keeps its
  position. The result is a new map.
- **Array literal `[ ... ]`.** Elements evaluate in order; a spread appends every element of a value
  that must be an array. The result is a new array.
- **HTML expression.** Attributes and then content evaluate left to right. Literal text and
  attribute text are the strings the parser decoded. In content, a string or a number becomes a text
  node, `void` nothing, an array its elements in order by the same rule, and an `Html` its nodes;
  any other kind panics, as does an `Html` in `<title>` or `<textarea>` outside `<svg>` and
  `<math>`. An attribute value must be a string, a number, or `null`, a `bool` on a boolean
  attribute, or an array on `class` (section 5); a spread must be a map whose keys are strings and
  whose names pass the checks of section 5. A URL attribute's string is checked when the node is
  built. The result is a new `Html` in normal form (section 11).
- **Variable.** The value bound to the name; a name no scope binds panics.
- **Field read `a.b`.** `a` must be a record with a field `b`; the value is that field. A namespace
  is a record (section 10, Namespaces), so this rule also covers `Array.map` and `Geometry.Point`; a
  tag and a constructor have the functions declared on their type as fields, so it also covers
  `Point.distance`.
- **Index read `a[i]`.** `a` must be an array, a map, or `Bytes`. For an array, `i` must be an `int`
  from `0` up to but excluding the length, and the value is that element; for `Bytes` likewise, and
  the value is that byte as a `byte`. For a map, the value is the entry whose key is `==` to `i`, or
  `null` when there is none.
- **`a?.b`, `a?.[i]`, `f?.(x)`.** If the left operand is `null`, the result is `null` and the rest
  of the postfix chain is skipped. Otherwise the plain rule applies.
- **Call `f(args)`.** `f` evaluates first and must be a function. When `f` is written `x.f`, `x`
  evaluates and the field `f` of `x` is read when `x` has one, as above; otherwise the namespace of
  `x`'s value, which the table of section 5, Calls through `.`, gives, must have a field `f`, whose
  value is called with `x` as the first argument. A value with no namespace, or a namespace without
  `f`, panics. A constructor takes exactly one positional argument, which must have its base kind,
  and yields that value carrying the tag. For any other function, arguments evaluate in order.
  Positional arguments fill parameters left to right; a named argument fills the parameter of that
  name, which must exist and must not be filled already; every parameter still unfilled must have a
  default, and the defaults evaluate in the callee's scope, in parameter order, after the arguments.
  A lambda has the single parameter `x` and accepts zero or one positional argument, binding `x` to
  `void` when none is given. The body then runs in a new scope, and the call's value is the body's
  value, or the operand of the `return` that ended it.
- **Conversion `int8(x)` … `float64(x)`, `string(x)`, `bool(x)`.** The twelve primitive names are
  prelude functions. A tagged argument is unwrapped first. `string` and `bool` then require their
  own kind and yield the value. For the numeric names the argument must be a number, and the result
  follows this table:

  | From    | To      | Rule                                                                                                                                                                                    |
  | ------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | integer | integer | exact; panics when out of the target's range, including a negative value to an unsigned kind                                                                                            |
  | integer | float   | rounds to the nearest representable value, ties to even; never panics                                                                                                                   |
  | float   | integer | must be integral and in range; panics on a fraction, out of range, `NaN`, or an infinity                                                                                                |
  | float   | float   | rounds to the nearest representable value, ties to even; beyond the target's range, an infinity of the sign; below its smallest, a zero of the sign; `NaN` and infinities are preserved |

- **Arithmetic `+ - * / %`.** Both operands must be numbers of the same kind, except that `+` also
  takes two strings and concatenates them. Two tagged values with the same tag are unwrapped,
  operated on as their base kind, and the result carries the tag; a tagged value with a plain one,
  or two different tags, panics. An integer result that does not fit the kind panics, which includes
  unsigned subtraction below zero. Integer `/` truncates toward zero, `%` takes the sign of the
  dividend, and both panic on a zero divisor. Float arithmetic follows IEEE 754 and never panics.
  Unary `-` needs a number; `!` needs a `bool`.
- **Comparison `< <= > >=`.** Both operands must be numbers of the same kind, or two strings, which
  compare by code point, or two tagged values with the same tag, which compare as their base kind.
  Floats compare by IEEE 754: a comparison with a `NaN` operand is `false`, and `-0.0` and `0.0` are
  equal, so neither is less than the other. For `==` and `!=` the same holds: `NaN == NaN` is
  `false`, `NaN != NaN` is `true`, and `-0.0 == 0.0` is `true`.
- **Equality `== !=`.** Never panics. Two values are equal when they have the same kind and: numbers
  are equal by value, with IEEE 754 rules for floats; strings have the same code points; `Bytes`
  have the same bytes; `bool`, `null`, and `void` values are equal by value; records have the same
  tag and `==` fields; tagged primitives have the same tag and equal payloads; time values have the
  same tag and equal fields, as `stdlib.md` lists them per type; patterns have the same normalized
  source and flags; arrays have the same length and `==` elements in order; maps have the same key
  set and `==` values per key; sets have the same members; functions, tags, sync objects, `Random`
  generators, and resources are the same object. A pair of values already under comparison counts as
  equal (section 4). Values of different kinds are unequal, so `x == null` is simply `false` for a
  non-null `x`.
- **`a is T`.** `T` is resolved by name. `null`, `void`, `bool`, `string`, `Bytes`, `func`, `Array`,
  `Map`, `Set`, the ten numeric names, and their aliases `int` and `byte` test the kind of `a`. Any
  other path evaluates and must be a record tag, a time type's tag, `Regex.Pattern`, or a
  constructor, not an alias tag, and the test is whether `a` is a record, tagged primitive, time
  value, or pattern carrying that tag. The result is a `bool`.
- **Type expression `type(T)`.** Resolves the names in `T` as `is` resolves its target: the names
  the `is` rule lists and `never` by name, and any other path by evaluating it, which must give a
  tag or a constructor, an alias tag included. A generic type must be given as many type arguments
  as its declaration has, and the members of a union must not share a discriminator (section 4,
  Unions). The value is the type denoted, built from the kept bodies of the declarations it reaches
  (section 4, Types as values), the same value at every evaluation.
- **Logical `&& ||`.** The left operand must be a `bool`. `&&` yields the right operand when the
  left is `true` and `false` otherwise, without evaluating the right; `||` mirrors that. The right
  operand must be a `bool` when it is evaluated.
- **`a ?? b`.** Yields `a`, unless it is `null`, in which case `b` is evaluated and yielded.
- **Pipe `a | f(b)`.** Is `f(a, b)`: `a` evaluates, then `f`, then `b`.
- **Assignment.** The target's sub-expressions evaluate first, then the right side. A variable
  target rebinds the name in the scope that declared it. A field target must be a record that
  already has that field. The prelude is fixed, since every module of a program shares it, and so
  does every program a host runs: a target that is a prelude name, or a field of a prelude
  namespace, panics. An index target on an array must be an `int` in range; on `Bytes` likewise, and
  the value must be a `byte`; on a map it inserts or replaces. An array destructuring target
  requires an array with at least as many elements as its positions, and stores element by element
  left to right, with a rest position receiving a new array of the remainder. Compound assignment
  reads the target before the right side evaluates, then applies the operator and stores: with `x`
  at `1`, `x += f()` where `f` sets `x` to `10` and returns `5` leaves `x` at `6`. The value is
  `void`.
- **Destructuring in `var` and `for`.** A record destructuring requires a record with every named
  field. An array destructuring requires an array with at least as many elements as its fixed
  positions; extra elements are ignored, and a rest binder receives a new array of the remainder.
  Nested destructurings apply the same rules to the element they receive. `_` binds nothing, and
  reading `_` panics.
- **Block.** Opens a scope and evaluates its statements in order. Its value is that of the last
  expression, or `void` when the block is empty or ends in a declaration or an assignment. Deferred
  blocks registered in it run when it exits (below).
- **`if`.** The condition must be a `bool`. The value is the chosen branch's value; with no `else`
  and a `false` condition it is `void`.
- **`while`.** Evaluates the condition, which must be a `bool`, before each iteration. The value is
  `void`.
- **`select`.** The operands of every head evaluate in order; each must have the kind its call
  takes. Then the goroutine waits until a head can proceed: a receive when its channel holds a value
  or is closed, a send when its channel can take the value or is closed, `Context.wait` when the
  context is done, `WaitGroup.wait` when the counter is zero, `Time.sleep` when the time has passed;
  with an `else` clause it does not wait, and `else` is taken when no head can proceed at once. One
  of the heads that can proceed is performed, chosen uniformly at random, its result is bound when
  the clause binds, and its block is evaluated; the value is the block's. A send performed on a
  closed channel panics.
- **`for x in e`.** `e` must be an array, a map, a set, a string, `Bytes`, or a function. Over an
  array or `Bytes` it iterates by index from zero while the index is below the current length, so
  elements appended during the loop are visited and removed ones are not. Over a map it visits the
  entries as new `Entry` records in insertion order, reading the map as it goes, like an array. An
  entry inserted during the loop is visited, an entry removed before the loop reaches it is not, and
  no entry is visited twice. A key removed and inserted again is a new entry at the end. Over a set
  it visits the members the same way. Over a string it yields each code point as a one-character
  string. Over `Bytes` each element is a `byte`. Over a function it calls the function with a fresh
  `yield` function; each call of `yield` with one argument binds `x`, runs the body, and returns
  `true`, or `false` when the body ended with `break`. A `return` or a panic in the body propagates
  through the sequence function like any other call, and ends the loop. The loop also ends when the
  sequence function returns or a panic leaves it. Calling `yield` again after it returned `false`,
  or after the loop has ended, panics. A sequence function that returns after a panic left a run of
  the body, which it can only have done by catching it with `Panic.catch`, makes the loop panic with
  a message that names the body's, so a sequence cannot hide a bug in the body; one that raises the
  panic again with `Panic.raise` passes it on as it is. `yield` runs the body only on the loop's
  goroutine: a call from another goroutine panics in that goroutine without running it, and after
  such a call the loop panics at the next call of `yield` on its goroutine, at a `return` out of the
  body, or once the sequence function returns, so the loop neither goes on nor ends as though it had
  seen every element. A `yield` called from inside the body runs the body again within that run. A
  destructuring on the left reads the named fields of each element, which must be a record with
  those fields. The value is `void`.
- **`break`, `continue`.** Leave or restart the innermost enclosing loop within the same function
  body, script body, lambda, `go` block, or `defer` block, running the deferred blocks of every
  block they exit.
- **`return e`.** Evaluates `e`, or `void`, and leaves the innermost enclosing function body, script
  body, lambda, `go` block, or `defer` block, running the deferred blocks of every block it exits.
  The value a script body returns sets the exit status (section 10). Directly inside a `go` or
  `defer` block it has no operand (section 5), so it ends the block with `void`.
- **`try e`.** The value must be a record tagged `Ok` or `Err`. `Ok` yields its `value` field; `Err`
  returns a new `Err` record with the same `error` field from the enclosing function or script body.
- **Lambda and anonymous `func`.** Create a function value that captures the current scopes.
- **`defer { ... }`.** Registers the block with the innermost enclosing block. The value is `void`.
- **`go { ... }`.** Starts a new goroutine that evaluates the block, and yields `void` at once.
- **`panic(message)`.** Begins a panic in the current goroutine (below).
- **`assert(cond, message)`.** `cond` evaluates, recording the values section 8 shows, and must be a
  `bool`. When it is `true` the value is `void`. When it is `false`, `message` evaluates and must be
  a string, and a panic begins with the message section 8 describes.

### Deferred blocks and panics

When a block exits, by reaching its end, by `return`, `break`, or `continue`, or by a panic, its
deferred blocks run in reverse order of registration, each in the scope it was registered in. A
`return` inside a deferred block returns from the deferred block only.

A panic unwinds the current goroutine: every block being evaluated exits in turn, running its
deferred blocks, until the goroutine's root block has exited or a call of `Panic.catch` has
returned. A panic inside a deferred block replaces the one in progress. `Panic.catch` stops the
unwinding at its own call, which returns an `Err` of the panic, and nothing is reported (section 8,
Catching a panic). Otherwise, when unwinding finishes, the runtime writes the message and a stack
trace to standard error: `panic: ` and the message, then the parts of a failed `assert` (section 8),
then one line per frame, innermost first, as `at function (path:line:column)`, each indented by two
spaces. In the main goroutine the program then exits with a non-zero status; in any other goroutine,
that goroutine ends and nothing else happens.

### Goroutines

Goroutines are preemptive: a goroutine that never blocks cannot keep others from running. They share
memory, and the sync objects of section 9 are the only synchronization. The runtime guarantees that
a data race cannot corrupt memory or crash the interpreter, as section 9 spells out; the values a
racing program observes are otherwise unspecified, and an implementation may end a racing program
with a report. The program ends when the script body ends, whatever other goroutines are doing.

A `Parallel` call owns the goroutines it starts: it neither returns nor panics until every one of
them has ended, deferred blocks included. A `go` inside a callback starts a goroutine the call does
not own, which may outlive it.

### Running a test

`ant test` loads a test file as `ant run` loads a program, initializes its modules in order, and
then runs its tests (section 10, Tests). A test's body runs on a new goroutine, in an environment
whose parent is the module's scope for a top-level test and the scope of the statement for a
subtest, under a frame named `test "name"` with the test's own name, so the trace of a panic in it
ends there. The body is run as `Panic.catch` runs a function: a panic that leaves it, after its
deferred blocks, is the test's failure, and `Test.skip` unwinds it the same way, running its
deferred blocks, without being a panic that `Panic.catch` stops. When the body returns, the runner
cancels the context `Test.context` gave, before the body's deferred blocks run; then it waits for
the test's parallel subtests, then for the goroutines the test owns, up to the grace, then removes
the directories `Test.tempDir` made. A goroutine records the test it belongs to when it starts, and
keeps it.

### Runtime panics

The complete list. The checker rules out every panic in the middle column, so a checked program can
only panic in the ways the last column lists, which depend on values known at run time.

| Operation                                                                  | Panics when (ruled out by the checker)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Panics when (possible in a checked program)                                                                                                                                                                                     |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `+ - * / %`, `< <= > >=`, unary `-`                                        | an operand is not a number, or the operands differ in kind or tag; `+` and the comparisons also take two strings                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                 |
| `!`, `&&`, `\|\|`, `if`, `while`                                           | an operand or condition is not a `bool`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                 |
| integer `+ - *`, unary `-`, compound assignment, `Array.sum`, `Atomic.add` |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | the result, or a partial sum of `Array.sum`, does not fit the kind                                                                                                                                                              |
| integer `/`, `%`                                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | the divisor is zero, or for `/` the dividend is the kind's minimum and the divisor `-1`                                                                                                                                         |
| `Bits.shiftLeft`, `Bits.shiftRight`                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | the count is negative or not below the operand's width                                                                                                                                                                          |
| numeric conversion                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | an integer target is given a fraction, a value out of range, `NaN`, or an infinity                                                                                                                                              |
| `string`, `bool`                                                           | the argument, after unwrapping, is not of that kind                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                 |
| `len`                                                                      | the argument, after unwrapping, is not an array, a map, a set, a string, `Bytes`, or a channel                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                 |
| `a.b`, `a.b = v`                                                           | `a` is not a record, or has no field `b`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                 |
| `a[i]`, `a[i] = v`                                                         | `a` is not an array, a map, or `Bytes`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | `a` is an array or `Bytes` and `i` is not an `int` from `0` up to but excluding the length, or `a` is `Bytes` and `v` is not a `byte`                                                                                           |
| call                                                                       | the callee is not a function; a call `x.f(args)` whose `x` has no field `f` and whose value has no namespace, or a namespace without `f` (section 5, Calls through `.`); a constructor given other than one positional argument of its base kind; too many positional arguments; a named argument for an unknown or already filled parameter, or to a lambda; a required parameter left unfilled                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                 |
| record literal                                                             | the head is not a record tag; a spread operand is not a record; an entry or a spread gives a field the tag does not list; a field the tag lists is left without a value and has no default                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                 |
| array literal                                                              | a spread operand is not an array                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                 |
| `is`                                                                       | the right side is a path that does not evaluate to a record tag, a time type's tag, `Regex.Pattern`, or a constructor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                                                                                                                                                                                                 |
| `type(T)`                                                                  | a name in `T` is neither a built-in type name nor a path that evaluates to a tag or a constructor, an interface's name included, which the interpreter never binds; a generic type is given the wrong number of type arguments; a union, written or formed by substituting type arguments anywhere `T` reaches, breaks the rules of section 4, Unions; an alias `T` reaches refers to itself without passing through a record, array, map, set, or function, or names itself in a union inside its union body, or is an alias of a record or named primitive type, or is a generic alias on a cycle of aliases through no record's field, or a generic record type `T` reaches refers to itself with other type arguments than its own parameters in order (section 4, Type declarations); a type argument anywhere `T` reaches does not fit its parameter's bound, or a bound there is a type parameter (section 4, Generics) |                                                                                                                                                                                                                                 |
| `for`                                                                      | the operand is not an array, a map, a set, a string, `Bytes`, or a function                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | a sequence calls `yield` on another goroutine, after it returned `false`, or after the loop ended; a sequence returns after catching a panic of the body; the loop goes on or ends after a call of `yield` on another goroutine |
| destructuring                                                              | a record destructuring meets a value that is not a record with every named field; an array destructuring meets a value that is not an array                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | the array has fewer elements than the fixed positions                                                                                                                                                                           |
| variable                                                                   | no scope binds the name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                 |
| `_`                                                                        | read                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                 |
| library function                                                           | an argument has a kind the function does not take                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | the documented case, such as `Result.unwrap` on an `Err`, `Mutex.unlock` when not locked, or `Reflect.to` on a box whose type is not assignable to the type asked for                                                           |
| `var`, `let`                                                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | read or assigned before its initializer has run: a top-level `var` or `let`, or a local through a call made from its own initializer                                                                                            |
| assignment                                                                 | the target is a `let`, a parameter, a lambda's `x`, a name a `for` binds, a prelude name, or a field of a prelude namespace                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                 |
| `panic`                                                                    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | always                                                                                                                                                                                                                          |
| `assert`                                                                   | the condition is not a `bool`, or the message is not a string                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | the condition is `false`                                                                                                                                                                                                        |
| any call                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | the goroutine's call depth exceeds the runtime's limit                                                                                                                                                                          |
| a count                                                                    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | above 2^31 − 1 in `Array.filled`, `Array.range`, `String.repeat`, `String.padStart`, `String.padEnd`, `String.fromFloat`, `Crypto.randomBytes`, `Bytes.new` or `Channel.new`, which size what the runtime must hold             |
| a result size                                                              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | the string `String.repeat`, `String.padStart`, `String.padEnd` or `String.replace` would return is longer than 2^31 − 1 bytes                                                                                                   |
| HTML expression                                                            | a content value is not a string, a number, `void`, `Html`, or an array of them; an `Html` in `<title>` or `<textarea>`; an attribute value of another kind; a written `bool` on an attribute that is not boolean; a spread operand that is not a map of strings to strings, `bool`s, or `null`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | a spread gives a name that is not an attribute name, runs code, or is `key`, or a `bool` to an attribute that is not boolean                                                                                                    |
| `try`                                                                      | the operand is not a record tagged `Ok` or `Err`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                 |
| `select`                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | a send clause is chosen on a closed channel                                                                                                                                                                                     |
| `??`, `?.`, `==`, `!=`                                                     | never                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | never                                                                                                                                                                                                                           |

## 13. Example

```ant
type Active = {}
type Suspended = { reason: string }
type Status = Active | Suspended
type AccountId = int

type Account = {
  id: AccountId,
  owner: string,
  balance: float64,
  status: Status,
}

type NotFound = { id: AccountId }
type Insufficient = { needed: float64 }
type AccountSuspended = { id: AccountId, reason: string }
type TransferError = NotFound | Insufficient | AccountSuspended

func transfer(accounts: Map[AccountId, Account], from: AccountId, to: AccountId, amount: float64): Result[void, TransferError] {
  var source = accounts[from] ?? return Result.err(NotFound{ id: from })
  var target = accounts[to] ?? return Result.err(NotFound{ id: to })

  var status = source.status
  if status is Suspended {
    return Result.err(AccountSuspended{ id: from, reason: status.reason })
  }
  if source.balance < amount {
    return Result.err(Insufficient{ needed: amount - source.balance })
  }

  source.balance -= amount
  target.balance += amount
  Result.ok(void)
}

func report(accounts: Map[AccountId, Account]): string {
  Map.values(accounts)
    | Array.filter({ x.status is Active })
    | Array.sortBy({ x.balance })
    | Array.map({ "${x.owner}: ${x.balance}" })
    | String.join("\n")
}

var accounts: Map[AccountId, Account] = Map{}
var ada = AccountId(1)
var linus = AccountId(2)
accounts[ada] = Account{ id: ada, owner: "ada", balance: 100.0, status: Active{} }
accounts[linus] = Account{ id: linus, owner: "linus", balance: 20.0, status: Suspended{ reason: "audit" } }

var result = transfer(accounts, ada, linus, 50.0)
if result is Ok { println("ok") }
else {
  var error = result.error
  if error is NotFound { println("unknown account ${int(error.id)}") }
  else if error is Insufficient { println("short by ${error.needed}") }
  else { println("account ${int(error.id)} is suspended: ${error.reason}") }
}

println(report(accounts))
```
