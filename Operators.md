# Operators
Thorium defines several operators that are automatically mapped to [methods](Methods) with a specific signature and provides a user friendly way to use them (understand: syntactic sugar). Using these operators has the same effect as calling the corresponding method and every class is free to implement any of these method with the behavior they want. There are two types of operators:
* monadic operators
* binary operators

## Monadic operators
Monadic operators are all prefix operators, i.e. they are placed on then left of their operand. The monadic operators and the method they correspond to are:
* `!` : `not()`
* `$` : `str()`

`a = !b` is then a syntactic sugar for `a = b.not()`.

## Binary operators
Monadic operators are all infix operators, i.e. are placed between their operands. The binary operators and the method they correspond to are:
* `>`   : `gt(.)`
* `>=`  : `ge(.)`
* `<`   : `lt(.)`
* `<=`  : `le(.)`
* `==`  : `eq(.)`
* `!=`  : `neq(.)`
* `<=>` : `cmp(.)`
* `+`   : `add(.)`
* `-`   : `sub(.)`
* `*`   : `mul(.)`
* `/`   : `div(.)`
* `%`   : `mod(.)`
* `^`   : `pow(.)`
* `&&`  : `and(.)`
* `!&`  : `nand(.)`
* `||`  : `or(.)`
* `!|`  : `nor(.)`
* `^^`  : `xor(.)`
* `..`  : `gen(.)`

`a > b` is then a syntactic sugar for `a.gt(b)`.