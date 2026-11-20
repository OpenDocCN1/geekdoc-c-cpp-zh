# undefined_operand.cpp

```
```cpp
int test() {
    int x;
    return x + 1;
}
```
```

# clang-tidy output:

```
```
undefined_operand.cpp:3:11: warning: The left operand of '+' is a
        garbage value [clang-analyzer-core.UndefinedBinaryOperatorResult]
    return x + 1;
         ^
undefined_operand.cpp:2:2: note: 'x' declared without an initial value
    int x;
    ^
undefined_operand.cpp:3:11: note: The left operand of '+' is a garbage
        value
    return x + 1;
         ^
```
```