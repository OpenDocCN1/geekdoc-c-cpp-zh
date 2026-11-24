# Forgetting a Space for Null character in a String

All character arrays are terminated with a null character and therefore their size should be declared to hold one character more than the actual string size.

# Using Uninitialized Pointers

An uninitialized pointer points to garbage. The following program is wrong:

```
main()
{
    int a[25], *ptr;
    a = 25;
    *ptr = a+5;
}
```

The pointer ptr has not been initialized.

# Missing Indirection and Address Operators

Another common error is to forget to use the operators * and & in certain places. Consider the following program:

```
main()
{
    int m, *p1;
    m = 5;
    p1 = m;
    printf("%d\n", *p1);
}
```

This will print some unknown value because the pointer assignment is wrong. It should be:

```
p1 = &m;
```

Consider the following expression:

```
y = p1 + 10;
```

Perhaps, y was expected to be assigned the value at location p1 plus 10. But it does not happen. y will contain some unknown address value. The above expression should be rewritten as:

# Missing Parentheses in Pointer Expressions

The following two statements are not the same:

```
x = *p1 + 1;
x = (*p1) + 1;
```

The first statement would assign the value at location p1 plus 1 to x, while the second would assign the value at location p1 + 1.

# Omitting Parentheses around Arguments in Macro Definitions

This would cause incorrect evaluation of expression when the macro definition is substituted.

```
Example:    # define f(x) x * x + 1
The call    y = f(a+b);
will be evaluated as  y = a+b * a+b+1; which is wrong.
```

Some other mistakes that we commonly make are:

+   - Wrong indexing of loops.
+   - Wrong termination of loops.
+   - Unending loops.
+   - Use of incorrect relational test.
+   - Failure to consider all possible conditions of a variable.
+   - Trying to divide by zero.
+   - Mismanaging of data specifications and variables in scanf and printf statements.
+   - Forgetting truncation and rounding off errors.

# 15.5 PROGRAM TESTING AND DEBUGGING

Testing and debugging refer to the tasks of detecting and removing errors in a program, so that the program produces the desired results on all occasions. Every programmer should be aware of the fact that rarely does a program run perfectly the first time. No matter how thoroughly the design is carried out, and no matter how much care is taken in coding, one can never say that the program would be 100 per cent error-free. It is therefore necessary to make efforts to detect, isolate and correct any errors that are likely to be present in the program.

# Types of Errors

We have discussed a number of common errors. There might be many other errors, some obvious and others not so obvious. All these errors can be classified under four types, namely, syntax errors, run-time errors, logical errors, and latent errors.

Syntax errors: Any violation of rules of the language results in syntax errors. The compiler can detect and isolate such errors. When syntax errors are present, the compilation fails and is terminated after listing the errors and the line numbers in the source program, where the errors have occurred. Remember, in some cases, the line number may not exactly indicate