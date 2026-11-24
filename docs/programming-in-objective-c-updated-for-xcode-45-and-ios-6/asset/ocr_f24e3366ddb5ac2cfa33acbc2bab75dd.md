# 126 Chapter 6: Making Decisions

actually proceeds as follows: The relational expression number < 0 is evaluated. If the condition is satisfied—that is, if number is less than zero—the value of the expression is 1; otherwise, its value is 0.

The if statement tests the result of the expression evaluation. If the result is nonzero, the statement that immediately follows is executed; otherwise, the statement is skipped.

The preceding discussion also applies to the evaluation of conditions inside the for, while, and do statements. Evaluation of compound relational expressions such as in the following statement also proceeds as outlined previously:

```
while ( char == 'e' && count < 80 )
```

If both specified conditions are valid, the result is 1, but if either condition is not valid, the result of the evaluation is 0. The results of evaluation are then checked. If the result is 0, the while loop terminates; otherwise, it continues.

Returning to Program 6.10 and the notion of flags, it is perfectly valid in Objective-C to test whether the value of a flag is TRUE using an expression such as this one:

```
if ( isPrime )
```

This expression is equivalent to the following:

```
if ( isPrime == 0 )
```

To easily test whether the value of a flag is FALSE, you use the logical negation operator, !. In the expression that follows, the logical negation operator is used to test whether the value of isPrime is FALSE (read this statement as “if not isPrime”):

```
if ( !isPrime )
```

In general, an expression such as this one negates the logical value of expression:

```
! expression
```

So if expression is 0, the logical negation operator produces a 1. And if the result of the evaluation of expression is nonzero, the negation operator yields a 0.

The logical negation operator can be used to easily flip the value of a flag, as in the following expression:

```
my_move = !my_move;
```

As you might expect, this operator has the same precedence as the unary minus operator, which means that it has higher precedence than all binary arithmetic operators and all relational operators. To test whether the value of a variable x is not less than the value of a variable y, such as in

```
! ( x < y )
```

the parentheses are required to ensure proper evaluation of the expression. Of course, you could have equivalently expressed the previous statement as follows:

```
x >= y
```