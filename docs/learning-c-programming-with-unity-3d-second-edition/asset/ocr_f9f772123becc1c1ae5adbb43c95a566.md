# 5.7.1.1 A Basic Example

Here is a quick review class that has a function declared as `int MyNumber()` in the `Start()` function.

```
int MyNumber()
{
    return 7;
}

void Start()
{
    int a = MyNumber();
    Debug.Log(a);
}
```

When this code block is executed in the scene, 7 is printed to the Console panel. The function MyNumber() returned 7 when it was called. When we add some parameters to the function, we can make the return statement much more useful.

```
int MyAdd(int a, int b)
{
    return a + b;
}
```

```
void Start()
{
    int add = MyAdd(6, 7);
    Debug.Log(add);
}
```

In this fragment, we have `int MyAdd(int a, int b)`, which we then assign to `int a` in the `Start()` function. This prints 13 to the Console when run. We can skip a step to make the code a bit shorter.

```
Debug.Log(MyAdd(11, 12));
```

This code produces the same 13 being printed to the Console panel and should make it clear that the function can easily be used as a value.

# 5.7.2 Returning Objects

We can get something more interesting out of a function once it begins to return something more substantial than a simple number—this would be a more significant uses of return.