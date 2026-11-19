(>=), less than or equals (<=), and not equals (!=). Note the double equals sign, which distinguishes the conditional equals operator from the assignment operator. Also, you will notice with regard to the four operators which involve the greater-than and the less-than signs that the arrow point of the operator always points to the operand that is tested for being the smaller.

The operands involved in conditional expressions may be variables, calls to functions which return a value, and properly formulated value-producing expressions. Basic conditional expressions have the general form:

```
operand-1 conditional-operator operand-2
```

where the operands must be of the same variable type or return-type. A conditional operand may be type-cast to make it conform to the type of the other operand in the conditional expression. Thus int values should be compared against other ints, floating-point values against other floating-point values, and double-precision values against other double-precision values. We shall also see that operands of the char (character) variable type can be compared with each other, and operands containing pointer data can be compared.

When comparing operands of types float and double, be careful not to test them with the equals (==) and not-equals (!=) operators because of the inherent inaccuracies of the translations back and forth between decimal and binary floating-point and double-precision values. Also, you should not compare such operands for greater-than-or-equals (>=) or less-than-or-equals (<=) if the closed boundary condition which would fall on the