Implementing the equivalent of (1.3),

```
int i = 1;
do {
    cout << i++ << endl; } while (i<10);
```

The difference between a while loop and a do/while loop is that the body of a do/while loop is executed at least once, because the continuation condition is evaluated at the end of the loop, whereas the body of a while loop will not be executed at all if the continuation condition initially evaluates to false.

# 1.2.4 Functions

Functions allow us to structure our programs by packaging the implementation of (often repeatedly required) tasks in subprograms with a well-defined interface. Here it is important to distinguish between function declaration and definition (implementation). A function must be declared before it can be used. The declarations of functions not defined, but used in a particular source file, are typically imported into that source file by an #include of the appropriate header file. For example, the statement

```
double my_function(double x, int i);
```

declares my_function() to take two arguments, the first of which is of type double, the second of type int. The type keyword double preceding the function name declares the return value of the function to be of type double. If the function does not return any value, this is indicated by the keyword void preceding the function name in the declaration.

A function is defined (i.e. implemented) in a block of program statements (delimited by curly brackets { }) following a declaration of the function^8, e.g.

```
int sum (int a, int b)
{
    return a + b;
}
```

The statement return expr; causes the function to exit and return the value of the expression expr. Note that return may be used anywhere inside the function, e.g.

```
int max(int a, int b)
{
    if (a>b) return a;
    else return b;
}
```