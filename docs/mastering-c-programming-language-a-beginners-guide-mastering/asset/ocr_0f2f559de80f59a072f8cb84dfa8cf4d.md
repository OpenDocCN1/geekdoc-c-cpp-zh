characteristics that allow us to tell the compiler a little bit more than just the code statement. The term “probable” is one such example.

# Example:

```
int d(int j)
{
    switch (j) {
    case 1:
        [[fallthrough]];
        [[likely]] case 2 : return 1;
    }
    return -1;
}
```

When a statement is preceded by a likely, the compiler does specific optimizations on that statement, improving the code’s overall performance.

+   • Suppressing specific warnings and faults in the code that the author meant to have: Rarely, a programmer may purposely try to produce incorrect code, which will be discovered by the compiler and reported as an error or a warning. An unused variable that has been kept in that state for a specific reason, or a switch statement with the break statements not inserted after some instances to cause fall-through situations, are two examples. C++ has properties like [maybe unused] and [[fallthrough]] that prevent the compiler from issuing warnings or errors in such situations, allowing to avoid problems and warnings.