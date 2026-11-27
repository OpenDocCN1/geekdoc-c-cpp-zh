below, `list` is an instance of the `numlist` class:

`list[25]`

Rewrite this expression to explicitly call the function that overloads the [] operator.

11.27 When overloading a binary operator such as + or - as an instance member function of a class, what object is passed into the operator function's parameter?

11.28 Explain why overloaded prefix and postfix ++ and -- operator functions should return a value.

11.29 How does C++ tell the difference between an overloaded prefix and postfix ++ or -- operator function?

11.30 Overload the function call operator () (i.e., `int &`) for the `IntArray` class of Program 11-13 to return the sum of all array entries in positions 0 through j.

# 11.7 Type Conversion Operators

CONCEPT: Special operator functions may be written to convert a class object to any other type.

As you've already seen, operator functions allow classes to work more like built-in data types. Another capability that operator functions can give classes is automatic type conversion.

Data type conversion happens "behind the scenes" with the built-in data types. For instance, suppose a program uses the following variables:

```
int i;
double d;
```