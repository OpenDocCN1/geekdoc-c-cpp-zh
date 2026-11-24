# Example

| simple form | special form |
|---|---|
| a = a+b; | a += b; |
| a = a+1; | a += 1; |
| a = a-b; | a -= b; |
| a = a-2; | a -= 2; |
| a = a*b; | a *= b; |
| a = a*(b+c); | a*= b+c; |
| a = a/b; | a /= b; |
| a = a/2; | a /= 2; |
| d = d - (a+b); | d -= a+b |

The assignment operators =, +=, -=, *=, /=, %=, have the same precedence or priority, but they all have a much lower priority or precedence than the arithmetic operators. Therefore, the arithmetic operations will be carried out first, before they are used to assign the values.

# SUMMARY

We had briefly discussed in Chapter 3 the six types of tokens. We already used the arithmetic operators, relational and logical operators. In this chapter formal definitions of operators and expressions have been studied.

Expressions are formed using operands and operators. The operands are the variables and constants. Variables and constants of all types, namely int, float, char in their different forms can be used in the expressions. Binary operators require two operands, while unary operators operate on a single operand. Examples of unary operators are the increment and decrement operators and the ! operator. The increment and decrement operators can be expressed in the prefix notation as ++x or in postfix notation as x++. Although when they stand alone the effect of the operation is the same, when used along with other operands they are not. For instance, c = x++; will assign to c the initial value of x, before x is incremented. c = ++x; will result in x getting incremented before being assigned to c.

The relational and logical operators are used to check whether an expression is true or false. A non-zero integer value is treated as true and zero is treated as false. Arithmetic expressions have precedence over relational and logical operators. In some cases the assignment expression can be written in a special form.

For instance, a = a*(b+c) can be written as a* = b+c. In the conventional form, b+c has to be enclosed in parentheses as indicated, since + has a lower precedence over *. If the parentheses are not used the expression a = a* b+c will become equivalent to ab+c, which was not desired. However, in the later expression, since * = has a lower precedence than + (arithmetic operators), the meaning does not get changed even without parentheses. The user may deploy whatever form is convenient, but should be aware of the presence of another form for assignment statements.