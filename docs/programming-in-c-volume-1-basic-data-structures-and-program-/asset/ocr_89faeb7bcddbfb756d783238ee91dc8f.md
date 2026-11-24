In the last row for nontriangle, the ! sign is used for NOT, which yields the complement of its operand and is often called "logical complement" as well.

| triangle | Condition | C expression |
|---|---|---|
| Equilateral triangle | a==b && B && a==c | a==b && a==c |
| Isosceles triangle | a==b OR a==c OR b==c | a==b || a==c || b==c |
| Ordinary triangle | a+b>c AND a+c>b AND b+c>a | a+b>c && a+c>b && b+c>a |
| Non-triangle | Doesn't satisfy conditions of ordinary triangle | !(a+b>c && a+c>b && b+c>a) |

Figure 3.64: Classifications of triangles and their C expressions.

# Example 3.15 Classify a character

Given a character from keyboard input, store it into character variable c and determine whether it is a number, an uppercase letter or a lowercase letter.

# [Analysis]

According to the ASCII table, if the character is a number, c should be between character 0 and character 9, which can be written as conditional expressions shown in Figure 3.65. Note that c >= '0' and c <= '9' are two relational expressions. Only when both of them are met, namely they both yield true, can c be a number. Similarly, we can write out expressions for other cases.

| Class of character c | Condition | Expression |
|---|---|---|
| Number | c is between character 0 and 9 | c >= '0' && c <= '9' |
| Not a number | c is not between character 0 and 9 | !(c >= '0' && c <= '9') |
| Upper case letter | c is not between character A and Z | c >= 'A' && c <= 'Z' |
| Lower case letter | c is between character A and Z | c >= 'a' && c <= 'b' |

Figure 3.65: Classify a character.

# Example 3.16 Determine result of expression

Let int x = 1, y = 1, z = 1. What are the values of x, y and z after executing operation ++x || ++y && ++z?

# [Analysis]

There are operators of more than one type with different precedences. We should refer to a manual if we cannot recall their precedence. A better way is to use parentheses to express logical relations described in the problem when programming. First, we evaluate the expression to the left of OR, namely ++x. The result is 2 and will be used as one operand of OR. In C, nonzero values are treated as "true", represented by "TRUE" in the figure. As OR yields true if one of the operands is true, we no longer need to evaluate the expression to its right. Similarly, the && operator yields false, if one of the operands is false. Omitting evaluation like this is often called a side effect of logical operators. Thus, we need to use them carefully when programming.