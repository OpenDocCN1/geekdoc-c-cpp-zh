```
18:             cin >> userSelection;
19:         }
20:
21:         cout << "Goodbye!" << endl;
22:
23:         return 0;
24:     }
```

# Output

Enter the two integers:
56
25
56 x 25 = 1400
56 + 25 = 81
Press x to exit(x) or any other key to recalculate
r
Enter the two integers:
365
-5
365 x -5 = -1825
365 + -5 = 360
Press x to exit(x) or any other key to recalculate
x
Goodbye!

# Analysis

The while loop in Lines 7 through 19 contains most of the logic in this program. Note how the while checks the expression (userSelection != 'x') and proceeds only if this expression evaluates to true. To enable a first run, you initialized the char variable userSelection to 'm' in Line 5. This needed to be any value that is not 'x' (otherwise, the condition would fail at the very first loop, and the application would exit without letting the user do anything constructive). The first run is very simple, but the user is asked in Line 17 if he wishes to perform another set of calculations. Line 18 contains the user's input and is where to modify the expression that while evaluates, giving the program a chance to continue or to terminate. When the first loop is done, execution returns to evaluating the expression in the while statement at Line 7 and repeats if the user has not pressed x. When the user presses x at the end of a loop, the next evaluation of the expression, at Line 7, results in a false, and the execution exits the while loop, eventually ending the application after displaying a goodbye statement.

# Note

> A loop is also called an iteration. Statements involving while,