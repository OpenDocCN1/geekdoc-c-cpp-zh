# # 1 Coding Assertively with Assertions

Assertions are a basic run-time test for program state correctness, and can save you a lot of time. If given an expression that resolves to false, an assertion prints the file name and line number of the failing call, and raises SIGABRT. This deliberately crashes the program in C, but it can also be intercepted by a debugger to help analyse the cause of failure. If the expression resolves to true then it does nothing.

![](bbox=[0.05, 0.36, 0.9, 0.66])