To create a new type, use the `type` keyword:
```
type Integer {
  add(Integer) : Integer;
}

type Float {
  add(Float) : Float;
}
```
We create two types, `Float` and `Integer`. `Float` declares a method `add` that takes a `Float` as its only parameter and returns a `Float`.

One can create a new type based on existing types. There are two ways of combining types to create new ones: intersection and union.

Using union (`&`), the subtype gets everything from the supertypes. Union looks like interfaces multiple inheritance in Java:
```
type Number : Integer & Float {
  eq(Number) : Boolean;
}
```
`Number` gets `add(Float)`, `add(Integer)` and `eq(Number)`.

With intersection (`|`), the subtype only gets the common parts of the supertypes:
```
type Number : Integer | Float {
  float() : Float;
  integer() : Integer;
}
```
Here, only `float()` and `integer()` are defined for type `Number`.