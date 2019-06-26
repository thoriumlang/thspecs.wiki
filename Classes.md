# Introduction
A class is an implementation of a [type](Types):
```
type Post {
  title(): String;
}
class BlogPost: Post {
  ...
}
```
Here, `BlogPost` is of type `Post` and must implement all its methods.

To implement a method:
```
class BlogPost: Post {
  title() {
    return title;
  }
  text() {
    return text;
  }
}
```
See [Methods](Methods) for more information about how to implement them.

# Visibility
Classes can have different visibility:
* `private`: (default) the class is only visible within its enclosing [namespace](Namespaces);
* `public`: the class is visible from anywhere.

# Automatic types
When declaring a class, an automatic type with the same name is created. This automatic type contains all the non-private method of the class it derives from, with the same visibility.

This means that the `BlogPost` class defined above implements an automatic type `BlogPost` with the methods `title()` and `text()`.

# Class inheritance
A class can not inherit code from another class, only it's type (i.e. non-private methods). This means that the following is valid and forces the implementation to implement all non-private method from `BlogPost` with at least the same visibility (a `namespace` method can be implemented as a `public` one):
```
class CachedBlogPost: BlogPost {
  title() { ... }
  text() { ... }
}
```

# Constructor
As for Java, a constructor method can be implemented: it has the same name as the class and its visibility can be `private`, `namespace` or `public`:
```
class BlogPost: Post {
  BlogPost() { ... }
  title() { ... }
}
```

A constructor without boby assigns all its parameters to class attributes, by name.
```
BlogPost(title: String, content: String);
```
is equivalent to
```
BlogPost(title: String, content: String) {
  this.title = title;
  this.content = content;
}
```

# Instantiating
To instantiate a class there is no keyword. Only call its constructor as such:
```
post = BlogPost();
```
this creates a new instance of `BlogPost`.

# Anonymous classes
Similarly to automatic types, one can create automatic classes (aka anonymous classes). To to so, one have to instantiate a type:
```
post = Post {
  title() { ... }
}();
```
Remember, you have to implement all methods from the instantiates type. As class inheritance is not supported, this means that while instantiate an anonymous class from a automatic type is valid, one have to implement all its methods:
```
post = BlogPost {
  title() { ... }
  text() { ... }
}();
```

Of course, constructors are available to anonymous classes as well and are used as such:
```
post = Post {
  Post(title: String) { ... }
  title() { ... }
}(title);
```

# (draft) Default methods
Every class automatically implements the [built-in](BuiltIn) `Object` type. Its methods are defined as follow:
* `hash()`: returns the object's hash code;
* `str()`: returns the class name, followed by a "#", followed by the result of `hash()`. For instance: `BlogPost#87364`;
* `is(Type)` returns `true` if the object implements the provided type;
* `eq(Object)` returns `true` if both objects are the same object;
* `match(Object)` returns `true` if the provided parameter (`p`) implements type `Type` (i.e. if `p.is(Type)` returns `true`) and if the object `o` implements that type (i.e. if `o.is(p)` returns `true`).

