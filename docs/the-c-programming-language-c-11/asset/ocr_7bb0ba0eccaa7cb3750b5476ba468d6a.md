```
void print_int(int);
void print_char(char);
void print_string(const char*); // C-style string

void g(int i, char c, const char* p, double d)
{
    print_int(i);     // OK
    print_char(c);    // OK
    print_string(p);  // OK

    print_int(c);     // OK? calls print_int(int(c)), prints a number
    print_char(i);    // OK? calls print_char(char(i)), narrowing
    print_string(i);  // error
    print_int(d);     // OK? calls print_int(int(d)), narrowing
}
```

Compared to the overloaded print(), we have to remember several names and remember to use those correctly. This can be tedious, defeats attempts to do generic programming (§4.5), and generally encourages the programmer to focus on relatively low-level type issues. Because there is no overloading, all standard conversions apply arguments to these functions. It can also lead to errors. In the previous example, this implies that only one of the four calls with dubious semantics is caught by the compiler. In particular, two calls rely on error-prone narrowing (§2.2.2, §10.5). Thus, overloading can increase the chances that an unsuitable argument will be rejected by the compiler.

# 12.3.2 Overloading and Return Type

Return types are not considered in overload resolution. The reason is to keep resolution for an individual operator (§18.2.1, §18.2.5) or function call context-independent. Consider:

```
float sqrt(float);
double sqrt(double);

void f(double d, float fla)
{
    float f1 = sqrt(d);   // call sqrt(double)
    double d = sqrt(d);   // call sqrt(double)
    fl = sqrt(f1a);       // call sqrt(float)
    d = sqrt(f1a);        // call sqrt(float)
}
```

If the return type were taken into account, it would no longer be possible to look at a call of sqrt() in isolation and determine which function was called.

# 12.3.3 Overloading and Scope

Overloading takes place among the members of an overload set. By default, that means the functions of a single scope; functions declared in different non-namespace scopes do not overload. For example: