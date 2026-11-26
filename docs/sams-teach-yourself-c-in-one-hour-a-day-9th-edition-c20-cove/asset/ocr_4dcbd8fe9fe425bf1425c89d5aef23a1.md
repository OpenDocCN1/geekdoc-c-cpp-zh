```
7: cin >> num1;
8: cin >> num2;
9:
10: cout << num1 << " + " << num2 << " = " << num1 + num2 << endl;
11: cout << num1 << " - " << num2 << " = " << num1 - num2 << endl;
12: cout << num1 << " * " << num2 << " = " << num1 * num2 << endl;
13: cout << num1 << " / " << num2 << " = " << num1 / num2 << endl;
14: cout << num1 << " % " << num2 << " = " << num1 % num2 << endl;
15:
16: return 0;
17: }
```

# Output

Enter two integers:
365
25
365 + 25 = 390
365 - 25 = 340
365 * 25 = 9125
365 / 25 = 14
365 % 25 = 15

# Analysis

Most of the program is self-explanatory. The line of most interest is possibly Line 14, which uses the % modulo operator. This returns the remainder that is the result of dividing num1 (365) by num2 (25).

# Operators to Increment (++) and Decrement (--)

Sometimes you need to count in increments of one. This helps control loops where the value of a variable needs to be incremented or decremented every time a loop has been executed.

C++ includes the ++ (increment) and -- (decrement) operators to help you with this task.

You use these operators as follows:

```
int num1 = 101;
int num2 = num1++; // Postfix increment operator
int num2 = ++num1; // Prefix increment operator
int num2 = num1--; // Postfix decrement operator
int num2 = --num1; // Prefix decrement operator
```

As this example indicates, there are two different ways to use the incrementing and decrementing operators: before and after the operand. Operators that are placed before the operand are called prefix increment or prefix decrement operators, and those that are placed after are called postfix increment or postfix decrement operators.