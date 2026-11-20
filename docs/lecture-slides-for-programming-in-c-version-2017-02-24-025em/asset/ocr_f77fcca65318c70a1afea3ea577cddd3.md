+   - every pointer is associated with two objects: pointer itself and pointee (i.e., object to which pointer points)
+   - const qualifier can be applied to each of pointer (i.e., top-level qualifier) and pointee

```
int i = 42; // pointee
// p is pointer to int i
// for example:
// int* p = &i;
// const int* p = &i;
// int* const p = &i;
// const int* const p = &i;
```

![](bbox=[0.58, 0.4, 0.92, 0.83])