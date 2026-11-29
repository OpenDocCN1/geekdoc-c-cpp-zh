```
```
#include <opencl_convert>
using namespace cl;

kernel void Foo() {
    float4 f;

    // values implementation defined for
    // f > INT_MAX, f < INT_MIN or NaN
    int4   i1 = convert_cast<int4>(f);

    // values > INT_MAX clamp to INT_MAX, values < INT_MIN clamp
    // to INT_MIN. NaN should produce 0.
    // The rtz rounding mode is used to produce the integer
    // values.
    int4   i2 = convert_cast<int4,saturate::on>(f);

    // similar to convert_cast<int4>, except that floating-point
    // values are rounded to the nearest integer instead of
    // truncated
    int4   i3 = convert_cast<int4, rounding_mode::rte>(f);

    // similar to convert_cast<int4, saturate::on>, except that
    // floating-point values are rounded to the nearest integer
    // instead of truncated
    int4   i4 = convert_cast<int4, rounding_mode::rte,
    saturate::on>(f);
}
```
```

# Example 3

Examples of casting from integer to float vector type.

```
```
#include <opencl_convert>
using namespace cl;

kernel void Foo() {
    int4   i;

    // convert ints to floats using the default rounding mode.
    float4 f1 = convert_cast<float4>(i);

    // convert ints to floats. integer values that cannot
    // be exactly represented as floats should round up to the
    // next representable float.
    float4 f2 = convert_cast<float4, rounding_mode::rtp>(i);
}
```
```