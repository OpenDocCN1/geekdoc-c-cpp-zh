| # | Topic | # | Topic |
|---|---|---|---|
| 1 | Introduction to Recursion | 6 | Focus on Problem Solving and Program Design: A Recursive Binary Search Function |
| 2 | Solving Problems with Recursion | 7 | The Towers of Hanoi |
| 3 | Focus on Problem Solving and Program Design: The Recursive gcd Function | 8 | Focus on Problem Solving and Program Design: The QuickSort Algorithm |
| 4 | Focus on Problem Solving and Program Design: Solving Recursively Defined Problems | 9 | Exhaustive Algorithms |
| 5 | Focus on Problem Solving and Program Design: Recursive Linked List Operations | 10 | Focus on Software Engineering: Recursion vs. Iteration |

# # 1 Introduction to Recursion

**CONCEPT:** A recursive function is one that calls itself.

You have seen instances of functions calling other functions. Function A can call function B, which can then call function C. It's also possible for a function to call itself. A function that calls itself is a recursive function. Look at this message function:

```
void message()
{
    cout << "This is a recursive function.\n";
    message();
}
```

This function displays the string "This is a recursive function.\n", and then calls itself. Each time it calls itself, the cycle is repeated. Can you see a problem with the function? There's no way to stop the recursive calls. This function is like an infinite loop because there is no code to stop it from repeating.