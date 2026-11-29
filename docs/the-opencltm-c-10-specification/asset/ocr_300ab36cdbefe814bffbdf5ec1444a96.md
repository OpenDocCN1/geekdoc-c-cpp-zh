header files) that can be used by an application. The following table describes the built-in scalar data type in the OpenCL C++ programming language and the corresponding data type available to the application:

*Table 3. Host Scalar Built-in Data Types*

| Type in OpenCL Language | API type for application |
|---|---|
| `bool` | n/a, i.e., there is no corresponding `cl_bool` type. |
| `char` | `cl_char` |
| `unsigned char, uchar` | `cl_uchar` |
| `short` | `cl_short` |
| `unsigned short, ushort` | `cl_ushort` |
| `int` | `cl_int` |
| `unsigned int, uint` | `cl_uint` |
| `long` | `cl_long` |
| `unsigned long, ulong` | `cl_ulong` |
| `float` | `cl_float` |
| `double` | `cl_double` |
| `half` | `cl_half` |
| `void` | `void` |

# ### Built-in Half Data Type

The `half` data type must be IEEE 754-2008 compliant. `half` numbers have 1 sign bit, 5 exponent bits, and 10 mantissa bits. The interpretation of the sign, exponent and mantissa is analogous to IEEE 754 floating-point numbers.

The exponent bias is 15. The `half` data type must represent finite and normal numbers, denormalized numbers, infinities and NaN. Denormalized numbers for the `half` data type which may be generated when converting a `float` to a `half` using `vstore_half` and converting a `half` to a `float` using `vload_half` cannot be flushed to zero.

Conversions from `float` to `half` correctly round the mantissa to 11 bits of precision.

Conversions from `half` to `float` are lossless; all `half` numbers are exactly representable as `float` values.

The `half` data type can only be used to declare a pointer to a buffer that contains `half` values. All other operations are not allowed if the `cl_khr_fp16` extension is not supported.

A few valid examples are given below: