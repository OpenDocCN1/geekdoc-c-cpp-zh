# TOPICS

+   14.1 Introduction to Recursion
+   14.2 The Recursive Factorial Function
+   14.3 The Recursive gcd Function
+   14.4 Solving Recursively Defined Problems
+   14.5 A Recursive Binary Search Function
+   14.6 Focus on Problem Solving and Program Design: The QuickSort Algorithm
+   14.7 The Towers of Hanoi
+   14.8 Focus on Problem Solving: Recursive and Exhaustive Algorithms
+   14.9 Focus on Software Engineering: Recursion Versus Iteration
+   14.10 Trying It All Together: Tracing and Prefix Expressions

# 14.1 Introduction to Recursion

CONCEPT: A recursive function is one that calls itself.

You have seen instances of functions calling other functions. For example, if function A calls function B, which then calls function C, it's also possible for a function to call itself. A function that calls itself is a recursive function. Look at this message function:

```
```cpp
void message()
{
    cout << "This is a recursive function.\n";
    message();
}
```
```

This function displays the string "This is a recursive function." Each time it calls itself, the cycle is