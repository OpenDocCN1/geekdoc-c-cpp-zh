# # Catching Exceptions

+   - exception can be caught by catch clause of try-catch block
+   - code that might throw exception placed in try block
+   - code to handle exception placed in catch block
+   - try-catch block can have multiple catch clauses
+   - catch clauses checked for match in order specified and only first match used
+   - catch (...) can be used to catch any exception
+   - example:

```
try {
    // code that might throw exception
}
catch (const std::logic_error& e) {
    // handle logic_error exception
}
catch (const std::runtime_error& e) {
    // handle runtime_error exception
}
catch (...) {
    // handle other exception types
}
```