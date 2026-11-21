![](bbox=[0.3, 0.15, 0.68, 0.38])

This illustration shows how the formal parameters a and b are bound to two anonymous functions. The function for a knows how to compute the value for i+1, and the function for b knows how to compute i. These little anonymous functions need the caller's context to get the variable i from the caller. As was shown in Chapter 12 when passing functions as parameters, the thing that is passed from caller to callee has two parts: the code for the actual parameter and the nesting link to use with it².

When f executes the expression b=5, it calls for the lvalue of b. The anonymous function for b supplies i's lvalue. The result is that the value 5 is stored in the caller's variable i. So far this seems to be working like a by-reference parameter—the change to the formal parameter immediately changed the corresponding actual parameter. But there is more to the story. When f executes the expression b=a, it calls again for the lvalue of b (which is recomputed) and for the rvalue of a. The anonymous function for a computes the value i+1 in the caller's context—using the current value for i—which produces the value 6. This 6 is the value stored back in i and is the value that the function g returns.

Notice the similarities between by-name parameter passing and ML's anonymous functions. A method call like f (i+1, 1), if it passes parameters by name, is like a shorthand notation for passing two little anonymous functions without parameters. In ML, this might be written as

```
f (fn () => i+1, fn () => 1);
```

2. There is a customary name for the little-anonymous-function-and-nesting-link used to implement by-name parameter passing. It is called a thunk.