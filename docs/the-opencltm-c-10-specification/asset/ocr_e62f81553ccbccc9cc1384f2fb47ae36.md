| Rounding Mode | Description |
|---|---|
| rte | Round to nearest even |
| rtz | Round toward zero |
| rtp | Round toward positive infinity |
| rtn | Round toward negative infinity |

If a rounding mode is not specified, conversions to integer type use the rtz (round toward zero) rounding mode and conversions to floating-point type [5] uses the rte rounding mode.

# 3.2.4. Out-of-Range Behavior and Saturated Conversions

When the conversion operand is either greater than the greatest representable destination value or less than the least representable destination value, it is said to be out-of-range. The result of out-of-range conversion is determined by the conversion rules specified by the C++14 specification in chapter 4.9. When converting from a floating-point type to integer type, the behavior is implementation-defined.

Conversions to integer type may opt to convert using the optional saturation mode. When in saturated mode, values that are outside the representable range shall clamp to the nearest representable value in the destination format. (NaN should be converted to 0).

Conversions to floating-point type shall conform to IEEE-754 rounding rules. The convert_cast operator with a saturate argument may not be used for conversions to floating-point formats.

# 3.2.5. Examples

# Example 1

Examples of casting between two vector types with saturation.

```
```cpp
#include <opencl_convert>
using namespace cl;

kernel void Foo() {
    short4 s;
    // negative values clamped to 0
    ushort4 u = convert_cast<ushort4, saturate::on>(s);

    // values > CHAR_MAX converted to CHAR_MAX
    // values < CHAR_MIN converted to CHAR_MIN
    char4 c = convert_cast<char4, saturate::on>(s);
}
```
```

# Example 2

Examples of casting from float to integer vector type with saturation and rounding mode specified.