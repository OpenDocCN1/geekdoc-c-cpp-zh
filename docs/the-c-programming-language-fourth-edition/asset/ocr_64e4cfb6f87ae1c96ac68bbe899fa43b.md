Compared to the overloaded **print()**, we have to remember several names and remember to use those correctly. This can be tedious, defeats attempts to do generic programming (§4.5), and generally encourages the programmer to focus on relatively low-level type issues. Because there is no overloading, all standard conversions apply to arguments to these functions. It can also lead to errors.

In the previous example, this implies that only one of the four calls with doubtful semantics is caught by the compiler. In particular, two calls rely on error-prone narrowing (§2.2.2, §10.5).

Thus, overloading can increase the chances that an unsuitable argument will be rejected by the compiler.

# 12.3.2 Overloading and Return Type

Return types are not considered in overload resolution. The reason is to keep resolution for an individual operator (§18.2.1, §18.2.5) or function call context-independent. Consider: **float sqrt(float);**

```
double sqrt(double);

ptg10564057

void f(double da, float fla)
{

float fl = sqrt(da);
// call sqrt(double)

double d = sqrt(da); // call sqrt(double)

fl = sqrt t(fla);
// call sqrt(float)

d = sqrt t(fla);
```