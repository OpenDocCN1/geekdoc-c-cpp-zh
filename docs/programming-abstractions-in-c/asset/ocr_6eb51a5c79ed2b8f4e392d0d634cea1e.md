subtraction. The precedence of the unary and binary versions of an operator are different and are listed separately in the precedence table.

If two operators have the same precedence, they are applied in the order specified by their associativity, which indicates whether that operator groups to the left or to the right. Most operators in C++ are left-associative, which means that the leftmost operator is evaluated first. A few operators—most notably the assignment operator discussed in its own section later in this chapter—are right-associative, which mean that they group from right to left. The associativity for each operator appears in Table 1-4.

The quadratic formula illustrates the importance of paying attention to precedence and associativity rules. Consider what would happen if you wrote the expression without the parentheses around 2 * a, as follows:

```
(-b + sqrt(b * b - 4 * a * c)) / 2 * a
```

![](bbox=[0.72, 0.35, 0.78, 0.39])

Without the parentheses, the division operator would be performed first because / and * have the same precedence and associate to the left. This example illustrates the use of the bug icon to mark code that is intentionally incorrect to make sure that you don't copy it into your own programs.

# Mixing types in an expression

In C++, you can write an expression that includes values of different numeric types. If C++ encounters an operator whose operands are of different types, the compiler automatically converts the operands to a common type by choosing the type that appears closest to the top of the hierarchy in Table 1-5. The result of applying the operation is always that of the arguments after any conversions are applied. This convention ensures that the result of the computation is as precise as possible.

| Type | |
| --- | --- |
| long double | most precise |
| double | |
| float | |
| unsigned long | |
| long | |
| unsigned int | |
| int | |
| unsigned short | |
| short | |
| char | least precise |