- Operators are functions: `2 + 2` is equivalent to `(+ 2 2)`.
- The **unquote** operator `•` in Metaphor is used for macro unquoting and string interpolation.
- The **quote** operator `•` in Metaphor is used for macro quoting and symbols identification. The symbol operator may also be used to introduce keyword arguments.
- Candidates for the unquote and string interpolation operator:
    - `~` - Clojure, Lisp.
    - `$` - Julia, Haskell, Perl, Scala.
    - `#` -  Ruby, CoffeScript.
    - `%` - Ruby, Python.
    - `\` - Swift.
    - `!`
- Candidates for the quote and symbol operator:
    - `:` - Lisp, Ruby (conflicts with the type annotation operator).
    - `#` - Smalltalk
    - `` ` `` - Clojure, Lisp.
    - `~`
- Many functions can be run in compile-time. To evaluate an expression in compile-time `!` operator can be used. ``print `factorial 5`` will calculate factorial in run-time, while ``print `factorial! 5`` will perform the calculation in compile-time and print precomputed `120` in run-time.

## Argument Packing/Unpacking

- `*args` – Python
- `&args` – Clojure
- `...args` – ECMA 6
- `args...` – Julia

## Symbols

- `#` – Hash sign
    - In SML `#`, when prefixed to a field name, becomes a projection function.
    - In mathematics is used for set cardinality, _i.e._, size.
    - In Smalltalk `#` is used to denote symbols.
