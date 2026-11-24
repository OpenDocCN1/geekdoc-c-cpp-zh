When we began our discussions in this chapter, we noted that if the conditions specified inside the if statement are satisfied, the program statement that immediately followed is executed. But what exactly does satisfied mean? In the Objective-C language, satisfied means nonzero, and nothing more.Thus, the statement

```
if ( 100 )
    NSLog (@"This will always be printed." );
```

results in the execution of the NSLog statement because the condition in the if statement (in this case, simply the value 100) is nonzero and, therefore, is satisfied.

In each of the programs in this chapter, we used the notions of “nonzero means satisfied” and “zero means not satisfied.”This is because, whenever a relational expression is evaluated in Objective-C, it is given the value 1 if the expression is satisfied and 0 if the expression is not satisfied. So, evaluation of the statement

```
if ( number < 0 )
    number = -number;
```

actually proceeds as follows:The relational expression number < 0 is evaluated. If the condition is satisfied—that is, if number is less than 0—the value of the expression is 1; otherwise, its value is 0.

The if statement tests the result of the expression evaluation. If the result is nonzero, the statement that immediately follows is executed; otherwise, the statement is skipped.

The preceding discussion also applies to the evaluation of conditions inside the for, while, and do statements. Evaluation of compound relational expressions such as in the following statement also proceeds as outlined previously:

```
while ( char != 'e' && count != 80 )
```

If both specified conditions are valid, the result is 1, but if either condition is not valid, the result of the evaluation is 0. The results of the evaluation are then checked. If the result is 0, the while loop terminates; otherwise, it continues.

Returning to Program 6.10 and the notion of flags, it is perfectly valid in Objective-C to test whether the value of a flag is true using an expression such as this one:

```
if ( isPrime )
```

This expression is equivalent to the following:

```
if ( isPrime != 0 )
```

To easily test whether the value of a flag is false, you use the logical negation operator,

+   1. In the expression that follows, the logical negation operator is used to test whether the value of isPrime is false (read this statement as “if not isPrime”):

```
if ( ! isPrime )
```

In general, an expression such as this one negates the logical value of expression:

```
! expression
```

So if expression is 0, the logical negation operator produces a 1.And if the result of the evaluation of expression is nonzero, the negation operator yields a 0.