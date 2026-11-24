```
Enter the outside temperature:
50
Enter 1 if it is raining and 0 if it is not.
1
The current temperature is 50 and it is raining.
Read a good book
```

```
Enter the outside temperature:
65
Enter 1 if it is raining and 0 if it is not.
0
The current temperature is 65 and it is not raining.
Go for a walk.
```

```
Enter the outside temperature:
65
Enter 1 if it is raining and 0 if it is not.
1
The current temperature is 65 and it is raining.
Go to a movie.
```

# Short-Circuit Evaluation

Consider the logical expression

```
i == 1 && j > 2
```

Some programming languages use full evaluation of logical expressions. With full evaluation, the computer first evaluates both subexpressions (both i == 1 and j > 2) before applying the && operator to produce the final result.

> Short-circuit (conditional) evaluation. Evaluation of a logical expression in left-to-right order, with evaluation stopping as soon as the final truth value can be determined.

In contrast, C++ uses short-circuit (or conditional) evaluation of logical expressions. Evaluation proceeds from left to right, and the computer stops evaluating subexpressions as soon as possible—that is, as soon as it knows the Boolean value of the entire expression. How can the computer know if a lengthy logical expression yields true or false if it doesn't examine all the subexpressions? Let's look first at the AND operation.

An AND operation yields the value true only if both of its operands are true. In the earlier expression, suppose that the value of i happens to be 95. The first subexpression yields false, so it isn't necessary even to look at the second subexpression. The computer stops evaluation and produces the final result of false.

With the OR operation, the left-to-right evaluation stops as soon as a subexpression yielding true is found. Remember that an OR produces a result of true if either one or both of its operands are true. Suppose we have this expression:

```
c <= d || e == f
```

If the first subexpression is true, evaluation stops and the entire result is true. The computer doesn't waste time with an unnecessary evaluation of the second subexpression.