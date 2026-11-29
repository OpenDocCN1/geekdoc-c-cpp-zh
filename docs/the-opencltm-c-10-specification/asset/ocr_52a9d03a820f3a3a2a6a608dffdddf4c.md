| Function | Min Accuracy - ULP values [32] |
|---|---|
| tanh | Defined for x in the domain [-88, 88]. For x in [-2^-10, 2^10], derived implementations implement as x. For x outside of [-2^-10, 2^10], derived implementations implement as ( exp(x) - exp(-x) ) / ( exp(x) + exp(-x) ). For non-derived implementations, the error is <= 8192 ULP. |
| tanpi(x) | Derived implementations implement this as tan(x * M_PI_F). For non-derived implementations, the error is <= 8192 ulp for x in the domain [-1, 1]. |
| x * y + z | Implemented either as a correctly rounded fma or as a multiply and an add both of which are correctly rounded. |

ULP values for double precision built-in math functions table describes the minimum accuracy of double precision floating-point arithmetic operations given as ULP values. The reference value used to compute the ULP value of an arithmetic operation is the infinitely precise result.

Table 38. ULP values for double precision built-in math functions

| Function | Min Accuracy - ULP values [32] |
|---|---|
| x + y | Correctly rounded |
| x - y | Correctly rounded |
| x * y | Correctly rounded |
| 1.0 / x | Correctly rounded |
| x / y | Correctly rounded |
| acos | <= 4 ulp |
| acospi | <= 5 ulp |
| asin | <= 4 ulp |
| asinpi | <= 5 ulp |
| atan | <= 5 ulp |
| atan2 | <= 6 ulp |
| atanpi | <= 5 ulp |
| atan2pi | <= 6 ulp |
| acosh | <= 4 ulp |
| asinh | <= 4 ulp |
| atanh | <= 5 ulp |
| cbrt | <= 2 ulp |
| ceil | Correctly rounded |
| copysign | 0 ulp |
| cos | <= 4 ulp |