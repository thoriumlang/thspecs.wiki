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
}
```
See [Methods](Methods) for more information about how to implement them.

A class cannot inherit code from another class, only it's type (i.e. public methods).