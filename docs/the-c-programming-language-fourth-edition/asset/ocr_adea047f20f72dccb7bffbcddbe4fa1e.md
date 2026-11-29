```
}
}
```

# 232 Statements

# Chapter

9

Such a mistake can easily occur when a new enumerator is added during maintenance.

Testing for an “impossible” enumerator value is best done separately.

# 9.4.2.1 Declarations in Cases

It is possible, and common, to declare variables within the block of a switch-statement. However, it is not possible to bypass an initialization. For example:

```
void f(int i)
{
switch (i) {
case 0:
int x;
// uninitialized
int y = 3;
// error : declaration can be bypassed (explicitly initialized)
string s;
```