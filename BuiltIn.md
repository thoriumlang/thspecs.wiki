# (draft) Types
```
type Object {
  hash()        : Integer;
  str()         : String;
  is(Type)      : Boolean;
  eq(Object)    : Boolean;
  match(Object) : Boolean;
}

type Class : Object {
}
```

# (draft) Classes
```
class Type {
  hash()           => ...
  str()            => type's name
  eq(o: Object)    => o is of type Type and o == this
  is(t: Type)      => ...
  match(o: Object) => ...
}

class None {
  hash()           => 0;
  str()            => "none";
  eq(o: Object)    => o is the same as none
  is(t: Type)      => t == None || t == Object;
  match(o: Object) => Case(o)
                        .when(None, true)
                        .otherwise(false);
}
```

# (draft) Constants
* `true`
* `false`
* `none`