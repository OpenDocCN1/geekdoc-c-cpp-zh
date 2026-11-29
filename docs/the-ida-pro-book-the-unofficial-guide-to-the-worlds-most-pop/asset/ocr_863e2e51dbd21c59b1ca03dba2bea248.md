keyword is used to introduce a user-defined function, and the function's parameter list consists solely of a comma-separated list of parameter names. The following listing details the basic structure of a user-defined function:

```
```c
static my_func(x, y, z) {
    //declare any local variables first
    auto a, b, c;
    //add statements to define the function's behavior
} // ...
```
```

Prior to IDA 5.6, all function parameters are strictly call-by-value. Call-by-reference parameter passing was introduced with IDA 5.6. Interestingly, whether a parameter is passed using call-by-value or call-by-reference is determined by the manner in which the function is called, not the manner in which the function is declared. The unary & operator is used in a function call (not the function declaration) to denote that an argument is being passed by reference. The following examples show invocations of the my_func function from the previous listing making use of both call-by-value and call-by-reference parameter passing.

```
```c
auto q = 0, r = 1, s = 2;
my_func(q, r, s);          //all three arguments passed using call-by-value
                           //upon return, q, r, and s hold 0, 1, and 2 respectively
my_func(q, &r, s);         //q and s passed call-by-value, r is passed call-by-reference
                           //upon return, q, and s hold 0 and 2 respectively, but r may have
                           //changed. In this second case, any changes that my_func makes to its
                           //formal parameter y will be reflected in the caller as changes to r
```
```

Function declarations never indicate whether a function explicitly returns a value or what type of value is returned when a function does yield a result.

# USING THE IDC COMMAND DIALOG

The IDC command dialog offers a simple interface for entering short sequences of IDC code. The command dialog is a great tool for rapidly entering and testing new scripts without the hassle of creating a standalone script file. The most important thing to keep in mind when using the command dialog is that you must not define any functions inside the dialog. In essence, IDA wraps your statements within a function and then calls that function in order to execute your statements. If you were to define a function within the dialog, the net effect would be a function defined within a function, and since nested function declarations are not allowed in IDC (or in C for that matter), a syntax error would result.

When you wish to return a value from a function, use a return statement to return the desired value. It is permissible to return entirely different data types from different paths of execution within a function. In other words, a function may return a string in some cases, while in other cases the same