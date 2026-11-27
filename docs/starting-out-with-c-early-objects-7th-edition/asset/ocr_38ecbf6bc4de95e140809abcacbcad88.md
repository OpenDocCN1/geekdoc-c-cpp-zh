that uses loops and no recursion, and conversely, any function that uses loops can be replaced with an equivalent recursive function that uses no loops.

In general, programs that use recursion incur more overhead than programs that use iteration. This is because recursion typically involves the making of several function calls, each of which creates a new activation record on the run-time stack. To keep track of the return address, create the function's local variables, and finally, destroy the local variables when the function completes. Local computers are fast enough that for many problems people would not notice this overhead. For some problems, however, such as ones that use recursion and one that does not. In such cases, it does not make much difference whether one uses recursion or iteration.

There are, however, some recursive algorithms (such as the Tower of Hanoi, Fibonacci sequence) that in the course of solving a problem recapitulate solutions to the same subproblems over and over again. Such algorithms tend to be extremely inefficient and should always be avoided if in favor of iteration.

In general, recursion should be used whenever it provides a natural recursive solution that does not unnecessarily recapitulate solutions to subproblems and the equivalent solution based on iteration either is not obvious or is difficult.

# 14.10 Tying It All Together: Infix and Prefix Expressions

A binary operator is said to be infix if it is written between its operands, as in the expression x + y. It is said to prefix if it is written before its operands, as in the expression + x y. Finally, it is said to be postfix if it is written after its operands, as in x y +. An arithmetic expression consisting of numbers, variables, and operators is called infix if it uses only infix operators, prefix if it uses only prefix operators, and postfix