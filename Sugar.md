# Introduction
This page summarizes the different syntactic sugar thorium proposes.

## `@` Class-scope shortcut
`@something` is expanded to `this.something`.

## `?` Optional modifier
Denotes an optional type: the type `Integer?` is expanded to `Integer | None`.

## `?.` Safe method call
`r = v?.f();` is expanded to
```
r = Case(v)
      .when(None, none)
      .otherwise(x => x.f());
```
Note that the `?`prefix works also for all [operators](Operators). Here are some examples:
```
r1 = a ?+ b;
r2 = ?!a;
```
become
```
r1 = Case(a)
       .when(None, none)
       .otherwise(x => x + b);
r2 = Case(a)
       .when(None, none)
       .otherwise(x -> !x);
```

## `.*` Multi method call
`r = a .* str();` is expanded to
```
r = a *. (e => e.str());
```
which, in turn, is:
```
r = a.foreach(e => e.str());
```