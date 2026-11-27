As before, we initialize the variable with 0 because we do not yet know whether a high score has been achieved. After the average score is calculated, we can use the following code to determine whether it is greater than 95. If it is, the highScore variable is set to a nonzero value.

```
if (average > 95)
    highScore = 1; // A nonzero value means true.
```

Later in the program we might use code similar to the following to test the highScore variable, in order to determine whether a high score has been achieved.

```
if (highScore)
    cout << "Congratulations! That's a high score!";
```

You will find flag variables useful in many circumstances, and we will come back to them in future chapters.

> NOTE: Variables that are created inside a function, like main, are not automatically initialized. If you need a variable to start with a particular value, you should initialize it to that value.

# 4.4 Expanding the if Statement

CONCEPT: The if statement can conditionally execute a block of statements enclosed in braces.

What if you want an if statement to conditionally execute a group of statements, not just one line? For instance, what if the test averaging program needed to use several cout statements when a high score was reached? The answer is to enclose all of the conditionally executed statements inside a set of braces. Here is the format:

```
if (expression)
{
    statement;
    statement;
    // Place as many statements here as necessary.
}
```

Program 4-6, another modification of the test-averaging program, demonstrates this type of if statement.

# Program 4-6

```
1 // This program averages 3 test scores.
2 // It demonstrates an if statement executing
3 // a block of statements.
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
```