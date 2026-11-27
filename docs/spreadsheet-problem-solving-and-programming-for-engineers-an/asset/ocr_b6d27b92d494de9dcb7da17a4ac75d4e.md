into modules, and within the modules have multiple subprograms (Subs and Functions). Variables that are declared within subprograms are local to those and cannot be referenced elsewhere. The arguments to the Find and Getx functions are called formal parameters and have no storage local to the functions. Rather, their values or reference locations are provided when the function is invoked, whether from the spreadsheet or another subprogram.

As we deal with multiple subprograms and modules, an issue that can arise is whether a subprogram remembers the value of a local variable from the last time that the subprogram was invoked. That generally will not be the case as all Dim'd variables are zeroed out when the Sub or Function executes. There is an alternate declaration, Static, that provides that previous values stored will be retained for the next execution of the subprogram. An example would be

```
Static y_old as Double
```

This declaration is not often used, but it is worthwhile being aware of it. Other programming languages do not always provide this capability.

Another detail is the symbolic constant. This is an alternative to the Public declaration when the desired value doesn't change. This is declared at the module level, and an example is

```
Const Rgas As Double = 8314.46
```

After the declaration is put in place, the symbol Rgas becomes synonymous with the constant value. It is worth mentioning that you can also assign a symbolic constant on the spreadsheet by creating a name, for example, using Formulas ⇨ Defined Names ⇨ Define Name. Then, in the New Name window, type in the name and in the Refers to: field, type in the value instead of a cell reference.

# 11.5 VBA PROGRAMMING STRUCTURES

Algorithm structures in programming languages fall into three general categories:

+   1. Sequence: Stepwise execution of commands one at a time in sequential order
+   2. Selection: Branching of code sequence based on true/false decisions
+   3. Repetition: Iteration of code, also called looping

and VBA provides for these in a variety of ways. We will introduce these in this section. Sequence requires no introduction. Most of the VBA codes we have seen so far execute in a linear fashion step by step. That is, the program statements are executed line by line starting at the top of the procedure and