# The return Statement

+   - `return` statement used to exit function, passing specified return value (if any) back to caller
+   - code in function executes until `return` statement is reached or execution falls off end of function
+   - if function return type is not `void`, `return` statement takes single parameter indicating value to be returned
+   - if function return type is `void`, function does not return any value and `return` statement takes either no parameter or expression of type `void`
+   - falling off end of function equivalent to executing `return` statement with no value
+   - example:

```
```cpp
double unit_step(double x) {
    if (x >= 0.0) {
        return 1.0; // exit with return value 1.0
    }
    return 0.0; // exit with return value 0.0
}
```
```