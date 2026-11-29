```
```cpp
void f(int);
void f(double);

void g(int i, double d)
{
    f(i);                 // call f(int)
    f(double(i));         // error: [] doesn't do int to floating conversion
    
    f(d);                 // call f(double)
    // error: [] doesn't truncate
    f(static_cast<int>(d)); // call f(int) with a truncated value

    f(round(d));          // call f(double) with a rounded value
    f(static_cast<int>(round(d))); // call f(int) with a rounded value
                              // if the d is overflows the int, this still truncates
}
```
```

I don't consider truncation of floating-point numbers (e.g., **7.9 to 7** "well behaved," so having to be explicit when you want it is a good thing. If rounding is desirable, we can use the standard-library function *round()*; it performs "conventional 4/5 rounding," such as **7.9 to 8** and **7.4 to 7**.

It sometimes comes as a surprise that []-construction doesn't allow **int** to **double** conversion, but if (as is not uncommon) the size of an **int** is the same as the size of a **double**, then some such conversions must lose information. Consider:

```
```cpp
static_assert(sizeof(int)==sizeof(double), "unexpected sizes");

int x = numeric_limits<int>::max(); // largest possible integer
double d = x;
int y = x;
```
```

We will not get **x==y**. However, we can still initialize a **double** with an integer literal that can be represented exactly. For example:

```
```cpp
double d { 1234 };   // fine
```
```

Explicit qualification with the desired type does not enable ill-behaved conversions. For example:

```
```cpp
void g2(char* p)
{
    int x = int(p);     // error: no char* to int conversion
    using Pint = int*;
    int* p2 = Pint(p);  // error: no char* to int* conversion
    // ...
}
```
```

For **T(y)**, "reasonably well behaved" is defined as having a "non-narrowing" (§10.5) conversion from **v** to **T** or having an appropriate constructor for **T** (§17.3).

The constructor notation **T()** is used to express the default value of type **T**. For example: