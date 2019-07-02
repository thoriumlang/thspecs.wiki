# (draft) Types
```
type Object {
  /**
   * Returns the hash code of the object.
   * Default implementation returns a random value based on memory address.
   */
  hash()        : Integer;

  /**
   * Returns a string representation of this object.
   * Default implementation returns a string with format Class#hash.
   */
  str()         : String;

  /**
   * Returns whether the object implements a given type.
   * Note: is(Object) always returns true.
   */
  is(t: Type)      : Boolean;

  /**
   * Returns whether the object is equal to another one.
   * Default implementation returns true when both object are physically the same (i.e. same instance).
   */
  eq(o: Object)    : Boolean;

  /**
   * Returns whether the object matches another one (the pattern). This is useful for pattern matching.
   * Default implementation returns true when
   * - the pattern is of type Type and this object implements it;
   * - the pattern is a function and applying it on this object returns true;
   * - the pattern is the same instance as this object.
   */
  match(o: Object) : Boolean;
}
```
Note that if `a.eq(b)` is true then `a.hash().eq(b.hash())` must be true as well.

```
type Class : Object {
}
```

# (draft) Classes
```
class Type {
  hash()           => #str()
  str()            => type's name
  eq(o: Object)    => default
  is(t: Type)      => default
  match(o: Object) => eq()
}

class None {
  hash()           => 0;
  str()            => "none";
  eq(o: Object)    => default
  is(t: Type)      => default
  match(o: Object) => Case(o)
                        .when(None, true)
                        .otherwise(false);
}
```

# (draft) Constants
* `true`
* `false`
* `none`