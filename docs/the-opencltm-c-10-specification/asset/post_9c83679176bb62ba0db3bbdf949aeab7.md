
Returns `fmin(fmax(x, minval), maxval)`.

Results are undefined if `minval > maxval`.

## degrees

```
gentype degrees(gentype radians);
```

Converts radians to degrees, i.e. `(180 / π) * radians`.

## max

```
gentype max(gentype x, gentype y);
```

Returns `y` if `x < y`, otherwise it returns `x`. If `x` or `y` are `infinite` or `NaN`, the return values are undefined.

## min

```
gentype min(gentype x, gentype y);
```

Returns `y` if `y < x`, otherwise it returns `x`. If `x` or `y` are `infinite` or `NaN`, the return values are undefined.

## mix

```
gentype mix(gentype x, gentype y, gentype a);
```

Returns the linear blend of `x` and `y` implemented as:

```
x + (y - x) * a
```

`a` must be a value in the range `0.0 ... 1.0`. If `a` is not in the range `0.0 ... 1.0`, the return values are undefined.

## radians

```
gentype radians(gentype degrees);
```

Converts degrees to radians, i.e. `(π / 180) * degrees`.

## step

```
gentype step(gentype edge, gentype x);
```

Returns `0.0` if `x < edge`, otherwise it returns `1.0`.

## smoothstep

```cpp
gentype smoothstep(gentype edge0, gentype edge1, gentype x);
```

Returns `0.0` if `x <= edge0` and `1.0` if `x >= edge1` and performs smooth Hermite interpolation between `0` and `1` when `edge0 < x < edge1`. This is useful in cases where you would want a threshold function with a smooth transition.

This is equivalent to:

```cpp
gentype t;
t = clamp((x - edge0) / (edge1 - edge0), 0, 1);
return t * t * (3 - 2 * t);
```

Results are undefined if `edge0 >= edge1` or if `x`, `edge0` or `edge1` is a NaN.

## sign

```cpp
gentype sign(gentype x);
```

Returns `1.0` if `x > 0`, `-0.0` if `x = -0.0`, `+0.0` if `x = 0.0`, or `-1.0` if `x < 0`. Returns `0.0` if `x` is a NaN.

## 3.18. Geometric Functions

This section describes the OpenCL C++ library geometric functions that take scalar or vector arguments. Vector versions of geometric functions operate component-wise. Descriptions are always per-component. The geometric functions are implemented using the round to nearest even rounding mode.

- `floatn` is `float`, `float2`, `float3` or `float4`.
- `halfn [4]` is `half`, `half2`, `half3` or `half4`.
- `doublen [18]` is `double`, `double2`, `double3` or `double4`.

### 3.18.1. Header `<opencl_geometric>` Synopsis

```cpp
namespace cl
{
#ifdef cl_khr_fp16
half3 cross(half3 p0, half3 p1);
half4 cross(half4 p0, half4 p1);
half dot(half p0, half p1);
half dot(half2 p0, half2 p1);
half dot(half3 p0, half3 p1);
half dot(half4 p0, half4 p1);
half distance(half p0, half p1);
half distance(half2 p0, half2 p1);
half distance(half3 p0, half3 p1);
half distance(half4 p0, half4 p1);
half length(half t);
half length(half2 t);
half length(half3 t);
half length(half4 t);
half normalize(half t);
half2 normalize(half2 t);
half3 normalize(half3 t);
half4 normalize(half4 t);
#endif

#ifdef cl_khr_fp64
double3 cross(double3 p0, double3 p1);
double4 cross(double4 p0, double4 p1);
double dot(double p0, double p1);
double dot(double2 p0, double2 p1);
double dot(double3 p0, double3 p1);
double dot(double4 p0, double4 p1);
double distance(double p0, double p1);
double distance(double2 p0, double2 p1);
double distance(double3 p0, double3 p1);
double distance(double4 p0, double4 p1);
double length(double t);
double length(double2 t);
double length(double3 t);
double length(double4 t);
double normalize(double t);
double2 normalize(double2 t);
double3 normalize(double3 t);
double4 normalize(double4 t);
#endif

float3 cross(float3 p0, float3 p1);
float4 cross(float4 p0, float4 p1);
float dot(float p0, float p1);
float dot(float2 p0, float2 p1);
float dot(float3 p0, float3 p1);
float dot(float4 p0, float4 p1);
float distance(float p0, float p1);
float distance(float2 p0, float2 p1);
float distance(float3 p0, float3 p1);
float distance(float4 p0, float4 p1);
float length(float t);
float length(float2 t);
float length(float3 t);
float length(float4 t);
float normalize(float t);
float2 normalize(float2 t);
float3 normalize(float3 t);
float4 normalize(float4 t);

float fast_distance(float p0, float p1);
float fast_distance(float2 p0, float2 p1);
float fast_distance(float3 p0, float3 p1);
float fast_distance(float4 p0, float4 p1);
float fast_length(float t);
float fast_length(float2 t);
float fast_length(float3 t);
float fast_length(float4 t);
float fast_normalize(float t);
float2 fast_normalize(float2 t);
float3 fast_normalize(float3 t);
float4 fast_normalize(float4 t);
}
```

