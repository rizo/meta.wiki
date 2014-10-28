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


