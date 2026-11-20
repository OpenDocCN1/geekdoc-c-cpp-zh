+   - consider code:

```
void func(int* a, int* b, int* c) {
    *a = 42;
    *b = 0;
    *c = *a;
}
```

+   - at first glance, might seem that code can be optimized to yield:

```
void func(int* a, int* b, int* c) {
    *a = 42;
    *b = 0;
    *c = 42;
}
```

+   - above optimized code is incorrect, since a might equal b, in which case *c should be assigned 0, not 42