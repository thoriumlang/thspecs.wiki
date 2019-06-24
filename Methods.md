# Introduction
Nothing much to say. Methods work in a similar way as in Java, for instance. They have a signature, which consist of the type of parameters they take and the type of the return value they provide.

Unlike Java, there is no "void" methods: every method must return something, even if that something is implicit and is a "void value".

# Implementation
Here is how to implement a method:
```
identity(i: Integer) {
  return i;
}
```
As you can see, there is no return type. This is because we can infer what the returns type is from what is returned. If we want to force it and fail if one return statement returns an unexpected type, we can do it like so:
```
identity(i: Integer): Integer {
  return i;
}
```

If the method's body only consists of one statement (as for the `identity` method above), the definition can be rewritten as:
```
identity(i: Integer): Integer => i;
identity(i: Integer) => i;
```
The `=> $` is expanded to `{ return $; }`.

An alternative way is to assign it to a constant:
```
identity = (i: Integer) => i;
identity: Integer = (i: Integer) => i;
```

To sum up, all the following are identical:
```
identity(i: Integer) : Integer {
  return i;
}

identity(i: Integer) {
  return i;
}

identity(i: Integer): Integer => i;

identity(i: Integer) => i;

identity = (i: Integer) => i;

identity: Integer = (i: Integer) => i;
```

# Unused parameter
If you don't want to use one of the method's parameter, you can use the `_` reserved keyword as a placeholder. For instance:
```
multiplyByZero(_: Integer) {
  return 0;
}
```
You can use as many `_` as you want in a method's signature.

# Visibility
Method are always implemented within a [Class](Class). They have different visibility:
* `private`: (default) the method is only visible within its enclosing [class](Class);
* `public`: the method is visible from anywhere;
* `namespace`: the method is visible from anywhere in (or below) its [namespace](Namespace).