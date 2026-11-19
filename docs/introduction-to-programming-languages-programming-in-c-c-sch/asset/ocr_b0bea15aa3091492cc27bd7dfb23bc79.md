15.3 Explain the side effects that occurred in the program.

15.4 Which macro is incorrectly defined? Explain your answer.

15.5 Change the macros in the program into inline functions.

16. Consider the gcd program in Section 1.5.3. What would happen if the else-branch swap(n, m) in the program were changed to n = n - m?

16.1 Can we still prove the partial correctness?

16.2 Can we prove the termination?

16.3 Write a C program to implement the original algorithm and find a set of test cases to test your program. The test case set must cover the branches of the program.

17. Given the following algorithm in pseudo code:

```
termination(n) // precondition: n is any integer
while n != 1 do
    if even(n)
    then n := n/2
    else n := 3n + 1
output(n) // postcondition: n = 1
```

17.1 Prove the program is partially correct.

17.2 Discuss whether this program terminates or not.

17.3 Write a C program to implement the algorithm, generate a set of test cases that can cover all branches of the program, and use the set of test cases to test the program.