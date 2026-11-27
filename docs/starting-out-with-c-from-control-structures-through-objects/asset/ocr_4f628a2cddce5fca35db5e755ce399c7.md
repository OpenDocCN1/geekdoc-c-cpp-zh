# Program 16-1 (continued)

```
10 {
11     int num1, num2; // To hold two numbers
12     double quotient; // To hold the quotient of the numbers
13
14     // Get two numbers.
15     cout << "Enter two numbers: ";
16     cin >> num1 >> num2;
17
18     // Divide num1 by num2 and catch any
19     // potential exceptions.
20     try
21     {
22         quotient = divide(num1, num2);
23         cout << "The quotient is " << quotient << endl;
24     }
25     catch (string exceptionString)
26     {
27         cout << exceptionString;
28     }
29
30     cout << "End of the program.\n";
31     return 0;
32 }
33
34 //****************************************************************
35 // The divide function divides the numerator *
36 // by the denominator. If the denominator is *
37 // zero, the function throws an exception. *
38 //****************************************************************
39
40 double divide(int numerator, int denominator)
41 {
42     if (denominator == 0)
43     {
44         string exceptionString = "ERROR: Cannot divide by zero.\n";
45         throw exceptionString;
46     }
47
48     return static_cast<double>(numerator) / denominator;
49 }
```

# Program Output with Example Input Shown in Bold

Enter two numbers: **12 2 [Enter]**
The quotient is 6
End of the program.

# Program Output with Different Example Input Shown in Bold

Enter two numbers: **12 0 [Enter]**
ERROR: Cannot divide by zero.
End of the program.