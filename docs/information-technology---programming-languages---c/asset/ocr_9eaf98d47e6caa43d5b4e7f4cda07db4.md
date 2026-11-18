# Table 120 — Header <cstdlib> synopsis

| Type | Name(s) |
| :--- | :--- |
| Macro: | RAND_MAX |
| Types: | div_t ldiv_t lldiv_t |
| Functions: | abs ldiv rand |
| | div llabs srand |
| | labs lldiv |

+   7 The added signatures are:
+   ```
+   long abs(long); // labs()
+   long long abs(long long); // llabs()
+   ldiv_t div(long, long); // ldiv()
+   lldiv_t div(long long, long long); // lldiv()
+   ```

8 In addition to the double versions of the math functions in <cmath>, C++ adds float and long double overloaded versions of these functions, with the same semantics.

+   9 The added signatures are:
+   ```
+   float abs(float);
+   float acos(float);
+   float asinh(float);
+   float asin(float);
+   float atan2(float, float);
+   float atan(float);
+   float atanh(float);
+   float cbrt(float);
+   float ceil(float);
+   float copysign(float, float);
+   float cos(float);
+   float cosh(float);
+   float erf(float);
+   float erfc(float);
+   float exp(float);
+   float exp2(float);
+   float expm1(float);
+   float fabs(float);
+   float fdim(float, float);
+   float floor(float);
+   float fma(float, float, float);
+   float fmax(float, float);
+   float fmin(float, float);
+   float fmod(float, float);
+   float frexp(float, int*);
+   float hypot(float, float);
+   int ilogb(float);
+   float ldexp(float, int);
+   float lgamma(float);
+   long long llrint(float);
+   long long llround(float);
+   ```