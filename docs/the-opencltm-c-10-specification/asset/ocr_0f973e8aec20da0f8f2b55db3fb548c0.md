the corresponding macro names available to the application.

**Table 24. Half Built-in Macros**

| Macro in OpenCL cpp | Macro for application |
|---|---|
| HALF_DIG | CL_HALF_DIG |
| HALF_MANT_DIG | CL_HALF_MANT_DIG |
| HALF_MAX_10_EXP | CL_HALF_MAX_10_EXP |
| HALF_MAX_EXP | CL_HALF_MAX_EXP |
| HALF_MIN_10_EXP | CL_HALF_MIN_10_EXP |
| HALF_MIN_EXP | CL_HALF_MIN_EXP |
| HALF_RADIX | CL_HALF_RADIX |
| HALF_MAX | CL_HALF_MAX |
| HALF_MIN | CL_HALF_MIN |
| HALF_EPSILON | CL_HALF_EPSILON |

The following symbolic constants are available. Their values are of type float and are accurate within the precision of a single precision floating-point number.

**Table 25. Float Symbolic Constants**

| Constant Name | Description |
|---|---|
| MAXFLOAT | Value of maximum non-infinite single-precision floating-point number. |
| HUGE_VALF | A positive float constant expression. `HUGE_VALF` evaluates to +infinity. Used as an error value returned by the built-in math functions. |
| INFINITY | A constant expression of type float representing positive or unsigned infinity. |
| NAN | A constant expression of type float representing a quiet NaN. |

If double precision is supported by the device, the following symbolic constant will also be available:

**Table 26. Double Symbolic Constants**

| Constant Name | Description |
|---|---|
| HUGE_VAL | A positive double constant expression. `HUGE_VAL` evaluates to +infinity. Used as an error value returned by the built-in math functions. |

# **3.26.5. Integer macros and limits**

The macro names given in the following list must use the values specified. The values shall all be constant expressions suitable for use in `#if` preprocessing directives.