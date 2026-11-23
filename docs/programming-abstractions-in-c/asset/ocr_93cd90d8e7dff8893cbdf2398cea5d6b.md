least two terms already available, which means that the first two terms in the sequence—t0 and t1—must be defined explicitly. The complete specification of the terms in the Fibonacci sequence is therefore

```
t_n = \begin{cases} n & \text{if n is 0 or 1} \\ t_{n-1} + t_{n-2} & \text{otherwise} \end{cases}
```

This mathematical formulation is an ideal model for a recursive implementation of a function fib(n) that computes the nth term in the Fibonacci sequence. All you need to do is plug the simple cases and the recurrence relation into the standard recursive paradigm. The recursive implementation of fib(n) is shown in Figure 7-1, which also includes a test program that displays the terms in the Fibonacci sequence between two specified indices.

# Gaining confidence in the recursive implementation

Now that you have a recursive implementation of the function fib, how can you go about convincing yourself that it works? You can always begin by tracing through the logic. Consider, for example, what happens if you call fib(5). Because this is not one of the simple cases enumerated in the if statement, the implementation computes the result by evaluating the line

```
return fib(n - 1) + fib(n - 2) ;
```

which is in this case equivalent to

```
return fib(4) + fib(3) ;
```

At this point, the computer calculates the result of fib(4), adds that to the result of calling fib(3), and returns the sum as the value of fib(5).

But how does the computer go about evaluating fib(4) and fib(3)? The answer, of course, is that it uses precisely the same strategy. The essence of recursion is to break problems down into simpler ones that can be solved by calls to exactly the same function. Those calls get broken down into simpler ones, which in turn get broken down into even simpler ones, until at last the simple cases are reached.

On the other hand, it is best to regard this entire mechanism as irrelevant detail. Remember the recursive leap of faith. Your job at this level is to understand how the call to fib(5) works. In the course of walking through the execution of that function, you have managed to transform the problem into computing the sum of fib(4) and fib(3). Because the argument values are smaller, each of these calls