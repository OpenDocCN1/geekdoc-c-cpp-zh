```
if-true-statement
else
if-false-statement
```

Its meaning is to compute the expression condition and, if it’s “true,” execute if-true-statement. Otherwise, execute if-false-statement. See Section 19.3 [if-else Statement], page 103.

Inside the if . . . else statement, condition is simply an expression. It’s considered “true” if its value is nonzero. (A comparison operation, such as n <= 2, produces the value 1 if it’s “true” and 0 if it’s “false.” See Section 6.6 [Numeric Comparisons], page 26.) Thus,

```
if (n <= 2)
  return 1;
else
  return fib (n - 1) + fib (n - 2);
```

first tests whether the value of n is less than or equal to 2. If so, the expression n <= 2 has the value 1. So execution continues with the statement

```
return 1;
```

Otherwise, execution continues with this statement:

```
return fib (n - 1) + fib (n - 2);
```

Each of these statements ends the execution of the function and provides a value for it to return. See Section 19.5 [return Statement], page 104.

Calculating fib using ordinary integers in C works only for n < 47, because the value of fib (47) is too large to fit in type int. The addition operation that tries to add fib (46) and fib (45) cannot deliver the correct result. This occurrence is called integer overflow.

Overflow can manifest itself in various ways, but one thing that can’t possibly happen is to produce the correct value, since that can’t fit in the space for the value. See Section 6.3 [Integer Overflow], page 23.

See Chapter 22 [Functions], page 131, for a full explanation about functions.

# ## 1.2 The Stack, And Stack Overflow

Recursion has a drawback: there are limits to how many nested levels of function calls a program can make. In C, each function call allocates a block of memory which it uses until the call returns. C allocates these blocks consecutively within a large area of memory known as the stack, so we refer to the blocks as stack frames.

The size of the stack is limited; if the program tries to use too much, that causes the program to fail because the stack is full. This is called stack overflow.

Stack overflow on GNU/Linux typically manifests itself as the signal named SIGSEGV, also known as a “segmentation fault.” By default, this signal terminates the program immediately, rather than letting the program try to recover, or reach an expected ending point. (We commonly say in this case that the program “crashes”). See Appendix E [Signals], page 223.

It is inconvenient to observe a crash by passing too large an argument to recursive Fibonacci, because the program would run a long time before it crashes. This algorithm