+   consider code:

```
void increment(int& x) {
    ++x;
}

void func() {
    int i = 0;
    increment(i); // i is incremented
    // i is now 1
}
```

+   when func calls increment, reference x in increment is bound to object i in func (i.e., x becomes alias for i):

![](bbox=[0.383, 0.553, 0.528, 0.688])

+   when code in increment executes, x is incremented, which is alias for i in func:

![](bbox=[0.383, 0.79, 0.528, 0.925])