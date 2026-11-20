# Order of Precedence

When more than one arithmetic operator is used in an expression, C++ uses the operator precedence rules to evaluate the expression. According to the order of precedence rules for arithmetic operators,

+   *, /, %

are at a higher level of precedence than

+   +, -

Note that the operators *, /, and % have the same level of precedence. Similarly, the operators + and - have the same level of precedence.

When operators have the same level of precedence, the operations are performed from left to right. To avoid confusion, you can use parentheses to group arithmetic expressions. For example, using the order of precedence rules,

```
3 * 7 - 6 + 2 * 5 / 4 + 6
```

means the following:

```
= ((3 * 7) - 6) + ((2 * 5) / 4 )) + 6
= ((21 - 6) + (10 / 4)) + 6       (Evaluate *)
= ((21 - 6) + 2) + 6              (Evaluate /. Note that this is an integer division.)
= (15 + 2) + 6                    (Evaluate -)
= 17 + 6                          (Evaluate first +)
= 23                              (Evaluate +)
```

Note that the use of parentheses in the above example clarifies the order of precedence. You can also use parentheses to override the order of precedence rules.

Because arithmetic operators, using the precedence rules, are evaluated from left to right, unless parentheses are present, the **associativity** of the arithmetic operators is said to be from left to right.

(Character Arithmetic) Because the char data type is also an integral data type, C++ allows you to perform arithmetic operations on char data. However, you should use this ability carefully. There is a difference between the character '8' and the integer 8. The integer value of 8 is 8. The integer value of '8' is 56, which is the ASCII collating sequence of the character '8'.

When evaluating arithmetic expressions, 8 + 7 = 15; '8' + '7' = 56 + 55, which yields 111; and '8' + 7 = 56 + 7, which yields 63. Furthermore, because '8' * '7' = 56 * 55 = 3080 and the ASCII character set has only 128 values, '8' * '7' is undefined in the ASCII character data set.

These examples illustrate that many things can go wrong when you are performing character arithmetic. If you must employ them, use arithmetic operations on the char data type with caution.