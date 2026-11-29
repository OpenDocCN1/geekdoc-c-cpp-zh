exactly the same set of values as a `T` argument by passing the value in a temporary, if necessary. For example:

```
~~~cpp
float fsqr(const float&); // Fortran-style sqrt taking a reference argument

void g(double d)
{
    float r = fsqr(2.0);       // pass reference to temp holding 2.0f
    r = fsqr(r);               // pass reference to r
    r = fsqr(d);               // pass reference to temp holding static_cast<float>(d)
}
~~~
```

Disallowing conversions for non-`const` reference arguments (§7.7) avoids the possibility of silly mistakes arising from the introduction of temporaries. For example:

```
~~~cpp
void update(float& i);

void g(double d, float r)
{
    update(2.0f);       // error: const argument
    update(r);          // pass reference to r
    update(d);          // error: type conversion required
}
~~~
```

Had these calls been allowed, `update()` would quietly have updated temporaries that immediately were deleted. Usually, that would come as an unpleasant surprise to the programmer.

If we wanted to be precise, pass-by-reference would be pass-by-value-reference because a function can also take rvalue references. As described in §7.7, an rvalue can be bound to an rvalue reference (but not to an lvalue reference) and an lvalue can be bound to an lvalue reference (but not to an rvalue reference). For example:

```
~~~cpp
void f(vector<int>&);          // (non-const) lvalue reference argument
void f(const vector<int>&);    // const lvalue reference argument
void f(vector<int>&&);         // rvalue reference argument

void g(vector<int>& vi, const vector<int>& cvi)
{
    f(vi);                     // call f(vector<int>&)
    f(cvi);                    // call f(const vector<int>&)
    f(vector<int>{1,2,3,4});   // call f(vector<int>&&)
}
~~~
```

We must assume that a function will modify an rvalue argument, leaving it good only for destruction or reassignment (§17.5). The most obvious use of rvalue references is to define move constructors and move assignments (§3.3.2, §17.5.2). I'm sure someone will find a clever use for `const-rvalue-reference` arguments, but so far, I have not seen a genuine use case.

Please note that for a template argument `T`, the template argument type deduction rules give `T&&` a significantly different meaning from `X&&` for a type `X` (§23.5.2.1). For template arguments, an rvalue reference is most often used to implement “perfect forwarding” (§23.5.2.1, §28.6.3).