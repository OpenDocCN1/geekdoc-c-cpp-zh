operation is to be done. A function cannot be called unless it has been previously declared.

A function declaration gives the name of the function, the type of the value returned (if any), and the number and types of the arguments that must be supplied in a call. For example: Elem* next_elem(); // no argument; return an Elem*

```
void exit(int);
```

```
// int argument; return nothing
```

```
double sqrt(double);
```

```
// double argument; return a double
```

# 306 Functions

# Chapter

# 12

The semantics of argument passing are identical to the semantics of copy initialization (§16.2.6).

Argument types are checked and implicit argument type conversion takes place when necessary.

For example:

```
double s2 = sqrt(2);
```

```
// call sqrt() with the argument double{2}
```

```
double s3 = sqrt("three");
```

```
// error : sqrt t() requires an argument of type double
```