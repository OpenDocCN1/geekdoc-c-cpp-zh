# PRECEDENCE AND ASSOCIATIVITY OF ARITHMETIC OPERATIONS

3D Although most operators have left-to-right associativity, some operators have right-to-left associativity. Appendix C lists all operators in order of precedence and associativity.

When more than one arithmetic operator is included in an expression, then multiplication, division, and modulus operations always occur before addition or subtraction. Multiplication, division, and modulus are said to have higher arithmetic precedence; that is, they are performed first in an arithmetic statement with multiple operands. Addition and subtraction operations have lower precedence. When two operations with the same precedence appear in an arithmetic expression, the operations are carried out in order from either left to right or right to left based on their associativity—the rule that dictates the order in which an operator works with its operands. The associativity of arithmetic operations (if there are no parentheses in the expression) is from left to right.

When C++ evaluates a mixed arithmetic expression, the following steps occur:

+   1. The leftmost operation with the highest precedence (*, /, and %) is evaluated. If the data types of the operands on both sides of the operator are the same data type, the result is the same data type. If the operands are different data types, then C++ performs an implicit cast and the result is the same type as the one that occupies more memory.
+   2. Each subsequent *, /, or % operation is evaluated in the same manner from left to right.
+   3. The leftmost operation with the lower precedence (+ and -) is evaluated. If the data types of the operands on both sides of the operator are the same data type, the result is the same data type. If the operands are different data types, then C++ performs an implicit cast and the result is the same type as the one that occupies more memory.
+   4. Each subsequent + or - operation is evaluated in the same manner from left to right.

Table 2-1 contains several expressions and explains their evaluation.

| Expression | Value | Comments |
| :--- | :--- | :--- |
| 2 + 3 * 4.0 | 14.0 | 3 * 4.0 results in 12.0; then 2 + 12.0 results in 14.0 |
| 3 / 4 + 2.2 | 2.2 | The result of integer division 3 / 4 is 0 (not 0.75); then 0 + 2.2 produces 2.2 |
| 3.0 / 4 + 2.2 | 2.95 | The result of floating-point division 3.0 / 4 is 0.75; then 0.75 + 2.2 produces 2.95 |
| 3.0 * 1.1 / 2 | 1.65 | The multiplication result is 3.3; then the division result is 1.65 |
| 3 / 2 * 5 / 2 | 2 | The first integer division, 3 / 2, results in 1 (not 1.5); then 1 * 5 produces 5 and 5 / 2 results in 2 (not 2.5) |

All precedence rules can be overridden with appropriately placed parentheses. For example, the expression (2 + 3) * 4.0 results in 20.0 (not 14.0) because the expression within the parentheses is evaluated first, and 5 * 4.0 is 20.0.