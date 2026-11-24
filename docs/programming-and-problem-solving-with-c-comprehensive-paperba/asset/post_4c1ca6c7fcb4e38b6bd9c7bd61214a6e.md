
```text
text.get(character);    // Input one character
do
{
    // Process each character
    if (isupper(character))
        uppercaseCounter++;
    else if (islower(character))
        lowercaseCounter++;
    else if (isdigit(character))
        digitCounter++;
    else
        switch (character)
        {
            case ' ' : blankCounter++;
                         break;
            case '?' :
            case '!' : punctuationCounter++;
                         break;
            default  : allElseCounter++;
                         break;
        }

    text.get(character);
} while (text);

// Calculate total number of characters
float total = uppercaseCounter + lowercaseCounter
             + blankCounter + digitCounter + punctuationCounter
             + allElseCounter;
cout << "Analysis of characters on input file " << inFileName << endl;

// Write output on standard output device
cout << fixed << setprecision(3)
     << "Percentage of uppercase characters: "
     << uppercaseCounter / total * 100 << endl;
cout << fixed << setprecision(3)
     << "Percentage of lowercase characters: "
     << lowercaseCounter / total * 100 << endl;
cout << fixed << setprecision(3)
     << "Percentage of digits: "
     << digitCounter / total * 100 << endl;
cout << fixed << setprecision(3)
     << "Percentage of blanks: "
     << blankCounter / total * 100 << endl;
cout << fixed << setprecision(3)
     << "Percentage of digits: "
     << digitCounter / total * 100 << endl;
cout << fixed << setprecision(3)
     << "Percentage of end-of-sentence "
     << "punctuation " << punctuationCounter / total * 100 << endl;

return 0;
}
```

## Problem-Solving Case Study

TESTING: To be tested thoroughly, the RichUncle program must be run with all possible combinations of the categories of characters being counted. Following is the minimum set of cases that must be tested:

- 1. All the categories of characters are present.
- 2. Four of the categories are present; one is not. (This alone will require five test runs.)
- 3. Only characters that fall into one of the five categories are present.
- 4. Other characters are present.

The output listed below was run on a file containing more than 4000 characters. (It isn’t a will, but it is sufficient for testing.)

![](img/072322c3be4443731901ac3fb2a79d1a_363_0.png)

## Testing and Debugging

The same testing techniques we used with While loops apply to Do-While and For loops. There are, however, a few additional considerations with these loops.

The body of a Do-While loop always executes at least once. Thus you should try data sets that show the result of executing a Do-While loop for the minimal number of times.

With a data-dependent for loop, it is important to test for proper results when the loop executes zero times. This occurs when the starting value is greater than the ending value (or less than the ending value if the loop control variable is being decremented).

When a program contains a Switch statement, you should test it with enough different data sets to ensure that each branch is selected and executed correctly. You should also test the program with a switch expression whose value is not found in any of the case labels.

## Testing and Debugging Hints

- 1. In a Switch statement, make sure there is a Break statement at the end of each case alternative. Otherwise, control “falls through” to the code in the next case alternative.
- 2. Case labels in a Switch statement are made up of values, not variables. They may, however, include named constants and expressions involving only constants.
- 3. A switch expression cannot be a floating-point or string expression, and a case constant cannot be a floating-point or string constant.
- 4. If there is a possibility that the value of the switch expression might not match one of the case constants, you should provide a default alternative. In fact, it is a good practice to always include a default alternative.
- 5. Double-check long Switch statements to make sure that you haven’t omitted any branches.
- 6. The Do-While loop is a posttest loop. If there is a possibility that the loop body should be skipped entirely, use a While statement or a For statement.
- 7. The For statement heading (the first line) always has three pieces within the parentheses. Most often, the first piece initializes a loop control variable, the second piece tests the variable, and the third piece increments or decrements the variable. The three pieces must be separated by semicolons. Any of these pieces can be omitted, but the semicolons must still be present.
- 8. With nested control structures, the Break statement can exit from only one level of nesting—the innermost Switch or loop in which the break keyword is located.

