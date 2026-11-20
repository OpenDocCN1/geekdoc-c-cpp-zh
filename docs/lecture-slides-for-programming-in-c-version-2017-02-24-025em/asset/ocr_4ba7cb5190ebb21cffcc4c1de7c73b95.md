# # Pass By Reference

```
void func() {
    int i = 0;
    increment(i); // i is incremented
}
```

![](bbox=[0.42, 0.3, 0.78, 0.62])

```
void increment(int& x) {
    ++x;
}
```