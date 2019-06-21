# (draft) Types
```
type Type {
  
}

type Object : Type {
  hash() : Integer;
  str() : String;
  is(Type) : Boolean;
  eq(Object) : Boolean;
  match(Object) : Boolean;
}

type Class : Object {
}
```

# (draft) Classes
```
class None {
  hash() { return 0; }
  str() { return "None#0"; }
  eq(Object o) { return false; }
  is(Type t) { return ...; }
  match(?) { return ...; }
}

class Any {
  hash() { return 0; }
  str() { return "Any#0"; }
  eq(Object o) { return false; }
  is(Type t) { return ...; }
  match(?) { return ...; }
}
```