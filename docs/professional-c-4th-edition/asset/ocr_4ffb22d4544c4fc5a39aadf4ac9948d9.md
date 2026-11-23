# # Operators

What good is a variable if you don't have a way to change it? The following table shows the most common operators used in C++ and sample code that makes use of them. Note that operators in C++ can be binary (operate on two expressions), unary (operate on a single expression), or even ternary (operate on three expressions). There is only one ternary operator in C++, and it is explained in the “Conditional Statements” section later in this chapter.

| OPERATOR | DESCRIPTION | USAGE |
| :--- | :--- | :--- |
| = | Binary operator to assign the value on the right to the expression on the left | `int i;`<br>`i = 3;`<br>`int j;`<br>`j = i;` |
| ! | Unary operator to complement the true/false (non-0/0) status of an expression | `bool b1 = !true;`<br>`bool1 b2 = !b1;` |
| + | Binary operator for addition | `int i = 3 + 2;`<br>`int j = i + 5;`<br>`int k = i + j;` |
| - * / | Binary operators for subtraction, multiplication, and division | `int i = 5 - 1;`<br>`int j = 5 * 2;`<br>`int k = j / i;` |
| % | Binary operator for the remainder of a division operation. This is also referred to as the `mod` or `modulo` operator. | `int remainder = 5 % 2;` |
| ++ | Unary operator to increment an expression by 1. If the operator occurs after the expression, or post-increment, the result of the expression is the unincremented value. If the operator occurs before the expression, or pre-increment, the result of the expression is the new value. | `i++;`<br>`++i;` |
| -- | Unary operator to decrement an expression by 1 | `i--;`<br>`--i;` |
| += | Shorthand syntax for `i = i + j` | `i += j;` |
| -= *= /= %= | Shorthand syntax for `i = i - j;`<br>`i = i * j;`<br>`i = i / j;`<br>`i = i % j;` | `i -= j;`<br>`i *= j;`<br>`i /= j;`<br>`i %= j;` |