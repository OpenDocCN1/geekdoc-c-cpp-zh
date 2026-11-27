will be an array of pointers. The elements of the array are pointers to doubles. The following statement shows how the `aaptr` member will be declared.

```
double **aaptr;
```

Since the `aaptr` member will point to an array of pointers, it is a pointer-to-a-pointer. That is why two asterisks appear in the declaration statement. The pointer that `aaptr` points to is a pointer to a double. Figure 10-10 illustrates `aaptr` as a pointer to an array of pointers-to-doubles.

# Figure 10-10

![](bbox=[0.05, 0.34, 0.45, 0.55])

We will refer to the array of pointers as the `aaptr` array. Once the `aaptr` array is allocated in memory, its elements will be initialized so they point to the elements of the `donations` array, as illustrated in Figure 10-11.

# Figure 10-11