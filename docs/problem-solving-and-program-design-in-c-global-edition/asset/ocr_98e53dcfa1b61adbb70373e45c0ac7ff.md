# EXAMPLE 4.2

Expressions 1 to 4 below contain different operands and operators. Each expression's value is given in the corresponding comment, assuming x, y, and z are type double, flag is type int, and the variables have the values

| x | y | z | flag |
|---|---|---|---|
| 3.0 | 4.0 | 2.0 | 0 |

+   1. `!flag` ... `/* !0 is 1 (true) */`
+   2. `x + y / z <= 3.5` ... `/* 5.0 <= 3.5 is 0 (false) */`
+   3. `!flag || (y + z >= x - z)` ... `/* 1 || 1 is 1 (true) */`
+   4. `!(flag || (y + z >= x - z))` ... `/* !(0 || 1) is 0 (false) */`

Figure 4.1 shows the evaluation tree and step-by-step evaluation for expression 3.

# Short-Circuit Evaluation

Although Fig. 4.1 shows the evaluation of the entire logical expression, C evaluates only part of the expression. An expression of the form a || b must be true if a is true. Consequently, C stops evaluating the expression when it determines that the value of !flag is 1 (true).

Similarly, an expression of the form a && b must be false if a is false, so C would stop evaluating such an expression if its first operand evaluates to 0. This

# FIGURE 4.1 Evaluation Tree and Step-by-Step Evaluation for !flag || (y + z >= x - z)

![](bbox=[0.28, 0.58, 0.9, 0.9])