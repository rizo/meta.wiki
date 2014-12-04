| Symbols                | Meaning                              |
|-----------------------:|--------------------------------------|
| `# x`, `|x|`           | Collection length.                   |
| `f : x`, ``f ` x``     | Function application.                |
| ``a = x``              | Pattern binding (assignment).        |
| `x :: t`, `x : t`      | Explicit type annotation.            |
| `[x, *xs], [x, xs...]` | Sequence constructor.                |
| `(a, b)`               | Tuple constructor.                   |
| `` `x``, `~x`          | Code operator.                       |
| `x => f`               | Reverse application. Monadic bind.   |
| `x . f`, `x >| f`      | Function map. Monadic bind + return. |
| `x . f`, `x << f`      | Function composition.                |
| `x!`                   | Implicitly unwrapped optional.       |

- In the Swift programming language, a type followed by "!" denotes an "implicitly unwrapped optional", an option type where the compiler does not enforce safe unwrapping. The "!" operator "force unwraps" an option type, causing an error if it is nil. - Wikipedia.


- The motivation for choosing the `::` operator for type annotation instead of `:` has the following reasons:
  - For the inline type annotations it is easier to add `::` after the value, since the `:` would usually require parentheses around the annotation. Compare `2 + 5::Int` and `2 + (5 : Int)`.
  - The `:` operator, used as explicit function application gives an interesting syntactic effect for definition of blocks.

    ```ruby
    render theme name =
      div ~id = "main-view" ~class = "container fullscreen":
        header ~class = "%(theme)-header-hero":
          h1 "Hi. How are you feeling today, %(name)?"

    render "clean-white" : request query name
    ```

## References

- [Element-wise (or pointwise) operations notation?](http://math.stackexchange.com/questions/20412/element-wise-or-pointwise-operations-notation)
- [Pronounceable names for scalaz operators?](http://stackoverflow.com/questions/14472310/pronounceable-names-for-scalaz-operators)
- [Scalaz cheat sheet](http://eed3si9n.com/scalaz-cheat-sheet)
