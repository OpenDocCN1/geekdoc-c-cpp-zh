+   - A local scope: between `{ ... }` braces of a block or in a function argument list
+   - A statement scope: e.g., in a for-statement

The main purpose of a scope is to keep names local, so that they won't interfere with names declared elsewhere. For example:

```
void f(int x)        // f is global; x is local to f
{
    int z = x+7;     // z is local
}

int g(int x)         // g is global; x is local to g
{
    int f = x+2;     // f is local
    return 2*f;
}
```

Or graphically:

![](bbox=[0.37, 0.47, 0.58, 0.62])

Here f()'s x is different from g()'s x. They don't "clash" because they are not in the same scope: f()'s x is local to f and g()'s x is local to g. Two incompatible declarations in the same scope are often referred to as a clash. Similarly, the f defined and used within g() is (obviously) not the function f().

Here is a logically equivalent but more realistic example of the use of local scope:

```
int max(int a, int b)        // max is global; a and b are local
{
    return (a>=b) ? a : b;
}

int abs(int a)               // not max()'s a
{
    return (a<0) ? -a : a;
}
```