![](bbox=[0.106, 0.122, 0.656, 0.263])

FIGURE 5-5: Choosing Explain Problem from the context menu

# Argument count mismatch

The number of actual arguments does not match the number of formal parameters at a call.

This error can result in stack corruption when the run time conventions dictate that the callee pop arguments onto the stack, as is usually the case.

Note that this same kind of error can also happen when a FORTRAN dummy argument of type subroutine is invoked. That is, the subroutine that is invoked through a dummy argument might exhibit the same problem as can occur in a direct call. This kind of error can be difficult to diagnose because the error might not manifest itself until the wrong arguments are used by the subroutine. There will be an additional observation in such cases that identifies the call site where the subroutine argument was passed in.

| ID | Observation | Description |
|---|---|---|
| 1 | Call site | The actual arguments that were passed |
| 2 | Definition | The definition of the function |

# Example:

```
file1.c:
extern int f(int x, int y); // incorrect declaration
int main(int argc, char *argv[])
{
    return (f1, argc)); // bad call site passes two actual arguments
}
```

```
file2.c:
// definition shows one formal parameter
int f(int a)
{
    return a;
}
```

Copyright © 2011, Intel Corporation. All rights reserved.

FIGURE 5-6: An example explanation

You can try these steps for yourself in Activity 5-1.

# Working with Problem States

Problems will be in one of six states (see Figure 5-7).

A typical workflow would be as follows:

+   - The tool sets initial state = New
+   - You decide: does it need fixing?