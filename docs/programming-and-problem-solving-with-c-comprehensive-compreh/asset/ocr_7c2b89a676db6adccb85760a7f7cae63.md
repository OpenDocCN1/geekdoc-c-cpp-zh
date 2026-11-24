# 17. What's wrong with the following function?

```
void Maximum (int a, int b, int& max)
{
    if (a > b)
        max = a;

    else
        max = b;
    return max;
}
```

# 18. Using a reference parameter in a value-returning function makes which kind
of programming error more likely?

# Programming Warm-Up Exercises

+   1. The following program is written in a very poor style that uses global
+   variables instead of parameters and arguments, resulting in unwanted side
+   effects. Rewrite it using good style.