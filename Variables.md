# Introduction
Thorium supports two kind of "value holder": the variables and the constants. By default, a "value holder" is a constant. A variable or a constant cannot live outside of a [method](Methods) or a [class](Classes).

# Constants
The simplest way to declare a constant is with the following:
```
pi = 3.14;
```
Here, we declare a constant named `pi` with value `3.14` of type `Float` (it has been inferred from the value). The complete declaration would be:
```
val pi : Float = 3.14;
```
One could have defined it as `Number` as well (as `Number : Float & Integer`), but `String` would be invalid.

When declaring a constant, a value must be assigned, i.e. `val pi : Float;` is invalid.

A constant is always private to the scope in which it is declared, there is no visibility modifier.

# Variables
Variables behave and are declared the same way as constants, with two differences:
* the keyword to use to declare a variable is `var` and is mandatory;
* variables are not constant.

Some example are:
```
var age = 33;
age = 34;
var average : Float = 42;
average = 56.43;
```
Here, `age` is of type `Integer` and writing `age = 33.5` would be invalid.

On the other side, even though `average` would be inferred to `Integer`, the `Float` type forces it to be of type `Float`. Writing `var average = 42.0` would have the same effect.