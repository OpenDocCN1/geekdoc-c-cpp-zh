# Using if statements to make decisions

In a method, when you want to choose between executing two different statements depending on the result of a Boolean expression, you can use an if statement.

# Understanding if statement syntax

The syntax of an if statement is as follows (if and else are C# keywords):

```
if ( booleanExpression )
    statement-1;
else
    statement-2;
```

If booleanExpression evaluates to true, statement-1 runs; otherwise, statement-2 runs. The else keyword and the subsequent statement-2 are optional. If there is no else clause and boolean Expression evaluates to false, execution continues with whatever code follows the if statement.

Note The Boolean expression must be enclosed in parentheses. Otherwise, the code will not compile.

For example, here’s an if statement that increments a variable representing the second hand of a stopwatch. (Minutes are ignored for now.) If the value of the seconds variable is 59, it is reset to 0; otherwise, it is incremented by using the ++ operator:

```
int seconds;
...
if (seconds == 59)
    seconds = 0;
else
    seconds++;
```

# Boolean expressions only, please!

The expression in an if statement must be enclosed in parentheses. Additionally, the expression must be a Boolean expression. In some other languages, notably C and C++, you can write an integer expression, and the compiler will silently convert the integer value to true (nonzero) or false (0). C# does not support this behavior, and the compiler reports an error if you write such an expression.

If you accidentally specify the assignment operator (=) instead of the equality test operator (==) in an if statement, the C# compiler recognizes your mistake and refuses to compile your code, such as in the following example:

```
int seconds;
...
if (seconds = 59) // compile-time error
...
if (seconds == 59) // ok
```