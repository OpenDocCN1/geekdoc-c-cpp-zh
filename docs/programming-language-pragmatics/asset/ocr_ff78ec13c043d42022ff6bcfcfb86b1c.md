# CHECK YOUR UNDERSTANDING

+   13. What is the difference between formal and actual parameters?
+   14. Describe four common parameter-passing modes. How does a programmer choose which one to use when?
+   15. Explain the rationale for READONLY parameters in Modula-3.
+   16. What parameter mode is typically used in languages with a reference model of variables?
+   17. Describe the parameter modes of Ada. How do they differ from the modes of other modern languages?
+   18. Give an example in which it is useful to return a reference from a function in C++.
+   19. What is an r-value reference? Why might it be useful?
+   20. List three reasons why a language implementation might implement a parameter as a closure.
+   21. What is a conformant (open) array?
+   22. What are default parameters? How are they implemented?
+   23. What are named (keyword) parameters? Why are they useful?
+   24. Explain the value of variable-length argument lists. What distinguishes such lists in Java and C# from their counterparts in C and C++?
+   25. Describe three common mechanisms for specifying the return value of a function. What are their relative strengths and drawbacks?

# 9.4 Exception Handling

Several times in the preceding chapters and detailed discussion of these mechanisms until now because exception handling generally requires the language implementation to “unwind” the subroutine call stack.

An exception can be defined as an unexpected—or at least unusual—condition that arises during program execution, and that cannot easily be handled in the local context. It may be detected automatically by the language implementation, or the program may raise or throw it explicitly (the two terms are synonymous). The most common exceptions are various sorts of run-time errors. In an I/O library, for example, an input routine may encounter the end of its file before it can read a requested value, or it may find punctuation marks or letters on the