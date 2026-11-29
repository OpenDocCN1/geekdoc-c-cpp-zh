```
```cpp
void h()
{
    try {
        // ... code that might throw an exception ...
    }
    catch (std::exception& err) {
        if (can handle it completely) {
            // ... handle it ...
            return;
        }
        else {
            // ... do what can be done here ...
            throw; // rethrow the exception
        }
    }
}
```
```

A rethrow is indicated by a **throw** without an operand. A rethrow may occur in a **catch**-clause or in a function called from a **catch**-clause. If a rethrow is attempted when there is no exception to rethrow, `std::terminate()` (§13.5.2.5) will be called. A compiler can detect and warn about some, but not all, such cases.

The exception rethrow is the original exception caught and not just the part of it that was accessible as an exception. For example, had an `out_of_range` been thrown, `h()` would catch it as a plain `exception`, but `throw;` would still rethrow it as an `out_of_range`. Had I written `throw err;` instead of the simpler `throw;`, the exception would have been sliced (§17.5.1.4) and `h()`'s caller could not have caught it as an `out_of_range`.

# ## 13.5.2.2 Catch Every Exception

In `<stdexcept>`, the standard library provides a small hierarchy of exception classes with a common base `exception` (§30.4.1.1). For example:

```
```cpp
void m()
{
    try {
        // ... do something ...
    }
    catch (std::exception& err) { // handle every standard-library exception
        // ... cleanup ...
        throw;
    }
}
```
```

This catches every standard-library exception. However, the standard-library exceptions are just one set of exception types. Consequently, you cannot catch every exception by catching `std::exception`. If someone (unwisely) threw an `int` or an exception from some application-specific hierarchy, it would not be caught by the handler for `std::exception`s.

However, we often need to deal with every kind of exception. For example, if `m()` is supposed to leave some pointers in the state in which it found them, then we can write code in the handler to