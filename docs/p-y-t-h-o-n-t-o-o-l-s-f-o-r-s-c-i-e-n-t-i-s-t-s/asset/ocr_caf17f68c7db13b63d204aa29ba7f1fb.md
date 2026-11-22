passing it to the function as an argument, and to make it fully available to the function, you must use the _global statement_ to specify it as a _global variable_ within the function, as follows:

```
In [45]: x = 42
```

```
In [46]: def local_scope():
    ...:     global x
    ...:     x = 5
    ...:     print(x)
```

```
In [47]: local_scope()
5
```

```
In [48]: print(x)
5
```

By adding the line `global x` in the definition of the `local_scope()` function, you gave the function access to the `x` variable in the global scope. Now, when you change the value of `x` in the function, that change is reflected in the global scope, and printing `x` returns 5, not 42, as before.

> Variables in the global space can be changed from within a function, without the use of the global statement, if they are mutable objects.

Because it’s possible to use global variables in the local scope of functions, you should avoid using the same names for local and global variables. Likewise, you should avoid using the same name for variables in local scopes. Even though it’s impossible to share a local variable either globally or with another function, this can become confusing. It’s rarely a good idea to use the same name for two different things, even if they never interact.

Using global variables is generally discouraged, especially in large and complex programs. Imagine that you have hundreds of lines of code with dozens of functions. One of the functions changes a global variable to the wrong value, either due to a bug or to a failure in logic. To find and correct this problem, you must search through the entire program rather than focus on individual functions or function calls.

> An exception to the “don’t use global variables” rule is the global constant. It’s okay to assign constant values near the top of your program in the global scope. Because constants shouldn’t change value, they shouldn’t introduce complexity into your code.

# Using a main() Function

With the exception of short, simple programs, it’s common practice to encapsulate the main code of a program into a function called `main()`. This code runs the rest of the program by executing expressions and statements and calling functions. Removing it from the global scope makes it easier to find and manage.