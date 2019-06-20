# Operators
Thorium defines several operators that are automatically mapped to [methods](Methods) with a specific signature and provides a user friendly way to use them (understand: syntactic sugar). Using these operators has the same effect as calling the corresponding method and every class is free to implement any of these method with the behavior they want. There are two types of operators:
* monadic operators
* binary operators

## Monadic operators
Monadic operators are all prefix operators, i.e. they are placed on then left of their operand. The monadic operators and the method they correspond to are:
* `!` : `not()`
* `$` : `str()`

`a = !b` is then a syntactic sugar for `a = b.not()`. This means than `b`'s type must declare a method named `not` that takes no parameters and returning a value of whatever type it wants (`a` will be of that return type).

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

`c = a > b` is then a syntactic sugar for `a.gt(b)`.  This means than `a`'s type must declare a method named `gt` that takes a single parameters of `b`'s type and returning a value of whatever type it wants (`c` will be of that return type).

# Example
Given these definitions:
```
type Boolean {
  not() : Boolean;
  and(Boolean) : Boolean;
}

a = true;
b = false;
```
* The expression `a && !b` is equivalent to `a.and(b.not())` and is valid;
* The expression `a + b` is equivalent to `a.add(b)` and is not valid (the `Boolean` type does not have an `add` method taking a `Boolean` as parameter).