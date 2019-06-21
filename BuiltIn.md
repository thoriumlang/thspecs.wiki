# (draft) Types
```
type Object {
  hash() : Integer;
  str() : String;
  is(Type) : Boolean;
  eq(Object) : Boolean;
  match(Object) : Boolean;
}

type Type : Object {
}

type Class : Object {
}
```

# (draft) Classes
```
class None {
  hash() { return 0; }
  str() { return "None#0"; }
  eq(Object o) { return o.eq(None()); }
  is(Type t) { return ...; }
  match(?) { return ...; }
}
```