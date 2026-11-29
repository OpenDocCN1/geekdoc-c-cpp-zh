```
// call sqrtf(float)
}
```

If the return type were taken into account, it would no longer be possible to look at a call of sqrt() in isolation and determine which function was called.

# 12.3.3 Overloading and Scope

Overloading takes place among the members of an overload set. By default, that means the functions of a single scope; functions declared in different non-namespace scopes do not overload. For example:

Section 12.3.3

Overloading and Scope

```
void f(int);
void g()
{
void f(double);
f(1); // call f(double)
}
```

Clearly, f(int) would have been the best match for f(1), but only f(double) is in scope. In such cases, local declarations can be added or subtracted to get the desired behavior. As always, intentional hiding can be a useful technique, but unintentional hiding is a source of surprises.

A base class and a derived class provide different scopes so that overloading between a base class function and a derived class function doesn't happen by default. For example: struct Base {