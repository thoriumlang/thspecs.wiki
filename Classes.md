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

# Attributes
Attributes are class variables. They work almost the same way as [method](Methods] variables, with some properties:
* they are always private;
* the type is mandatory;
* they can be annotated with the `delegate` [keyword](Keywords): any unimplemented method that is present in any of the class's types will be dispatched to it;
* `val` (i.e. constants) might not be initialized when declared. In that case a constructor must set a value.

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

That being said, you can achieve a kind of inheritance using composition and the `delegate` keyword:
```
class PositiveInteger: Integer {
  i: Integer delegate *;
  PositiveInteger(i: Integer);
}
```
Here, all methods from in the `Integer` interface that `PositiveInteger` must implement but for which it does not provide any implementation, and that are implemented by `i` will be forwarded to `i`.

# Constructor
As for Java, a constructor method can be implemented: it has the same name as the class and its visibility can be `private`, `namespace` or `public`:
```
class BlogPost: Post {
  BlogPost(title: String, content: String) { ... }
}
```

A constructor without body assigns all its parameters to class attributes, by name.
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
A constructor always returns a value of the type it constructs. This means that `X(...).is(X)` is always true, not matter what `X` is. This means as well, that constructor cannot return an error (see [Exceptions](Exceptions)). In case you need to perform check and return an error, you have to implement a "factory class":
```
BlogPost {
  title: String;
  content: String;
  protected BlogPost(title: String, content: String);
}

BlogPostFactory {
  public create(title: String, content: String): BlogPost? {
    return Case(title, content)
      .when(title, _ => title.empty(), Error("Title is empty"))
      .when(_, content => content.empty(), Error("Content is empty"))
      .otherwise(BlogPost(title, content));
  }
}

post = Case(BlogPostFactory().create(...))
         .when(Error, ...)
         .otherwise(p => ...);
```

# Instantiating
To instantiate a class there is no keyword. Only call its constructor as such:
```
post = BlogPost();
```
this creates a new instance of `BlogPost`.

# Anonymous classes
Similarly to automatic types, one can instanciate anonymous classes. To to so, one have to instantiate a type:
```
post = Post {
  title() { ... }
}();
```
Remember, you have to implement all methods from the instantiates type. As class inheritance is not supported, this means that while instantiate an anonymous class from a automatic type is valid, one have to implement all its methods, or to delegate them to one or several of its attributes:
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

# Default methods
Every class automatically implements the [built-in](BuiltIn) `Object` type.

# Singleton
When declaring a class, you can make it a singleton by adding the `singleton` modifier like so:
```
singleton class Universe {
  // ...
}
```
In that case, it is not allowed to implement a constructor with parameters. The only way to initialize the instance is to override the default no-args constructor.

Using the singleton class is the the exact same as a non-singleton one, except that you always get the same instance when using `Universe()`.