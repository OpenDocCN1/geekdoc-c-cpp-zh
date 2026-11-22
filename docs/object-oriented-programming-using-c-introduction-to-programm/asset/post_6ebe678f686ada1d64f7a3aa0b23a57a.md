
## CHAPTER SUMMARY

In a while loop, a Boolean expression is evaluated. If it is false, the loop is over and program execution continues with the statement that follows the while statement. If the Boolean expression in the while statement is true, the resulting action, called the loop body (which can be a single statement or a block of statements) executes, and the Boolean expression is tested again. The cycle of execute-test-execute-test continues as long as the Boolean expression continues to be evaluated as true.

A loop control variable is a variable that controls the execution of a loop body. When you write a loop, the loop control variable should be used three times: the loop control variable must be initialized, compared to another value, and altered.

You use a loop any time you want to repeat actions. One common situation where a loop is useful is in an interactive program, when you want to force the user to enter specific values so you are assured the values are valid before proceeding with the rest of the program. Another very common situation is one where the user should enter hundreds or thousands of similar records for processing.

It is easy to make several types of mistakes with loops: adding an unwanted semicolon, forgetting curly braces, failing to initialize a loop control variable, failing to alter a loop control variable, and making the same types of mistakes you can make with selections, including forgetting that C++ is case sensitive, assuming indentation has a logical purpose, using = instead of ==, and using the AND operator when you intended to use the OR operator.

Totals are accumulated, that is, gathered together and added into a final sum, by processing individual records one at a time in a loop.

The for statement or for loop can be used as an alternative to the while statement. It is frequently used in a definite loop, or a loop that must execute a definite number of times, but it can be used to replace any while loop inside the parentheses of the for statement; semicolons separate three expressions—initialize, evaluate, and alter.

Whether you use a while loop or a for loop, the loop body might never execute. Both of these loops are pretest loops—loops in which the loop control variable is tested before the loop body is executed. When you want to ensure that a loop body executes at least once, you can use a posttest loop—one in which the loop control variable is tested after the loop body executes. In C++, the do-while statement controls a loop that tests the loop-continuing condition at the end, or bottom, of the loop.

You can place any statements you need within a loop body. When you place another loop within a loop, the loops are nested loops. You can nest any type of loop (while, for or do-while) within any other type.

You can use any structure field in a loop in the same way you would use its stand-alone counterpart.

## KEY TERMS

A while loop is a repetition structure that executes as long as a tested expression is true.

A loop body contains the statements that execute within a loop.

Iterations are repetitions.

A loop control variable is a variable that controls the execution of a loop body.

A value that determines when a loop will end is sometimes called a sentinel value.

A priming read or priming input statement is an input statement that initializes a variable before a loop begins.

A garbage value is an uninitialized variable, which has an unknown value and is of no practical use.

An undeclared variable is one that has not been given a data type and identifier.

An undefined variable is one that has not been assigned a value.

Totals are accumulated by processing individual records one at a time in a loop and adding numeric data to a total.

The for statement or for loop can be used as an alternative to the while statement; it contains sections that initialize, compare, and alter a loop control variable.

A definite loop is one that must execute a definite number of times.

A count-controlled loop is one whose execution is controlled by counting the number of repetitions.

Iterators are variables that are used only to count the executions of a loop.

A pretest loop is one in which the loop control variable is tested before the loop body is executed.

A posttest loop is one in which the loop control variable is tested after the loop body executes.

The do-while statement controls a loop that tests the loop-continuing condition at the end, or bottom, of the loop.

When you place another loop within a loop, the loops are nested loops.

A loop that completely contains another is an outer loop.

A loop that falls entirely within the body of another is an inner loop.

## REVIEW QUESTIONS

- 1. In a while loop, _______.
  - a. a Boolean expression is evaluated; if it is true, the loop is over
  - b. the loop body always consists of a single statement
  - c. the loop body always executes at least one time
  - d. the Boolean expression is always evaluated at least once

