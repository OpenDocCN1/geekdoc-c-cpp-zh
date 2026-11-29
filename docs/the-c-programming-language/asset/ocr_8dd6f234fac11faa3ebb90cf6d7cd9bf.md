The writer of a function has several alternatives, including:

+   1. Make sure that every input has a valid result (so that we don't have a precondition).
+   2. Assume that the precondition holds (rely on the caller not to make mistakes).
+   3. Check that the precondition holds and throw an exception if it does not.
+   4. Check that the precondition holds and terminate the program if it does not.

If a postcondition fails, there was either an unchecked precondition or a programming error. §13.4 discusses ways to represent alternative strategies for checking.

# ## 12.5 Pointer to Function

Like a (data) object, the code generated for a function body is placed in memory somewhere, so it has an address. We can have a pointer to a function just as we can have a pointer to an object. However, for a variety of reasons — some related to machine architecture and others to system design — a pointer to function does not allow the code to be modified. There are only two things one can do to a function: call it and take its address. The pointer obtained by taking the address of a function can then be used to call the function. For example:

```
```cpp
void error(string s) { /* ... */ }

void (*efct)(string);    // pointer to function taking a string argument and returning nothing

void f()
{
    efct = &error;       // efct points to error
    efct("error");       // call error through efct
}
```
```

The compiler will discover that efct is a pointer and call the function pointed to. That is, dereferencing a pointer to function using * is optional. Similarly, using & to get the address of a function is optional:

```
```cpp
void (*f1)(string) = &error;    // OK: same as = error
void (*f2)(string) = error;     // OK: same as = &error

void g()
{
    f1("Vasa");       // OK: same as (*f1)("Vasa")
    (*f1)("Mary Rose"); // OK: as f1("Mary Rose")
}
```
```

Pointers to functions have argument types declared just like the functions themselves. In pointer assignments, the complete function type must match exactly. For example:

```
```cpp
void (*pf)(string);    // pointer to void(string)
void f1(string);       // void(string)
int f2(string);        // int(string)
void f3(int*);         // void(int*)
```
```