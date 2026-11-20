# # Inlining of a Function

+   - inlining of isEven function transforms code fragment 1 into code fragment 2

+   - Code fragment 1:

```
```cpp
inline bool isEven(int x) {
    return x % 2 == 0;
}

void myFunction() {
    int i = 3;
    bool result = isEven(i);
}
```
```

+   - Code fragment 2:

```
```cpp
void myFunction() {
    int i = 3;
    bool result = (i % 2 == 0);
}
```
```