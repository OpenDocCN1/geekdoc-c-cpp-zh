# 11. Consider the following recursive function:

```
void exercise(int x)
{
    if (x > 0 && x < 10)
    {
        cout << x << " ";
        exercise(x + 1);
    }
}
```

What is the output of the following statements? (4, 6)

+   a. exercise(); b. exercise(5); c. exercise(10); d. exercise(-5);

# 12. Consider the following function:

```
int test(int x, int y)
{
    if (x <= y)
        return y - x;
    else
        return test(x - 1, y + 1);
}
```

What is the output of the following statements? (4, 6)

+   a. cout << test(3, 100) << endl;
+   b. cout << test(15, 7) << endl;

# 13. Consider the following function:

```
int func(int x)
{
    if (x == 0)
        return 2;
    else if (x == 1)
        return 3;
    else
        return (func(x - 1) + func(x - 2));
}
```

What is the output of the following statements? (4, 6)

+   a. cout << func(0) << endl;
+   b. cout << func(1) << endl;
+   c. cout << func(2) << endl;
+   d. cout << func(5) << endl;

# 14. Consider the following recursive function:

```
void recFun(int x, int y)
{
    if (x > 0 && y > 0)
    {
```