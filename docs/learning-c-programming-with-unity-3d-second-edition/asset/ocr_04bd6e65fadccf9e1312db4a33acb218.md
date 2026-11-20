```
bool NumbersAreTheSame(int a, int b)
{
    bool returnValue;
    if (a == b)
    {
        returnValue = true;
    }
    else
    {
        returnValue = false;
    }
    return returnValue;
}
```

In this case, if both a and b are the same number, then the function returns true. If the two numbers are different, then the function returns false. This works well, but we can also shorten this code by a couple of lines if we use more than one return.

```
bool NumbersAreTheSameSimple(int a, int b)
{
    if (a == b)
    {
        return true;
    }
    else
    {
        return false;
    }
}
```

The return keyword can appear in more than one place. However, this can cause some problems. If we return a value based on only a limited case, then the compiler will catch this problem.

```
bool ~~NumbersAreTheSameSimple~~(int a, int b)
{
    if (a == b)
    {
        return true;
    }
    // else
    // {
    //     return false;
    // }
}
```