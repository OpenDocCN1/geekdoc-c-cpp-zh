+   Converting between pointer types when the left-hand target type is upward compatible with the right-hand target type. See Chapter 23 [Compatible Types], page 153.

These type conversions occur automatically in certain contexts, which are:

+   An assignment converts the type of the right-hand expression to the type wanted by the left-hand expression. For example,

```
```
double i;
i = 5;
```
```

converts 5 to double.

+   A function call, when the function specifies the type for that argument, converts the argument value to that type. For example,

```
```
void foo (double);
foo (5);
```
```

converts 5 to double.

+   A return statement converts the specified value to the type that the function is declared to return. For example,

```
```
double
foo ()
{
  return 5;
}
```
```

also converts 5 to double.

In all three contexts, if the conversion is impossible, that constitutes an error.

# 24.3 Argument Promotions

When a function’s definition or declaration does not specify the type of an argument, that argument is passed without conversion in whatever type it has, with these exceptions:

+   Some narrow numeric values are promoted to a wider type. If the expression is a narrow integer, such as char or short, the call converts it automatically to int (see Section 11.1 [Integer Types], page 46).1

In this example, the expression c is passed as an int:

```
```
char c = '$';
printf ("Character c is '%c'\n", c);
```
```

+   If the expression has type float, the call converts it automatically to double.

+   An array as argument is converted to a pointer to its zeroth element.

+   A function name as argument is converted to a pointer to that function.

1 On an embedded controller where char or short is the same width as int, unsigned char or unsigned short promotes to unsigned int, but that never occurs in GNU C on real computers.