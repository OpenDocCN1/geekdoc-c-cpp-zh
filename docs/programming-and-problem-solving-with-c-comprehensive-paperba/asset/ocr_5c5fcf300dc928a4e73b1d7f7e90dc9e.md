![](bbox=[0.226, 0.076, 0.463, 0.235])

You have been using C++ functions since we introduced standard library routines such as `sqrt` and `abs` in Chapter 3. By now, you should be quite comfortable with the idea of calling these subprograms to perform a task. So far, however, we have not considered how the programmer can create his or her own functions other than `main`. That is the topic of this chapter and the next.

You might wonder why we waited until now to look at user-defined subprograms. The reason—and the major purpose for using subprograms—is that we write our own functions to help organize and simplify larger programs. Until now, our programs have been relatively small and simple, so we didn't need to write subprograms. Now that we've covered the basic control structures, we are ready to introduce subprograms so that we can begin writing larger and more complex programs.

# 8.1 Functional Decomposition with Void Functions

As a brief refresher, let's review the two kinds of subprograms with which the C++ language works: value-returning functions and void functions. A value-returning function receives some data through its argument list, computes a single function value, and returns this function value to the calling code. The caller invokes (calls) a value-returning function by using its name and argument list in an expression:

```
y = 3.8 * sqrt(x);
```

In contrast, a void function does not return a value, nor is it called from within an expression. Instead, the call appears as a complete, standalone statement. An example is the `get` function associated with the `istream` and `ifstream` classes:

```
cin.get(inputChar);
```

In this chapter, we concentrate exclusively on creating our own void functions. In Chapter 9, we examine how to write value-returning functions.

From the early chapters on, you have been designing your programs as collections of modules. Many of these modules are naturally implemented as _user-defined void functions_. We now look at how to do this explicitly in C++.

# When to Use Functions

In general, you can code any module as a function, although some are so simple that this step really is unnecessary. In designing a program, then, we frequently need to decide which modules should be implemented as functions. The decision should be based on whether the