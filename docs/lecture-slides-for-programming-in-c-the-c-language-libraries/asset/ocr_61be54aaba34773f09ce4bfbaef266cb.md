+   - caught exception can be rethrown by **throw** statement with no operand

+   - example:

```
try {
    // code that may throw exception
}
catch (...) {
    throw; // rethrow caught exception
}
```