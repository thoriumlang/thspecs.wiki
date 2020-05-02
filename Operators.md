# Operators
Thorium defines several operators that are automatically mapped to [methods](Methods) with a specific signature and provides a user friendly way to use them (understand: syntactic sugar). Using these operators has the same effect as calling the corresponding method and every class is free to implement any of these method with the behavior they want. There are two types of operators:
* monadic operators
* binary operators

## Monadic operators
Monadic operators are all prefix operators, i.e. they are placed on then left of their operand. The monadic operators and the method they correspond to are:
* `!` : `not()`
* `$` : `str()`
* `~` : `cmpl()`
* `#` : `hash()`

`a = !b` is then a syntactic sugar for `a = b.not()`. This means that `b`'s type must declare a method named `not` that takes no parameters and returning a value of whatever type it wants (`a` will be of that return type). Note that `b.!()` is valid as well.

## Binary operators
Monadic operators are all infix operators, i.e. are placed between their operands. The binary operators and the method they correspond to are:
* `>`    : `gt(.)`
* `>=`   : `ge(.)`
* `<`    : `lt(.)`
* `<=`   : `le(.)`
* `<=>`  : `cmp(.)`
* `<>`   : `diff(.)`
* `><`   : `?(.)`
* `==`   : `eq(.)` - logical equality
* `!=`   : `neq(.)` - if not implemented falls back to `!eq(.)`
* `===`  : `same(.)` - physical equality
* `!==`  : `nsame(.)` - if not implemented falls back to `!nsame(.)`
* `::`   : `as(.)` - cast
* `<->`  : `convert(.)`
* `::?`  : `is(.)` - type
* `!::?` : `nis(.)` - if not implemented falls back to `!is(.)`
* `=~`   : `match(.)`
* `!~`   : `nmatch(.)` - if not implemented falls back to `!match(.)`
* `~~`   : `find(.)`
* `<<`   : `lshift(.)`
* `>>`   : `rshift(.)`
* `->`   : `pull(.)`
* `<-`   : `put(.)`
* `->?`  : `in(.)`
* `!->?` : `nin(.)` - if not implemented falls back to `!in(.)`
* `?!?`  : `wtf(.)`
* `+`    : `add(.)`
* `-`    : `sub(.)`
* `*`    : `mul(.)`
* `**`   : `pow(.)`
* `/`    : `div(.)`
* `\`    : `idiv(.)`
* `%`    : `mod(.)`
* `&&`   : `and(.)`
* `!&`   : `nand(.)` - if not implemented falls back to `!and(.)`
* `!&&`  : `nand(.)` - if not implemented falls back to `!and(.)`
* `||`   : `or(.)`
* `!|`   : `nor(.)`  - if not implemented falls back to `!or(.)`
* `!||`  : `nor(.)`  - if not implemented falls back to `!or(.)`
* `^^`   : `xor(.)`
* `!^`   : `nxor(.)` - if not implemented falls back to `!xor(.)`
* `!^^`  : `nxor(.)` - if not implemented falls back to `!xor(.)`
* `..`   : `gen(.)`
* `...`  : `gen2(.)`
* `^`    : `hat(.)`
* `*.`   : `foreach(.)`
* `!!`   : `apply(.)`
* `??`   : `getOr(.)`

`c = a > b` is then a syntactic sugar for `a.gt(b)`.  This means than `a`'s type must declare a method named `gt` that takes a single parameters of `b`'s type and returning a value of whatever type it wants (`c` will be of that return type). Note that `a.>(b)` is valid as well.

# Example
Given these definitions:
```
type Boolean {
  not(): Boolean;
  and(Boolean): Boolean;
}

a = true;
b = false;
```
* The expression `a && !b` is equivalent to `a.and(b.not())` and is valid;
* The expression `a + b` is equivalent to `a.add(b)` and is not valid (the `Boolean` type does not have an `add` method taking a `Boolean` as parameter).

# Precedence
TODO

# Misc.
* `(,)` : method parameters
* `{,}` : block definition
* `=`   : assignment
* `=>`  : anonymous function definition
* `.`   : method call
* `?.`  : safe method call, see [sugar](Sugar)
* `@`   : class-scope shortcut, see [sugar](Sugar)
* `?`   : optional modifier, see [sugar](Sugar)
* `:`   : identity function, see [sugar](Sugar)