- 2. A variable that determines whether a loop body will execute is the loop _______ variable.
  - a. sentinel
  - b. power
  - c. supervisor
  - d. control

- 3. A loop control variable should almost always be used three times in these ways:
  - a. initialize, display, compare
  - b. initialize, compare, alter
  - c. display, alter, stop
  - d. loop, alter, display

- 4. What is the output produced by the following code?

```
int x = 0;
while (x < 7)
{
    cout << x << " ";
    ++x;
}
cout << endl;
```

  - a. 0123456
  - b. 01234567
  - c. 0 0 0 0 0 ...
  - d. nothing

- 5. What is the output produced by the following code?

```
int x = 0;
while (x < 7);
{
    cout << x << " ";
    ++x;
}
cout << endl;
```

  - a. 0123456
  - b. 01234567
  - c. 0 0 0 0 0 ...
  - d. nothing

- 6. What is the output produced by the following code?

```
int x = 0;
while (x > 7)
{
    cout << x << " ";
    ++x;
}
cout << endl;
```

  - a. 0123456
  - b. 01234567
  - c. 0 0 0 0 0 ...
  - d. nothing

- 7. What is the output produced by the following code?

```cpp
int total = 0;
int a = 4;
while(a < 6)
{
    total += a;
    ++a;
}
cout << total << endl;
```

  - a. 4
  - b. 5
  - c. 9
  - d. 15

- 8. If you know you need to execute a loop exactly 100 times, then it is a(n)______ loop.
  - a. certain
  - b. definite
  - c. specific
  - d. explicit

- 9. Within its parentheses, the for loop contains______ parts that are separated by semicolons.
  - a. three
  - b. four
  - c. five
  - d. an unknown number of

- 10. Which of these statements is true?
  - a. Any for statement can be rewritten as a while statement.
  - b. Any while statement can be rewritten as a for statement.
  - c. Both a and b are true.
  - d. Both a and b are false.

- 11. Which of these statements is true?
  - a. A for statement contains three parts separated by commas.
  - b. The first part of a for statement can be left empty.
  - c. Any part of a for statement can be left empty, but no more than two of the parts can be empty.
  - d. The body of a for statement is written between two semicolons.

- 12. What is the output of the following code segment?

```cpp
int x = 0;
for(x = 3; x < 8; ++x)
    cout << x << " ";
cout << endl;
```

  - a. 01234567
  - b. 34567
  - c. 4567
  - d. 45678

- 13. What is the output of the following code segment?

```
int x = 0;
for (x = 5; x < 8; ++x);
    cout << x << " ";
cout << endl;
```

  - a. 5 6 7
  - b. 5
  - c. 6 7
  - d. 8

- 14. Which of the following is a posttest loop?
  - a. a while loop
  - b. a for loop
  - c. a do-while loop
  - d. all of the above

- 15. In which type of loop might the loop body never execute?
  - a. a while loop
  - b. a for loop
  - c. a do-while loop
  - d. a and b, but not c

- 16. When a loop is contained within another, the loops are _______.
  - a. nested
  - b. switched
  - c. shelled
  - d. cased

- 17. Which is true?
  - a. An inner loop always repeats more times than an outer loop.
  - b. An outer loop always repeats more times than an inner loop.
  - c. Both a and b are true.
  - d. Both a and b are false.

- 18. What is the output of this program segment?

```
for (int a = 0; a < 5; ++a)
    for (int b = 0; b < 6; b += 2)
        cout << a << " " << b << " ";
cout << endl;
```

  - a. 0 3 5 1 3 5 2 3 5 3 3 5 4 5
  - b. 0 3 0 4 0 5 1 3 1 4 1 5 2 3 2 4 2 5 3 3 3 4 3 4 4 4 5
  - c. 1 3 5 2 3 5 3 3 5 4 5
  - d. 1 5 2 5 3 5 4 5 5
