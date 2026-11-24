+   * Usual arithmetic conversions: These conversions are performed on the operands of a binary operator to bring them to a common type, which is then used as the type of the result:

+   1. If either operand is of type long double, the other is converted to long double. Otherwise, if either operand is double, the other is converted to double. Otherwise, if either operand is float, the other is converted to float. Otherwise, integral promotions are performed on both operands.

+   2. Then, if either operand is unsigned long, the other is converted to unsigned long. Otherwise, if one operand is a long int and the other is an unsigned int, then if a long int can represent all the values of an unsigned int, the unsigned int is converted to a long int; otherwise, both operands are converted to unsigned long int. Otherwise, if either operand is long, the other is converted to long. Otherwise, if either operand is unsigned, the other is converted to unsigned. Otherwise, both operands are int.

Obviously, it is best not to rely too much on complicated mixtures of types, so as to minimize the need for implicit conversions.

# A.5.2.3 User-defined conversions

In addition to the standard promotions and conversions, a programmer can define conversions for user-defined types. A constructor that takes a single argument defines a conversion from its argument type to its type. If the constructor is explicit (see §18.3.1), the conversion happens only when the programmer explicitly requires the conversion. Otherwise, the conversion can be implicit.

# A.5.3 Constant expressions

A constant expression is an expression that can be evaluated at compile time and involves only int operands. (That's a slight simplification, but good enough for most purposes.) For example:

```
const int a = 2*3;
const int b = a+3;
```

Constant expressions are required in a few places, such as array bounds, case labels, enumerator initializers, and int template arguments. For example:

```
int var = 7;
```