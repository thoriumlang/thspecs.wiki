Here is how to implement a method:
```
identity(Integer i) {
  return i;
}
```
As you can see, there is no return type. This is because we can infer what the returns type is from what is returned. If we want to force it and fail if one return statement returns an unexpected type, we can do it like so:
```
identity(Integer i) : Integer {
  return i;
}
```

An alternative way is to assign it to a constant:
```
identity = (Integer i) -> i;
identity : Integer = (Integer i) -> i;
```

Method are always implemented within a [Class](Class). They have different visibility:
* `private`: (default) the method is only visible within its enclosing [Class](Class);
* `public`: the method is visible from anywhere;
* `namespace`: the method is visible from anywhere in (or below) its [Namespace](Namespace).