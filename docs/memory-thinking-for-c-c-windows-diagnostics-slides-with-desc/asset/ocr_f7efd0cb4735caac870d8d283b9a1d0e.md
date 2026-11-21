```
```c
int *foo()
{
    int a = 0;
    return &a;
}
```
```

In the caller, we save that value at that address in the `i` variable. Then we call the `bar` function:

```
```c
int *p = foo();
int i = *p;
bar();
int j = *p;
```
```

When we enter the `bar` function, the corresponding stack frame is created. The function code also initializes the local variable `a` with 1. Coincidentally, the variable `a` occupies the same stack memory location as the local variable `a` in the previous `foo` function call:

```
```c
void bar()
{
    int a = 1;
}
```
```

Upon the return from the `bar` function, we dereference the same `p` address but get a different value:

```
```c
int *p = foo();
int i = *p;
bar();
int j = *p;
assert(i == j);
```
```