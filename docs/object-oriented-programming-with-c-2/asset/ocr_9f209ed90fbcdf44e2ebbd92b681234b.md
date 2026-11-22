+   - In the case of `do-while` loop, the statements in the body of the loop are guaranteed to get executed once, which is not guaranteed in the former looping structures.
+   - When we know the number of iterations in advance for loop is preferable because of its simple structure.
+   - Loops can be nested, i.e. one loop can be used within the other. In this case, the inner loop completes for each value of the outer loop variable. In essence, nested loops implement repetition of execution of statements.
+   - The `break` statement when used within a loop causes the premature exit of the loop. More importantly, it should be associated with an `if` statement.
+   - The `continue` statement when used in a loop causes the skipping of the statements, which follow it for some iterations and the loop completes. The `continue` statement should also be associated with an `if` statement.

# REVIEW QUESTIONS

+   6.1 What is the need for looping?
+   6.2 Differentiate between selection and looping.
+   6.3 How do you construct a loop with the help of `if` and `goto` statements?
+   6.4 Mention the three necessary things required to construct a loop.

+   6.5 What will be the output of the following program:

```
int main(void)
{
    int i;
    for(i = 1; i < 10; i--)
    {
        cout << i;
        return 0;
    }
}
```

+   6.6 Explain `for` loop with its syntax.
+   6.7 Explain `while` loop with its syntax.
+   6.8 Explain `do-while` loop.
+   6.9 Differentiate between `while` loop and `do-while` loop.
+   6.10 Why do we need to nest loops?
+   6.11 Differentiate between `break` and `continue` statements.

# True or False Questions

+   6.1 Initialization, condition and updation all the three are a must to construct a loop.
+   6.2 A test-expression is always associated with a loop.
+   6.3 Absence of the updation statement leads to infinite loop.
+   6.4 `while` loop executes atleast once.
+   6.5 `for` loop is a post-tested looping structure.