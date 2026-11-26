```
inequality test: 1
365 > -24 test: 1
365 < -24 test: 0
365 >= -24 test: 1
365 <= -24 test: 0
```

```
Next run:
Enter two integers:
101
101
Equality test: 1
inequality test: 0
101 > 101 test: 0
101 < 101 test: 0
101 >= 101 test: 1
101 <= 101 test: 1
```

# Analysis

The program displays the binary results of the various operations, with the test result 0 indicating `false` and 1 indicating `true`. Note the output that occurs when the two supplied integers are identical. The operators `==`, `>=`, and `<=` produce identical results.

The fact that the output of equality and relational operators is binary makes these operators perfectly suited for use in statements that help in decision making and as loop condition expressions that ensure a loop executes only so long as the condition evaluates to `true`. You can learn more about conditional execution and loops in Lesson 6.

> **Note**
> The output of Listing 5.3 displays Boolean values containing `false` as 0. Those containing `true` are displayed as 1. From a compiler's point of view, an expression evaluates to `false` when it evaluates to 0. A check against `false` is a check against zero. An expression that evaluates to a nonzero value is evaluated as `true`.

# C++20 Three-Way Comparison Operator (<=>)

The three-way comparison operator is a modern addition to C++. Introduced formally in 2020, operator `<=>` compares two operands and reveals whether one is less than the other, whether one is greater than the other, or whether the two are equal to each other, as shown here:

```
Type var1 = value1, var2 = value2;
auto resultOfComparison = var1 <=> var2;
```