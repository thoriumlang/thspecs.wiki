# Introduction
A type is the public signature every [class](Classes) exposes. There is no class without type, there is no [variable](Variables) without type.
 
# Definition
To create a new type, use the `type` keyword:
```
type Integer {
  add(other: Integer): Integer;
}

type Float {
  add(other: Float): Float;
}
```
We create two types, `Float` and `Integer`. `Float` declares a method `add` that takes a `Float` as its only parameter and returns a `Float`.

# Visibility
Types can have different visibility:
* `namespace`: (default) the type is only visible within its enclosing [namespace](Namespaces);
* `public`: the type is visible from anywhere.

# Subtypes
One can create a new type based on existing types. There are two ways of combining types to create new ones: intersection and union.

## Union
Using union (`&`), the subtype gets everything from the supertypes. Union looks like interfaces multiple inheritance in Java:
```
type Number: Integer & Float {
  eq(other: Number): Boolean;
}
```
`Number` gets `add(other: Float)`, `add(other: Integer)` and `eq(other: Number)`. Think of it as "a number is both an integer and a float", hence the and-looking symbol `&`.

## Intersection
With intersection (`|`), the subtype only gets the common parts of the supertypes:
```
type Number: Integer | Float {
  float(): Float;
  integer(): Integer;
}
```
Here, only `float()` and `integer()` are defined for type `Number`. Obviously this does not seem very useful and probably isn't. It makes sense in the context of inferred or return types. For instance, the return type of a [method](Methods) that returns sometimes a `Float` and sometimes an `Integer` would be `Float | Integer`. Think of it as "the value is either a float or an integer", hence the or-looking symbol `|`.

# Built-in types
See [built-in](BuiltIn).
