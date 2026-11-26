```
22: cout << "Result is: " << Divide(dividend, divisor);
23: }
24: catch(const char* exp)
25: {
26: cout << "Exception: " << exp << endl;
27: cout << "Sorry, can't continue!" << endl;
28: }
29:
30: return 0;
31: }
```

# Output

```
Enter dividend: 2021
Enter divisor: 0
Exception: Dividing by 0 is a crime
Sorry, can't continue!
```

# Analysis

This example not only demonstrates that you can catch exceptions of type `const char*`, as shown in Line 24, but also that you caught an exception thrown in a called function `Divide()` in Line 6. Note that you did not include all of `main()` within `try {}`; you only included the part of it that you expected to throw. This is generally a good practice, as exception handling can reduce the execution performance of your code.

# How Exception Handling Works

In Listing 28.3, you threw an exception of type `char*` in the function `Divide()` that was caught in the `catch(char*)` handler in the calling function `main()`.

Where an exception is thrown, using `throw`, the compiler inserts a dynamic lookup for a compatible `catch(Type)` that can handle the exception. The exception handling logic first checks whether the line throwing the exception is within a `try` block. If so, it seeks the `catch(Type)` that can handle the exception of this type. If the `throw` statement is not within a `try` block or if there is no compatible `catch()` for the exception type, the exception handling logic looks in the calling function. So, the exception handling logic climbs the stack, calling one function after another, seeking a suitable `catch(Type)` that can handle the exception. At each step in the stack unwinding procedure, the variables local to that function are destroyed, in reverse sequence of their construction. This is demonstrated in Listing 28.4.

# Input

# Listing 28.4 The Destruction Order of Local Objects in the Event of an Exception

```
0: #include <iostream>
1: using namespace std;
```