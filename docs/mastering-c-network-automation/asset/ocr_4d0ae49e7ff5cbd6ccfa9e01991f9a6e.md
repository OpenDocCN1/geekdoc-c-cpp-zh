In the above given sample program, the while loop iterates from 0 to 4 (inclusive) and prints the value of i in each iteration.

# Do-While Loop

The do-while loop in C++ is similar to the while loop, except that the condition is checked at the end of each iteration. This means that the loop body is executed at least once, even if the condition is false.

Example:

```
int i = 0;
do {
cout << i << endl;
i++;
} while (i < 5);
```

In the above given sample program, the do-while loop iterates from 0 to 4 (inclusive) and prints the value of i in each iteration.

# Loop Control Statements

Loop control statements are used to alter the flow of a loop. There are three types of loop control statements in C++: break, continue, and goto.

# Break

The break statement is used to exit a loop prematurely. When a break statement is encountered inside a loop, the loop is immediately terminated, and the program execution continues with the next statement after the loop.

Example:

```
for (int i = 0; i < 10; i++) {
if (i == 5) {
break;
}
cout << i << endl;
}
```