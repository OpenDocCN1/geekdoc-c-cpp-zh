# Program 16-1 (continued)

```
17 {
18     quotient = divide(num1, num2);
19     cout << "The quotient is " << quotient << endl;
20 }
21 catch (string exceptionString)
22 {
23     cout << exceptionString;
24 }
25 cout << "End of the program.\n";
26 return 0;
27 }
28
29 double divide(double numerator, double denominator)
30 {
31     if (denominator == 0)
32         throw string("ERROR: Cannot divide by zero.\n");
33     else
34         return numerator / denominator;
35 }
```

# Program Output with Example Input Shown in Bold

Enter two numbers: **12 2**[Enter]
The quotient is 6
End of the program.

# Program Output with Example Input Shown in Bold

Enter two numbers: **12 0**[Enter]
ERROR: Cannot divide by zero.
End of the program.

As you can see from the second output screen, the exception caused the program to jump out of the divide function and into the catch block. After the catch block has finished, the program resumes with the first statement after the try/catch construct.

# What If an Exception Is Not Caught?

There are two possible ways for a thrown exception to go uncaught. The first possibility is for the program to contain no catch blocks with an exception parameter of the right data type. The second possibility is for the exception to be thrown from outside a try block. In either case, the exception will cause the entire program to abort execution.

# Object-Oriented Exception Handling with Classes

Now that you have an idea of how the exception mechanism in C++ works, we will examine an object-oriented approach to exception handling. Let's begin by looking at the IntRange class: