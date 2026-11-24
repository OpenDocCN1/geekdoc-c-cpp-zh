# # Constant Expressions

A constant expression is an expression in which each of the terms is a constant value. Constant expressions are required in the following situations:

+   1. As the value after a case in a switch statement
+   2. For specifying the size of an array
+   3. For assigning a value to an enumeration identifier
+   4. For specifying the bit field size in a structure definition
+   5. For assigning initial values to external or static variables
+   6. For specifying initial values to global variables
+   7. As the expression following the #if in a #if preprocessor statement

In the first four cases, the constant expression must consist of integer constants, character constants, enumeration constants, and sizeof expressions. The only operators that can be used are the arithmetic operators, bitwise operators, relational operators, conditional expression operator, and type cast operator.

In the fifth and sixth cases, in addition to the rules cited earlier, the address operator can be implicitly or explicitly used. However, it can be applied only to external or static variables or functions. So, for example, the expression

```
&x + 10
```

would be a valid constant expression, provided that x is an external or static variable. Furthermore, the expression

```
&a[10] - 5
```

is a valid constant expression if a is an external or static array. Finally, because &a[0] is equivalent to the expression a

```
a + sizeof (char) * 100
```

is also a valid constant expression.

For the last situation that requires a constant expression (after the #if), the rules are the same as for the first four cases, except the sizeof operator, enumeration constants, and type cast operator cannot be used. However, the special defined operator is permitted (see the section “The #if Directive”).