```
type Integer {
  add(Integer) : Integer;
}

type Float {
  add(Float) : Float;
}

type Number : Integer | Float {
  float() : Float;
  integer() : Integer;
}
```