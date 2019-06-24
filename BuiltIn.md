# (draft) Types
```
type Object {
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
class Type {
  hash() => ...
  str() => type's name
  eq(Object o) => o is of type Type and o == this
  is(Type t) => ...
  match(?) => ...
}

class None {
  hash() => 0;
  str() => "None#0";
  eq(Object o) => o == none;
  is(Type t) => t == None || t == Object;
  match(?) => ...;
}
```

# (draft) Constants
* `true`
* `false`
* `none`