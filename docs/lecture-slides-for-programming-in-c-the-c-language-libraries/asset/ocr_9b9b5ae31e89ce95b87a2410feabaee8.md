# Rethrowing Example: Exception Dispatcher Idiom

```
void handle_exception() {
    try {throw;};
    catch (const exception_1& e) {
        log_error("exception_1 occurred");
        // ...
    }
    catch (const exception_2& e) {
        log_error("exception_2 occurred");
        // ...
    }
    // ...
}
// ...
void func() {
    try {operation();};
    catch (...) {handle_exception();};
    // ...
    try {another_operation();};
    catch (...) {handle_exception();};
}
```

+   allows reuse of exception handling code