```
void f(int x)
{
    try {
        Vector v(x); // may throw
        // ...
    }
    catch (Bad_size bs) {
        cerr << "Vector with bad size (" << bs.sz << ")\n";
        // ...
    }
}
```

A "catch all" clause can be used to catch every exception:

```
try {
    // ...
} catch (...) { // catch all exceptions
    // ...
}
```

Usually, the RAII ("Resource Acquisition Is Initialization") technique is better (simpler, easier, more reliable) than using lots of explicit trys and catches; see §19.5.

A throw without an argument (i.e., throw;) re-throws the current exception.

For example:

```
try {
    // ...
} catch (Some_exception& e) {
    // do local cleanup
    throw; // let my caller do the rest
}
```

You can define your own types for use as exceptions. The standard library defines a few exception types that you can also use; see §B.2.1. Never use a built-in type as an exception (someone else might have done that and your exceptions might be confused with those).

When an exception is thrown, the run-time support system for C++ searches "up the call stack" for a catch-clause with a type that matches the type of the object thrown; that is, it looks through try-statements in the function that threw, then through the function that called the function that threw, then through the function that called the function that called, etc., until it finds a match. If it doesn't find a match, the program terminates. In each function encountered in