symbolic constant, that is, a named object to which you can't give a new value after it has been initialized. For example:

```
```cpp
const double pi = 3.14159;
pi = 7; // error: assignment to const
int v = 2*pi/it; // OK: we just read pi; we don't try to change it
```
```

Such constants are useful for keeping code readable. You might have recognized 3.14159 as an approximation for pi if you saw it in some code, but would you have recognized 299792458? Also, if someone asked you to change some code to use pi with the precision of 12 digits for your computation, you could search for 3.14 in your code, but if someone incautiously had used 227, you probably wouldn't find it. It would be much better just to change the definition of pi to use the more appropriate value:

```
```cpp
const double pi = 3.14159265359;
```
```

Consequently, we prefer not to use literals (except very obvious ones, such as 0 and 1) in most places in our code. Instead, we use constants with descriptive names. Non-obvious literals in code (outside const definitions) are derisively referred to as magic constants.

In some places, such as case labels (§4.4.1.3), C++ requires a constant expression, that is, an expression with an integer value composed exclusively of constants. For example:

```
```cpp
const int max = 17; // a literal is a constant expression
int val = 19;

max+2 // a constant expression (a const int plus a literal)
val+2 // not a constant expression: it uses a variable
```
```

And by the way, 299792458 is one of the fundamental constants of the universe: the speed of light in vacuum measured in meters per second. If you didn't instantly recognize that, why would you expect not to be confused and slowed down by other constants embedded in code? Avoid magic constants!

# 4.3.2 Operators

We just used the simplest operators. However, you will soon need more as you want to express more complex operations. Most operators are conventional, so we'll just explain them later as needed and you can look up details if and when you find a need. Here is a list of the most common operators: