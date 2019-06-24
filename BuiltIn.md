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
  eq(o: Object) => o is of type Type and o == this
  is(t: Type) => ...
  match(?) => ...
}

class None {
  hash() => 0;
  str() => "None#0";
  eq(o: Object) => o == none;
  is(t: Type) => t == None || t == Object;
  match(?) => ...;
}
```

# (draft) Constants
* `true`
* `false`
* `none`