![](bbox=[0.103, 0.093, 0.633, 0.258])

Figure 4.39: Tracing error 3 in debugger 4.

If we enter a nonnumerical character, variable c will not be assigned a value. Readers can try this test case on their own.

> > Programming error
> > Although the execution of the program continues when the argument type and type specifier are compatible but not consistent, data read are incorrect.

# ## 4.4.1.4 Common mistake of using scanf 4: '\n' used as newline

# ### 4.4.1.4.1 Sample program

```
```c
int a;
scanf("%d\n", &a);
```
```

# ### 4.4.1.4.2 Phenomenon

After entering 5 \n, the computer pauses execution and waits at console window.

# ### 4.4.1.4.3 Analysis

Except from %, everything in the format control sequence should be input as-is. "\n" is not considered a "Carriage Return" in this case.

> > Programming error
> > "\n" is used in the format control sequence of scanf.