## Summary

The Switch statement is a multiway selection statement. It allows the program to choose among a set of branches. A Switch containing Break statements can always be simulated by an If-Then-Else-If structure. If a Switch can be used, however, it often makes the code easier to read and understand. A Switch statement cannot be used with floating-point or string values in the case labels.

The Do-While is a general-purpose looping statement. It is like the While loop except that its test occurs at the end of the loop, guaranteeing at least one execution of the loop body. As with a While loop, a Do-While continues as long as the loop condition is true. A Do-While is convenient for loops that test input values and repeat if the input is not correct.

The For statement is also a general-purpose looping statement, but its most common use is to implement count-controlled loops. The initialization, testing, and incrementation (or decrementation) of the loop control variable are centralized in one location, the first line of the For statement.

C++ provides a wealth of additional operators. Many of these—such as the extra assignment operations, increment and decrement—invoke a combination of a side effect the return of a value. Although use of side effects can save a few keystrokes, it usually results in code that is harder to understand.

The For, Do-While, and Switch statements are the “ice cream and cake” of C++. We can live without them if we absolutely must, but they are very nice to have.

## Quick Check Answers

7.1.1 multiway branches 7.1.2 If causes an immediate exit from the Switch statement. 7.1.3 An integral type 7.1.4 First, the Switch expression is evaluated. If this value matches one of the values in the case labels, control branches to the statement following the case label. From there, control proceeds sequentially until a Break statement is encountered or the end of the Switch statement. 7.1.5 The default branch. 7.2.1 Do-While.

```
7.2.2 int x = 1;
do
{
    y = x * y;
    do
    {
        y = x + y;
    } while (x < 10);
```

7.2.3 A posttest loop. 7.3.1 for (int count = -10; count <= 10; count++) 7.3.2 The writing of count-controlled loops.
7.3.3 int x = 0;
for (x = 1; x <= 10; x++)
y = x * y;
7.3.4 for (cin >> ch; ch != '\n'; cin >> ch);
7.4.1 if (ch != 'h') {
continue;
if (ch > 20)
break;
}
7.4.2 The Break statement immediately exits the loop; the Continue statement sends control to the end of the loop.
7.5.1 A For statement. 7.6.1 y = 6; z = 5; 7.6.2 if (x == 10) ... 7.6.3 && is a logical AND of a pair of bool values; & is a bitwise AND of a pair of integral values.

## Exam Preparation Exercises

- 1. A switch expression may be of type bool, char, int, or long, but not of type float. True or false?

- 2. A variable declared in the initialization statement of a For loop has global scope. True or false?

- 3. Any While loop can be directly rewritten as a Do-While merely by changing the statement syntax and moving the exit condition to the end of the loop. True or false?

- 4. A Break statement is not allowed in a For loop, but a Continue statement is. True or false?

- 5. Which of the looping statements in C++ are pretest loops and which are posttest loops?

- 6. What happens when you forget to include the Break statements in a Switch statement?

- 7. If you omit all of the clauses within a For loop (for ( ; ; )), what would be the condition in an equivalent While loop?

- 8. How many times is the inner loop body executed in the following nested loop?
  
  ```
  for (int x = 1; x <= 10; x++)
      for (int y = 1; y <= 10; y++)
          for (int z = 1; z <= 10; z++)
              cout << x + y + z;
  ```

- 9. Which looping statement would you choose for a problem in which the decision to repeat a process depends on an event, and the event cannot occur until the process is executed at least once?

- 10. Which looping statement would you choose for a problem in which the decision to repeat the process depends on an iteration counter and on the state of an input file, and the process may be skipped if the file is empty?

- 11. What is output by the following code segment if wood contains 'O'?
  
  ```
  switch (wood)
  {
      case 'P' : cout << "Pine";
      case 'F' : cout << "Fir";
      case 'C' : cout << "Cedar";
  }
  ```
