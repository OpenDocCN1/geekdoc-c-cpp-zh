+   lifetime of object is period of time in which object exists (e.g., block, function, global)

```
int x;

void wasteTime()
{
    int j = 10000;
    while (j > 0) {
        --j;
    }

    for (int i = 0; i < 10000; ++i) {
    }
}
```

+   in above example: x global scope and lifetime; j function scope and lifetime; i block scope and lifetime