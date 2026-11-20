> **Error-Prevention Tip 5.12**
> 
> Assignment (=) expressions generally should not be used in conditions. Every condition must result in a boolean value; otherwise, a compilation error occurs. In a condition, an assignment will compile only if a boolean expression is assigned to a boolean variable.

# ## 5.9.5 Boolean Logical Exclusive OR (^)

A simple condition containing the boolean logical exclusive OR (^) operator is true _if and only if_ one of its operands is true and the other is false. If both are true or both are false, the entire condition is false. Figure 5.17 is a truth table for the boolean logical exclusive OR operator (^). This operator is guaranteed to evaluate _both_ of its operands.

| expression1 | expression2 | expression1 ^ expression2 |
|---|---|---|
| false | false | false |
| false | true | true |
| true | false | true |
| true | true | false |

**Fig. 5.17** | ^ (boolean logical exclusive OR) operator truth table.

# ## 5.9.6 Logical Negation (!) Operator

The ! (logical NOT, also called logical negation or logical complement) operator "reverses" the meaning of a condition. Unlike the logical operators &&, ||, & and ^, which are **_binary_** operators that combine two conditions, the logical negation operator is a **_unary_** operator that has only one condition as an operand. The operator is placed before a condition to choose a path of execution if the original condition (without the logical negation operator) is false, as in the program segment

```
```java
if ( ! ( grade == sentinelValue ) ) {
    System.out.printf("The next grade is %d\n", grade);
}
```
```

which executes the printf call only if grade is not equal to sentinelValue. The parentheses around the condition grade == sentinelValue are needed because the logical negation operator has a **_higher_** precedence than the equality operator.

In most cases, you can avoid using logical negation by expressing the condition differently with an appropriate relational or equality operator. For example, the previous statement may also be written as follows:

```
```java
if ( grade != sentinelValue ) {
    System.out.printf("The next grade is %d\n", grade);
}
```
```

This flexibility can help you express a condition in a more convenient manner. Figure 5.18 is a truth table for the logical negation operator.