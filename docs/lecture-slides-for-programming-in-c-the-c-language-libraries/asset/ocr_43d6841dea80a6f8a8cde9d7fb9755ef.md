+   consider code:

```
void increment(int x) {
    ++x;
}

void func() {
    int i = 0;
    increment(i); // i is not modified
    // i is still 0
}
```

+   when func calls increment, parameter passing copies value of i in func to local variable x in increment:

![](bbox=[0.27, 0.565, 0.66, 0.685])

+   when code in increment executes, local variable x is incremented (not i in func):

![](bbox=[0.27, 0.795, 0.66, 0.915])