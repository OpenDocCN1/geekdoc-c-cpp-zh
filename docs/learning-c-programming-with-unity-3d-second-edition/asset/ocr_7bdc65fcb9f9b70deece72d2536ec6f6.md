This fixes the error. Many of the error messages give a clue as to what's going on and how to fix the error. Many of these errors show up before the game is run. These are called compile-time errors. Errors that show up while the game is running are called run-time errors. Run-time errors are harder to track down. Often, this requires a debugging session to figure out where and why an error is happening.

# 4.14.3 Understanding the Debugger

Writing code that works is hard enough. To make sure that the code works, it's often easier to make it readable. To understand how the code works, we often need to add in additional statements to make it easier to debug as well.

We haven't covered declaration of multiple variables in one line; this is because it's bad form, but it's not illegal. We can declare both a and b in one statement. In the above, a remains unassigned, and b is now storing 0.

```
int a, b = 0;
Debug.Log(a);
```

This now produces an error, where a is used before it's assigned; however, the error might not be clear because in the line there certainly is a declaration and an assignment. The assignment is harder to read since it's all happening on one line.

```
int a = 0, b = 0;
Debug.Log(a + b);
```

This is also valid, but we've done nothing for readability or debugging.

![](bbox=[0.25, 0.53, 0.75, 0.62])

Setting a breakpoint on this line highlights both the first variable, but doesn't help if we want to highlight the second declaration on the same line. This creates a problem if we're trying to find a problem with just one of the variables. This also highlights why we need to change our writing style to help debug our code.

![](bbox=[0.25, 0.7, 0.75, 0.77])

Breaking up the declaration across multiple lines allows for setting a breakpoint on a specific statement rather than a multiple declaration statement. Likewise, debugging a statement like the following is no better.

```
int c = a; int d = b;
```

This line has two statements, but does not have a line break between them. This creates the problem of both readability and debuggability. When you're trying to isolate a problem, it's important to keep each statement on its own line so a breakpoint can be applied to it.

If we continue this exercise, we can take a look at an ArrayList that contains different types of data.