## 3.18.2. Geometric operations

## cross

```cpp
float4 cross(float4 p0, float4 p1);
float3 cross(float3 p0, float3 p1);
double4 cross(double4 p0, double4 p1);
double3 cross(double3 p0, double3 p1);
half4 cross(half4 p0, half4 p1);
half3 cross(half3 p0, half3 p1);
```

Returns the cross product of p0.xyz and p1.xyz. The w component of float4 result returned will be 0.0.

## dot

```cpp
float dot(floatn p0, floatn p1);
double dot(doublen p0, doublen p1);
half dot(halfn p0, halfn p1);
```

Compute dot product.

## distance

```cpp
float distance(floatn p0, floatn p1);
double distance(doublen p0, doublen p1);
halfn distance(halfn p0, halfn p1);
```

Returns the distance between `p0` and `p1`.

This is calculated as `length(p0 - p1)`.

## length

```cpp
float length(floatn p);
double length(doublen p);
halfn length(halfn p);
```

Return the length of vector `p`, i.e., $\sqrt{p.x^2 + p.y^2 + ...}$

## normalize

```cpp
floatn normalize(floatn p);
doublen normalize(doublen p);
halfn normalize(halfn p);
```

Returns a vector in the same direction as `p` but with a length of `1`.

## fast_distance

```cpp
float fast_distance(floatn p0, floatn p1);
```

Returns `fast_length(p0 - p1)`.

## fast_length

```cpp
float fast_length(floatn p);
```

Returns the length of vector `p` computed as:

```
half sqrt(p.x^2 + p.y^2 + ...)
```

## fast_normalize

```cpp
floatn fast_normalize(floatn p);
```

Returns a vector in the same direction as `p` but with a length of 1. `fast_normalize` is computed as:

```
p * half_rsqrt(p.x^2 + p.y^2 + ...)
```

The result shall be within 8192 ulps error from the infinitely precise result of

```
if (all(p == 0.0f))
    result = p;
else
    result = p / sqrt(p.x^2 + p.y^2 + ... );
```

with the following exceptions:

- If the sum of squares is greater than `FLT_MAX` then the value of the floating-point values in the result vector are undefined.
- If the sum of squares is less than `FLT_MIN` then the implementation may return back `p`.
- If the device is in “denorms are flushed to zero” mode, individual operand elements with magnitude less than `sqrt(FLT_MIN)` may be flushed to zero before proceeding with the calculation.

## 3.19. Math Functions

The list of the OpenCL C++ library math functions is described in Trigonometric functions, Logarithmic functions, Exponential functions, Floating-point functions, Comparison functions, and Other functions sections.

The built-in math functions are categorized into the following:

- A list of built-in functions that have scalar or vector argument versions.
- A list of built-in functions that only take scalar float arguments.

The vector versions of the math functions operate component-wise. The description is per-component.

The built-in math functions are not affected by the prevailing rounding mode in the calling environment, and always return the same value as they would if called with the round to nearest even rounding mode.

Here gentype matches: `halfn` [4], `floatn` or `doublen` [18]

### 3.19.1. Header `<opencl_math>` Synopsis

```cpp
namespace cl
{
//trigonometric functions
gentype acos(gentype x);
gentype acosh(gentype x);
gentype acospi(gentype x);
gentype asin(gentype x);
gentype asinh(gentype x);
gentype asinpi(gentype x);
gentype atan(gentype x);
gentype atanh(gentype x);
gentype atanpi(gentype x);
gentype atan2(gentype y, gentype x);
gentype atan2pi(gentype y, gentype x);
gentype cos(gentype x);
gentype cosh(gentype x);
gentype cospi(gentype x);
gentype sin(gentype x);
gentype sincos(gentype x, gentype * cosval);
gentype sinh(gentype x);
gentype sinpi(gentype x);
gentype tan(gentype x);
gentype tanh(gentype x);
gentype tanpi(gentype x);

//power functions
gentype cbrt(gentype x);
gentype pow(gentype x, gentype y);
gentype pown(gentype x, intn y);
gentype powr(gentype x, gentype y);
gentype rootn(gentype x, intn y);
gentype rsqrt(gentype x);
gentype sqrt(gentype x);

//logarithmic functions
intn ilogb(gentype x);
gentype lgamma(gentype x);
gentype lgamma_r(gentype x, intn* signp);
gentype log(gentype x);
gentype logb(gentype x);
gentype log2(gentype x);
gentype log10(gentype x);
gentype log1p(gentype x);

//exponential functions
gentype exp(gentype x);
gentype expm1(gentype x);
gentype exp2(gentype x);
gentype exp10(gentype x);
gentype ldexp(gentype x, intn k);

//floating-point functions
gentype ceil(gentype x);
gentype copysign(gentype x, gentype y);
gentype floor(gentype x);
```
