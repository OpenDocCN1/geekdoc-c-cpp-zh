example, that you want to define a procedure setInitialLocation that takes an x and a y coordinate as arguments. The prototype presumably looks like this:

```
void setInitialLocation(double x, double y) ;
```

Now suppose that you want to change this definition so that the initial location defaults to the origin (0, 0). One way to accomplish that goal is to add initializers to the prototype, like this:

```
void setInitialLocation(double x = 0, double y = 0) ;
```

While this definition has the desired effect, having it in place makes it possible to call setInitialLocation with one argument, which would almost certainly be confusing to anyone reading the code. It is almost certainly better to define an overloaded version of the function with the following implementation:

```
void setInitialLocation() {
    setInitialLocation(0, 0);
}
```

# ## 2.4 The mechanics of function calls

Although you can certainly get by with an intuitive understanding of how the function-calling process works, it sometimes helps—particularly when you start to work with recursive functions in Chapter 7—to understand precisely what happens when one function calls another in C++. The sections that follow define the process in detail and then walk you through a simple example designed to help you visualize exactly what is going on.

# ### The steps in calling a function

Whenever a function call occurs, the C++ compiler generates code to implement the following operations:

+   1. The calling function computes values for each argument using the bindings of local variables in its own context. Because the arguments are expressions, this computation can involve operators and other functions, all of which are evaluated before execution of the new function actually begins.

+   2. The system creates new space for all the local variables required by the new function, including any parameters. These variables are allocated together in a block, which is called a stack frame.

+   3. The value of each argument is copied into the corresponding parameter variable. If there is more than one argument, the arguments are copied into the parameters in order; the first argument is copied into the first parameter, and so