The important points about a continue statement are as follows:

+   1. A continue statement can appear only inside, or as the body of, a loop.
+   2. A continue statement terminates the current iteration of the nearest enclosing loop. The semantics of the continue statement will be discussed after iteration statements.

# 3.3.3.4.1.2.4 return Statement

The general forms of a return statement are:

```
return;             // Form 1
return expression;  // Form 2
```

The important points about a return statement are as follows:

+   1. A return statement without an expression (i.e. Form 1) can appear only in a function whose return type is void.
+   2. A return statement with an expression (i.e. Form 2) should not appear in a function whose return type is void.
+   3. A return statement terminates the execution of a function and returns the control to the calling function.

The syntax and semantics of a return statement will be discussed in Chapter 5.

> Forward Reference: Functions and their return types, calling function and called function (Chapter 5).

# 3.3.3.4.2 Iteration Statements

Iteration is a process of repeating the same set of statements again and again until the specified condition holds true. Humans find iterative tasks boring but computers are very good at performing iterative tasks. Computers execute the same set of statements again and again by putting them in a loop. The C language provides the following three iteration statements:

+   1. for statement
+   2. while statement
+   3. do-while statement

In general, loops are classified as:

+   1. Counter-controlled loops
+   2. Sentinel-controlled loops

# 3.3.3.4.2.1 Counter-Controlled Loops

Counter-controlled looping is a form of looping in which the number of iterations to be performed is known in advance. Counter-controlled loops are so named because they use a control variable, known as the loop counter, to keep a track of loop iterations. The counter-controlled loop starts with the initial value of the loop counter and terminates when the final value of the loop counter is reached. Since the counter-controlled loops iterate a fixed number of times, which is known in advance, they are also known as definite repetition loops. There are three main ingredients of counter-controlled looping: