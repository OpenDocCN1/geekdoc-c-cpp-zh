```
>> format long
>> 2 * sin(1.4)
ans =
1.97089954976920

>> format short
>> 2 * sin(1.4)
ans =
1.9709
```

The `format` command can also be used to control the spacing between the MATLAB command or expression and the result; it can be either loose (the default) or compact.

```
>> format loose
>> 5^33
ans =
165
```

```
>> format compact
>> 5^33
ans =
165
>>
```

Particularly long expressions can be continued on the next line by typing three (or more) periods, which is the *continuation operator*, or the *ellipsis*. To do this, type part of the expression followed by an ellipsis, then hit the Enter key and continue typing the expression on the next line.

```
>> 3 + 55 - 62 + 4 - 5...
+ 22 - 1
ans =
16
```

# 1.4.2 Operators

There are, in general, two kinds of operators: *unary* operators, which operate on a single value, or *operand*, and *binary* operators, which operate on two values or operands. The symbol "-", for example, is both the unary operator for negation and the binary operator for subtraction.

Here are some of the common operators that can be used with numerical expressions.

+   + addition
+   - negation, subtraction
+   * multiplication
+   / division (divided by e.g. 10/5 is 2)
+   \ division (divided into e.g. 5\10 is 2)
+   ^ exponentiation (e.g. 5^2 is 25)