Check that the precondition holds and throw an exception if it does not.

[4]

Check that the precondition holds and terminate the program if it does not.

If a postconditon fails, there was either an unchecked precondition or a programming error. §13.4

discusses ways to represent alternative strategies for checking.

# ## 12.5 Pointer to Function

Like a (data) object, the code generated for a function body is placed in memory somewhere, so it has an address. We can have a pointer to a function just as we can have a pointer to an object.

However, for a variety of reasons – some related to machine architecture and others to system design – a pointer to function does not allow the code to be modified. There are only two things one can do to a function: call it and take its address. The pointer obtained by taking the address of a function can then be used to call the function. For example:

```
void error(string s) { /* ... */ }

void (*efct)(string); // pointer to function taking a string argument and returning nothing void f()
{
    efct = &error;
    // efct points to error
    efct("error"); // call error through efct
}
```