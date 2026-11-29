```
```c
typedef ushort16 cl_ushort16;
typedef int2 cl_int2;
typedef int3 cl_int3;
typedef int4 cl_int4;
typedef int8 cl_int8;
typedef int16 cl_int16;
typedef uint2 cl_uint2;
typedef uint3 cl_uint3;
typedef uint4 cl_uint4;
typedef uint8 cl_uint8;
typedef uint16 cl_uint16;
typedef long2 cl_long2;
typedef long3 cl_long3;
typedef long4 cl_long4;
typedef long8 cl_long8;
typedef long16 cl_long16;
typedef ulong2 cl_ulong2;
typedef ulong3 cl_ulong3;
typedef ulong4 cl_ulong4;
typedef ulong8 cl_ulong8;
typedef ulong16 cl_ulong16;
typedef float2 cl_float2;
typedef float3 cl_float3;
typedef float4 cl_float4;
typedef float8 cl_float8;
typedef float16 cl_float16;
#ifdef cl_khr_fp16
typedef half2 cl_half2;
typedef half3 cl_half3;
typedef half4 cl_half4;
typedef half8 cl_half8;
typedef half16 cl_half16;
#endif
#ifdef cl_khr_fp64
typedef double2 cl_double2;
typedef double3 cl_double3;
typedef double4 cl_double4;
typedef double8 cl_double8;
typedef double16 cl_double16;
#endif
```
```

# ### 3.2. Conversions Library

This section describes the explicit conversion cast functions. These functions provide a full set of type conversions between supported scalar and vector data types (see the *Built-in Scalar Data Types* and the *Built-in Vector Data Types* sections) except for the following types: `size_t`, `ptrdiff_t`, `intptr_t`, `uintptr_t`, and `void`.

The behavior of the conversion may be modified by one or two optional modifiers that specify saturation for out-of-range inputs and rounding behavior.