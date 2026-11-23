# # Using addresses as data values

In C++, any expression that refers to an internal memory location capable of storing data is called an **_lvalue_** (pronounced "ell-value"). The _l_ at the beginning of _lvalue_ comes from the observation that lvalues can appear on the left side of an assignment statement in C++. For example, simple variables are lvalues because you can write a statement like

```
x = 1.0 ;
```

Many values in C++, however, are not lvalues. For example, constants are not lvalues because a constant cannot be changed. Similarly, although the result of an arithmetic expression is a value, it is not an lvalue, because you cannot assign a new value to the result of an arithmetic expression.

The following properties apply to lvalues in C++:

+   - Every lvalue is stored somewhere in memory and therefore has an address.
+   - Once it has been declared, the address of an lvalue never changes, even though the contents of those memory locations may change.
+   - The address of an lvalue is a pointer value, which can be stored in memory and manipulated as data.

# # Declaring pointer variables

As with all other variables in C++, you must declare pointer variables before you use them. To declare a variable as a pointer, all you need to do is add an asterisk (*) before the variable name in the declaration. For example, the line

```
int *p;
```

declares p to be of the conceptual type pointer-to-int. Similarly, the line

```
char *cptr;
```

declares cptr to be of type pointer-to-char. These two types—pointer-to-int and pointer-to-char—are distinct in C++, even though each of them is represented internally as an address. To use the value at that address, the compiler needs to know how to interpret it and therefore requires that its type be specified explicitly. The value at the address specified by a pointer is called its **target**. The type of that target value is called the **base type** for the pointer. Thus, the type pointer-to-int has **int** as its base type.

It is important to note that the asterisk symbol used to indicate that a variable is a pointer belongs syntactically with the variable name and not with the base type. If