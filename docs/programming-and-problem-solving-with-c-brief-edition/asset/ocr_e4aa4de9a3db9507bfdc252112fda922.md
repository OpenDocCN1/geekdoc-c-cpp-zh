The following table summarizes the results of applying the ! operator to a logical expression (represented by Boolean variable x):

| Value of x | Value of !x |
|---|---|
| true | false |
| false | true |

Technically, the C++ operators !, &&, and || are not required to have logical expressions as operands. Their operands can be of any simple data type, even floating-point types. If an operand is not of type bool, its value is temporarily coerced to type bool as follows: A 0 value is coerced to false, and any nonzero value is coerced to true. As an example, you sometimes encounter C++ code that looks like this:

```
float height;
bool badData;
.
.
.
cin >> height;
badData = !height;
```

The assignment statement says to set badData to true if the coerced value of height is false. That is, the statement is really saying, “Set badData to true if height equals 0.0.” Although this assignment statement works correctly in the C++ language, the following statement is more readable:

```
badData = (height == 0.0);
```

Throughout this text we apply the logical operators only to logical expressions, not to arithmetic expressions.

Caution: It's easy to confuse the logical operators && and || with two other C++ operators, & and |. We don’t discuss the & and | operators here, but we’ll tell you that they are used for manipulating individual bits within a memory cell—a role quite different from that of the logical operators. If you accidentally use & instead of &&, or | instead of ||, you won’t get an error message from the compiler, but your program probably will compute wrong answers. Some programmers pronounce && as “and-and” and || as “or-or” to avoid making mistakes.

The preceding assignment statement can also be implemented using an If statement.

```
badData = (height == 0.0);
can be implemented as
if (height == 0.0)
    badData = true;
else
    badData = false;
```

As you can see, the first form is simpler to write and, with a little practice, is easier to read.

The following application sets the Boolean variables walk, movie, and book to true or false depending on what the temperature is and whether it is raining. An if statement is then used to print the results.