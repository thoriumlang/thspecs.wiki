A class is an implementation of a [type](Types):
```
type Post {
  title() : String;
}
class BlogPost : Post {
  ...
}
```
Here, `BlogPost` is of type `Post` and must implement all it's methods.

To implement a method:
```
class BlogPost : Post {
  title() {
    return title;
  }
  text() {
    return text;
  }
}
```
See [Methods](Methods) for more information about how to implement them.

When declaring a class, an automatic type with same name is created. This automatic type contains all the public method of the class it derives from.

This means that the `BlogPost` class defined above implements an automatic type `BlogPost` with the methods `title()` and `text()`.

Note that a class cannot inherit code from another class, only it's type (i.e. public methods).