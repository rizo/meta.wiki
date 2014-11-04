- Operators are functions: `2 + 2` is equivalent to `(+ 2 2)`.
- The **unquote** operator `•` in Metaphor is used for _macro unquoting_ and _string interpolation_.
- The **quote** operator `•` in Metaphor is used for _macro quoting_ and _symbols identification_. The symbol operator may also be used to introduce keyword arguments.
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

- `!` - Bang
    - Can be used to denote compile-time computations - macros.
    - Can be a map operator: `(+ 5)! [1 .. 5]`.
    - Can be used to force a lazy value.


## Collection Operations


```haskell
-- Lets create a list of numbers.
-> numbers = [2 .. 20]
 = [2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19] : [int]
-- Using `#` we can see the length of the list.
-> # numbers
 = 18 : int
-- We can get the third element!
-> numbers 3
 = 5
-- Now, what if we want to extract a range of indices from the list?
-> numbers [5 .. # - 10]
 = [7, 8, 9] : [int]
-- Notice how first we use a simple integer key `3` to get the element
-- and then use a range with dynamically applied length `# - 10`.
-- This is possible because `numbers` is actually a polymorphic function
-- that can be used with integer keys or lists of integer keys.
-- Lets put it all together to see how nested access is possible too:
-> [2 .. 20] [5 .. # - 10] 2
 = 9
```