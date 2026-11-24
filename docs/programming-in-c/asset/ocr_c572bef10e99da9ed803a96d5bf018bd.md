# TYPE MODIFIERS

Type modifiers are not new to us. They are nothing but extensions of basic types. We have studied various data types. We know that there are four basic data types as given below:

char   int   float   void

The basic data types could be modified. A summary of all modified data types is given below:

| Basic data type | Modified | No. of bytes occupied |
|---|---|---|
| char | signed char | 1 |
| | unsigned char | 1 |
| int | short | 2 |
| | unsigned int | <=4 |
| | long | 4 |
| | long unsigned | 4 |
| float | double | 8 |
| | long double | <=12 |

We have discussed these modifiers and how their ranges get affected by modifying the basic data types.

# TYPE CONVERSION

We have been declaring the data types of all constants and variables used in a program, before their use. In various expressions, we used operands of the same type. If the operands are of different types, the compiler does the conversion. For instance, if p is an integer and b is a float, what happens when we multiply p and b? The rules for conversion when different data types are encountered in an expression are described below.

# Arithmetic Conversion

+   (a) If one of the operands is a long double, the other will be converted to a long double.
+   (b) else if one of the operands is a double, the other will be converted to a double.
+   (c) else if one of the operands is a float, the other will be converted to a float.

# Example 1

A part of a program is given below:

```
long double m;
int b;
```

In this case, if we use m and b as operands together in an expression, b will also be promoted to a long double.