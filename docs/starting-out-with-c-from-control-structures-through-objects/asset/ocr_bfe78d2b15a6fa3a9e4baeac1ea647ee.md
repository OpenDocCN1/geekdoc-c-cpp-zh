```
Program 4-9 (continued)
24     cout << "Division by zero is not possible.\n";
25     cout << "Please run the program again and enter\n";
26     cout << "a number other than zero.\n";
27     }
28     else
29     {
30         quotient = num1 / num2;
31         cout << "The quotient of " << num1 << " divided by ";
32         cout << num2 << " is " << quotient << ".\n";
33     }
34     return 0;
35 }
```

```
Program Output with Example Input Shown in Bold
Enter a number: 10 [Enter]
Enter another number: 0 [Enter]
Division by zero is not possible.
Please run the program again and enter
a number other than zero.
```

The value of num2 is tested in line 22 before the division is performed. If the user enters 0, the lines controlled by the if part execute, displaying a message which indicates that the program cannot perform a division by zero. Otherwise, the else part takes control, which divides num1 by num2 and displays the result.

# Checkpoint

myprogramminglab www.myprogramminglab.com

+   4.12 TRUE or FALSE: The following if/else statements cause the same output to display.
+   A) if (x > y)
+      cout << "x is the greater.\n";
+      else
+      cout << "x is not the greater.\n";
+   B) if (y < x)
+      cout << "x is not the greater.\n";
+      else
+      cout << "x is the greater.\n";

+   4.13 Write an if/else statement that assigns 1 to x if y is equal to 100. Otherwise it should assign 0 to x.

+   4.14 Write an if/else statement that assigns 0.10 to commissionRate unless sales is greater than or equal to 50000.00, in which case it assigns 0.20 to commissionRate.