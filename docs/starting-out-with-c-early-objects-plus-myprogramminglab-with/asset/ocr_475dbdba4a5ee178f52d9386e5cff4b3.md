# # CHAPTER 14 Recursion

| 14.1 Introduction to Recursion | 14.7 The Towers of Hanoi |
| 14.2 The Recursive Factorial Function | 14.8 Focus on Problem Solving: Exhaustive and Enumeration Algorithms |
| 14.3 The Recursive gcd Function | 14.9 Focus on Software Engineering: Recursion versus Iteration |
| 14.4 Solving Recursively Defined Problems | 14.10 Tying It All Together: Infix and Prefix Expressions |
| 14.5 A Recursive Binary Search Function | |
| 14.6 Focus on Problem Solving and Program Design: The QuickSort Algorithm | |

# ## 14.1 Introduction to Recursion

> > CONCEPT: A recursive function is one that calls itself.

You have seen instances of functions calling other functions. Function A can call function B, which can then call Function C. It's also possible for a function to call itself. A function that calls itself is a recursive function. Look at this message function:

```
void message()
{
    cout << "This is a recursive function.\n";
    message();
}
```