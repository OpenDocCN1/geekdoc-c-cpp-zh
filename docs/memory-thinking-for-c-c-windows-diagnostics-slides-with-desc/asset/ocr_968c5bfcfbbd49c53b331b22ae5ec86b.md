![](bbox=[0.136, 0.153, 0.866, 0.508])

Since the stack frame memory values can be overwritten after the return from the function by subsequent function calls, local variable values have definite values only during the function call where they were initialized.

The code examples corresponding to the memory diagrams.

Before calling the `foo` function, the memory values below the current stack frame are undefined:

```
int *p = foo();
int i = *p;
bar();
int j = *p;
```

When we enter the `foo` function, the corresponding stack frame is created. The function code also initializes the local variable `a` with 0 value. The function also returns the stack address of that local variable: