# Introduction
This page summarizes the different syntactic sugar thorium proposes.

## `@` Class-scope shortcut
`@something` is expanded to `this.something`.

## `?` Optional modifier
Denotes an optional type: the type `Integer?` is expanded to `Integer | None`.

## `.?` Safe method call
`r = v.?f();` is expanded to
```
r = Case(v)
      .when(None, none)
      .otherwise(x => x.f());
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