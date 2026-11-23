# Review questions

+   1. Define the terms recursive and iterative. Is it possible for a function to employ both strategies?

+   2. What is the fundamental difference between recursion and traditional stepwise refinement?

+   3. In the pseudocode for the collectContributions function, the if statement looks like this:

```
if (n <= 100)
```

+   Why is it important to use the <= operator instead of simply checking whether n is exactly equal to 100?

+   4. What is the standard recursive paradigm?

+   5. What two properties must a problem have for recursion to make sense as a solution strategy?

+   6. Why is the term divide and conquer appropriate to recursive techniques?

+   7. What is meant by the recursive leap of faith? Why is this concept important to you as a programmer?

+   8. In the section entitled “Tracing the recursive process,” the text goes through a long analysis of what happens internally when fact(4) is called. Using this section as a model, trace through the execution of fib(3), sketching out each stack frame created in the process.

+   9. What is a recurrence relation?

+   10. Modify Fibonacci’s rabbit problem by introducing the additional rule that rabbit pairs stop reproducing after giving birth to three litters. How does this assumption change the recurrence relation? What changes do you need to make in the simple cases?

+   11. How many times is fib(1) called when calculating fib(n) using the recursive implementation given in Figure 7-1?

+   12. What is a wrapper function? Why are they often useful in writing recursive functions?