# Precedence Rules

Arithmetic expressions can be made up of many constants, variables, operators, and parentheses. In what order are the operations performed? For example, in the assignment statement

```
avgTemp = FREEZE_PT + BOIL_PT / 2.0;
```

is FREEZE_PT + BOIL_PT calculated first or is BOIL_PT / 2.0 calculated first?

The basic arithmetic operators (unary +, unary -, + for addition, - for subtraction, * for multiplication, / for division, and % for modulus) are ordered the same way mathematical operators are, according to precedence rules:

| Precedence Level | Operators |
| --- | --- |
| Highest precedence level: | Unary + Unary - |
| Middle level: | * / % |
| Lowest level: | + - |

Because division has higher precedence than addition, the expression in the example given earlier is implicitly parenthesized as

```
FREEZE_PT + (BOIL_PT / 2.0);
```

That is, we first divide BOIL_PT by 2.0 and then add FREEZE_PT to the result.

You can change the order of evaluation by using parentheses. In the statement

```
avgTemp = (FREEZE_PT + BOIL_PT) / 2.0;
```

FREEZE_PT and BOIL_PT are added first, and then their sum is divided by 2.0. We evaluate subexpressions in parentheses first and then follow the precedence of the operators.

When an arithmetic expression has several binary operators with the same precedence, their grouping order (or associativity) is from left to right. The expression

```
int1 - int2 + int3
```

means (int1 - int2) + int3, not int1 - (int2 + int3). As another example, we would use the expression

```
(float1 + float2) / float1 * 3.0
```

to evaluate the expression in parentheses first, then divide the sum by float1, and finally multiply the result by 3.0. Following are some more examples.

| Expression | Value |
| --- | --- |
| 10 / 2 * 3 | 15 |
| 10 % 3 - 4 / 2 | -1 |
| 5.0 * 2.0 / 4.0 * 2.0 | 5.0 |
| 5.0 * 2.0 / (4.0 * 2.0) | 1.25 |
| 5.0 + 2.0 / (4.0 * 2.0) | 5.25 |

In C++, all arithmetic operators (such as unary + and unary -) have right-to-left associativity. Although this fact may seem strange at first, it turns out to be the natural grouping order. For example, - - x means - (- x) rather than the meaningless (- -) x.

# Type Coercion and Type Casting

Integer values and floating-point values are stored differently inside a computer's memory. The pattern of bits that represents the constant 2 does not look at all like the pattern of