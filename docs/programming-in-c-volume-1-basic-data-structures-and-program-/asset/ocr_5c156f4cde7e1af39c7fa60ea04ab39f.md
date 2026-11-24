# 3.7 Logical operations

# 3.7.1 Relational operations

In the price-guessing game, after a participant makes a guess, the host responds with “too high,” “too low,” or “exactly.” The relation between the guess and actual price can be obtained by comparison, which is one of “larger than,” “smaller than,” and “equal to.” Such a comparison yields either true or false.

Let the participant’s guess be value and the actual price be ¥1680. We can write the following relational expressions in C as shown in Figure 3.57. The results of these comparisons can be represented by non-zero and zero.

![](bbox=[0.4, 0.32, 0.65, 0.38])

| Comparison of value and 1680 | Possible case | Representation | Possible result | Representation |
|---|---|---|---|---|
| | value is greater than 1680 | value>1680 | Met | Non-zero value |
| | value is less than 1680 | value<1680 | | |
| | value is equal to 1680 | value==1680 | Not met | 0 |

Figure 3.57: Relational operation in the price-guessing game.

“Relational operations” are in fact “comparison operations,” which compare two data and determine whether certain relation holds between them. Relational expressions are obtained by connecting operands with relational operators as shown in Figure 3.58.

Relational operation
A relational operation compares two numbers and determines whether they satisfy a given condition. If the condition is met, the operation yields true, which is represented bya non-zero value; otherwise it yields false, which is represented by zero.

Relational expression
A relational expression is a statement that connects two operands (constants, variables or expressions) using relational operators and execute relational operations.

Figure 3.58: Relational operations and relational expressions.

Relational operators in C are shown in Figure 3.59. Some of them deviate from their mathematical representations due to keyboard limitations. Readers should also