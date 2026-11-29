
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

## Built-in Half Data Type

The `half` data type must be IEEE 754-2008 compliant. `half` numbers have 1 sign bit, 5 exponent bits, and 10 mantissa bits. The interpretation of the sign, exponent and mantissa is analogous to IEEE 754 floating-point numbers.

The exponent bias is 15. The `half` data type must represent finite and normal numbers, denormalized numbers, infinities and NaN. Denormalized numbers for the `half` data type which may be generated when converting a `float` to a `half` using `vstore_half` and converting a `half` to a `float` using `vload_half` cannot be flushed to zero.

Conversions from `float` to `half` correctly round the mantissa to 11 bits of precision.

Conversions from `half` to `float` are lossless; all `half` numbers are exactly representable as `float` values.

The `half` data type can only be used to declare a pointer to a buffer that contains `half` values. All other operations are not allowed if the `cl_khr_fp16` extension is not supported.

A few valid examples are given below:

```
#include <opencl_def>
#include <opencl_memory>
#include <opencl_vector_load_store>

float bar(half *a) {
    return cl::vload_half< 1 >(0, a);
}

kernel void foo(cl::global_ptr<half> pg) { //ok: a global pointer
                                      // passed from the host
    int offset = 1;

    half *ptr = pg.get() + offset; //ok: half pointer arithmetic
    float b = bar(ptr);

    if(b < *ptr) { //not allowed: it is only supported if cl_khr_fp16
                   // extension is enabled
        //...
    }
}
```

The `half` scalar data type is required to be supported as a data storage format. Vector data load and store functions (described in the *Vector Data Load and Store Functions* section) must be supported.

## cl_khr_fp16 extension

This extension adds support for `half` scalar and vector types as built-in types that can be used for arithmetic operations, conversions etc. An application that wants to use `half` and `halfN` types will need to specify the `-cl-fp16-enable` compiler option (see the *Double and half-precision floating-point options* section).

The OpenCL compiler accepts an `h` and `H` suffix on floating point literals, indicating the literal is typed as a `half`.

A few valid examples:

```
#include <opencl_def>
#include <opencl_memory>

half bar(half a) {
    half b = a;
    b += 10.0h; //ok: cl_khr_fp16 extension is enabled. All arithmetic
                 // operations on half built-in type are available

    return b;
}

kernel void foo(cl::global_ptr<half> pg) {
    int offset = 1;

    half *ptr = pg.get() + offset;
    half b = bar(*ptr);

    if(b < *ptr) { //ok: cl_khr_fp16 extension is enabled.
                   // All comparison operations are available
    //...
    }
}
```

## Hexadecimal floating point literals

Hexadecimal floating point literals are supported in OpenCL C++.

```
float f = 0x1.ffffep127f;
double d = 0x1.ffffffffffffp1023;
half h = 0x1.ffcp15h;
```

## 2.1.2. Built-in Vector Data Types

### Supported Vector Data Types

The `bool, char, unsigned char, short, unsigned short, int, unsigned int, long, unsigned long, half, float` and `double` vector data types are supported. The vector data type is defined with the type name i.e. `bool, char, uchar, short, ushort, int, uint, long, ulong, half, float` or `double` followed by a literal value *n* that defines the number of elements in the vector. Supported values of *n* are 2, 3, 4, 8, and 16 for all vector data types.

*Table 4. Device Built-in Vector Data Types*

| Type | Description |
|---|---|
| `bool^n` | A vector of *n* boolean values. |
| `char^n` | A vector of *n* 8-bit signed two's complement integer values. |
| `uchar^n` | A vector of *n* 8-bit unsigned integer values. |
| `short^n` | vector of *n* 16-bit signed two's complement integer values. |
| `ushort^n` | A vector of *n* 16-bit unsigned integer values. |
| `int^n` | A vector of *n* 32-bit signed two's complement integer values. |
| `uint^n` | A vector of *n* 32-bit unsigned integer values. |
| `long^n` | A vector of *n* 64-bit signed two's complement integer values. |
| `ulong^n` | A vector of *n* 64-bit unsigned integer values. |
| `half^n` | A vector of *n* 16-bit floating-point values. |
| `float^n` | A vector of *n* 32-bit floating-point values. |
| `double^n` | A vector of *n* 64-bit floating-point values. |

The built-in vector data types are also declared as appropriate types in the OpenCL API (and header files) that can be used by an application. The following table describes the built-in vector data type in the OpenCL C++ programming language and the corresponding data type available to the application:

*Table 5. Host Built-in Vector Data Types*

| Type in OpenCL Language | API type for application |
|---|---|
| `bool^n` | n/a, i.e., there is no corresponding `cl_bool^n` type. |
| `char^n` | `cl_char^n` |
| `uchar^n` | `cl_uchar^n` |
| `short^n` | `cl_short^n` |
| `ushort^n` | `cl_ushort^n` |
| `int^n` | `cl_int^n` |
| `uint^n` | `cl_uint^n` |
| `long^n` | `cl_long^n` |
| `ulong^n` | `cl_ulong^n` |
| `half^n` | `cl_half^n` |
| `float^n` | `cl_float^n` |
| `double^n` | `cl_double^n` |

The `half^n` vector data type is required to be supported as a data storage format. Vector data load and store functions (described in the *Vector Data Load and Store Functions* section) must be supported.

Support for the `double^n` vector data type is optional.

## Vector Changes to C++14 standard

- 1. Vector types are classified as fundamental (*ISO/IEC 14882:2014: basic, fundamental, ch. 3.9.1*) and literal types

  ![](img/58e15be74d9c174808180b4b3ad6637d_11_0.png)

  A vector type behaves similarly to a trivially destructible class with all data members of literal type and all of its constructors defined as constexpr constructors

- 2. Abbreviating vector type as Tn, T is called the component type of a vector. The numerical value n specifies number of components in a vector. **Device built-in vector data types table** specifies supported vector types.

  A vector type which component type is *integral type* is called *integral vector type*. A vector type which component is *floating-point type* is called *floating-point vector type*.

  ```
  float8 a; // component type: float, number of components: 8
  uint16 b; // component type: uint, number of components: 16
  ```

- 3. An *integral vector type* can be used as type of value of non-type template-parameter. The change is introduced by following changes in C++ specification:

  - *[[ISO/IEC 14882:2014: temp.param, ch. 14.1 (4, 4.1)]]* Template parameters: A non-type template-parameter shall have one of the following (optionally cv-qualified) types:

    - integral, integral vector or enumeration type,
    - integral, integral vector or enumeration type,
    - [...]

  - *[[ISO/IEC 14882:2014: temp.param, ch. 14.1 (7)]]* Template parameters: A non-type template-parameter shall not be declared to have floating point, floating-point vector, class, or void type.

  - *[[ISO/IEC 14882:2014: temp.type, ch. 14.4 (1, 1.3)]]* Type equivalence: Two *template-ids* refer to the same class, function, or variable if

    - [...]
    - their corresponding non-type template arguments of integral, integral vector or enumeration type have identical values and
    - [...]

  - *[[ISO/IEC 14882:2014: temp.res, ch. 14.6 (8, 8.3, 8.3.1)]]* Name resolution: [...] If the interpretation of such a construct in the hypothetical instantiation is different from the interpretation of the corresponding construct

    - integral, integral vector or enumeration type, in any actual instantiation of the template, the program is ill-formed; no diagnostic is required. This can happen in situations including the following:
    - [...]
    - constant expression evaluation (5.20) within the template instantiation uses
      - the value of a const object of integral, integral vector or unscoped enumeration type
