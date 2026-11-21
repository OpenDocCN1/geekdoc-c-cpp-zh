```
```cpp
if (123 < 10)
{
    cout << 123 << endl;
}
else // n is two or more digits long:
{
    write_vertical(123 / 10);
    cout << (123 % 10) << endl;
}
```
// Computation will stop here until the recursive call returns.
```

Since 123 is not less than 10, the logical expression in the `if-else` statement is `false`, so the `else` part is executed. However, the `else` part begins with the following function call:

```
write_vertical(n / 10);
```

which (since n is equal to 123) is the call

```
write_vertical(123 / 10);
```

which is equivalent to

```
write_vertical(12);
```

When execution reaches this recursive call, the current function computation is placed in suspended animation and this recursive call is executed. When this recursive call is finished, the execution of the suspended computation will return to this point, and the suspended computation will continue from this point.

The recursive call

```
write_vertical(12);
```

is handled just like any other function call. The argument 12 is substituted for the parameter n and the body of the function is executed. After substituting 12 for n, there are two computations, one suspended and one active, as follows:

![](bbox=[0.14, 0.64, 0.75, 0.82])

Since 12 is not less than 10, the Boolean expression in the `if-else` statement is `false` and so the `else` part is executed. However, as you already saw, the `else` part begins with a recursive call. The argument for the recursive call is n / 10, which