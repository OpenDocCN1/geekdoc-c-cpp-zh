
### 3.19.11. Floating-point pragmas

The FP_CONTRACT pragma can be used to allow (if the state is on) or disallow (if the state is off) the implementation to contract expressions. Each pragma can occur either outside external declarations or preceding all explicit declarations and statements inside a compound statement. When outside external declarations, the pragma takes effect from its occurrence until another FP_CONTRACT pragma is encountered, or until the end of the translation unit. When inside a compound statement, the pragma takes effect from its occurrence until another FP_CONTRACT pragma is encountered (including within a nested compound statement), or until the end of the compound statement; at the end of a compound statement the state for the pragma is restored to its condition just before the compound statement. If this pragma is used in any other context, the behavior is undefined.

The pragma definition to set FP_CONTRACT is:

```c
#pragma OPENCL FP_CONTRACT on-off-switch
                    // on-off-switch is one of: ON, OFF or DEFAULT.
```

The DEFAULT value is ON.

## 3.20. Integer Functions

This section describes the OpenCL C++ library integer functions that take scalar or vector arguments. Vector versions of integer functions operate component-wise. Descriptions are always per-component.

Here gentype matches: char, uchar, short, ushort, int, uint, long and ulong.

### 3.20.1. Header <opencl_integer> Synopsis

```c
namespace cl
{
//bitwise functions
gentype clz(gentype x);
gentype ctz(gentype x);
gentype popcount(gentype x);
gentype rotate(gentype v, gentype i);

shortn upsample(charn hi, uchar lo);
ushortn upsample(ucharn hi, uchar lo);
intn upsample(shortn hi, ushortn lo);
uintn upsample(ushortn hi, ushortn lo);
longn upsample(intn hi, uintn lo);
ulongn upsample(uintn hi, uintn lo);

//numeric functions
ugentype abs(gentype x);
ugentype abs_diff(gentype x, gentype y);
gentype add_sat(gentype x, gentype y);
gentype hadd(gentype x, gentype y);
gentype rhadd(gentype x, gentype y);
gentype clamp(gentype x, gentype minval, gentype maxval);
gentype clamp(gentype x, sgentype minval, sgentype maxval);
gentype mad_hi(gentype a, gentype b, gentype c);
gentype mad_sat(gentype a, gentype b, gentype c);
gentype max(gentype x, gentype y);
gentype max(gentype x, sgentype y);
gentype min(gentype x, gentype y);
gentype min(gentype x, sgentype y);
gentype mul_hi(gentype x, gentype y);
gentype sub_sat(gentype x, gentype y);

//24-bits functions
intn mad24(intn x, intn y, intn z);
uintn mad24(uintn x, uintn y, uintn z);
intn mul24(intn x, intn y);
uintn mul24(uintn x, uintn y);

}
```

### 3.20.2. Bitwise operations

#### clz

```c
gentype clz(gentype x);
```

Returns the number of leading 0-bits in x, starting at the most significant bit position. If x is 0, returns the size in bits of the type of x or component type of x, if x is a vector.

#### ctz

```c
gentype ctz(gentype x);
```

Returns the count of trailing 0-bits in $x$. If $x$ is 0, returns the size in bits of the type of $x$ or component type of $x$, if $x$ is a vector.

#### rotate

```c
gentype rotate(gentype v, gentype i);
```

For each element in $v$, the bits are shifted left by the number of bits given by the corresponding element in $i$ (subject to usual shift modulo rules described in the *Expressions* section). Bits shifted off the left side of the element are shifted back in from the right.

#### upsample

```c
shortn upsample(charn hi, uchar lo);
ushortn upsample(ucharn hi, uchar lo);
intn upsample(shortn hi, ushortn lo);
uintn upsample(ushortn hi, ushortn lo);
longn upsample(intn hi, uintn lo);
ulongn upsample(uintn hi, uintn lo);
```

```c
result[i] = ((short)hi[i] << 8) | lo[i]
result[i] = ((ushort)hi[i] << 8) | lo[i]
result[i] = ((int)hi[i] << 16) | lo[i]
result[i] = ((uint)hi[i] << 16) | lo[i]
result[i] = ((long)hi[i] << 32) | lo[i]
result[i] = ((ulong)hi[i] << 32) | lo[i]
```

#### popcount

```c
gentype popcount(gentype x);
```

Returns the number of non-zero bits in $x$.

### 3.20.3. Numeric functions

#### abs

```c
ugentype abs(gentype x);
```

Returns $|x|$.

#### abs_diff

```c
ugentype abs_diff(gentype x, gentype y);
```

Returns $|x - y|$ without modulo overflow.

#### add_sat

```c
gentype add_sat(gentype x, gentype y);
```

Returns $x + y$ and saturates the result.

#### hadd

```c
gentype hadd(gentype x, gentype y);
```

Returns $(x + y) >> 1$. The intermediate sum does not modulo overflow.

#### rhadd

rhadd [23]:

```c
gentype rhadd(gentype x, gentype y);
```

Returns $(x + y + 1) >> 1$. The intermediate sum does not modulo overflow.

#### clamp

```c
gentype clamp(gentype x, gentype minval, gentype maxval);
gentype clamp(gentype x, sgentype minval, sgentype maxval);
```

Returns $min(max(x, minval), maxval)$.

Results are undefined if $minval > maxval$.

#### mad_hi

```c
gentype mad_hi(gentype a, gentype b, gentype c);
```

Returns mul_hi(a, b) + c.

#### mad_sat

```c
gentype mad_sat(gentype a, gentype b, gentype c);
```

Returns a * b + c and saturates the result.

#### max

```c
gentype max(gentype x, gentype y);
gentype max(gentype x, sgentype y);
```

Returns y if x < y, otherwise it returns x.

#### min

```c
gentype min(gentype x, gentype y);
gentype min(gentype x, sgentype y);
```

Returns y if y < x, otherwise it returns x.

#### mul_hi

```c
gentype mul_hi(gentype x, gentype y);
```

Computes x * y and returns the high half of the product of x and y.

#### sub_sat

```c
gentype sub_sat(gentype x, gentype y);
```

Returns x - y and saturates the result.

### 3.20.4. 24-bits operations

In this section fast integer functions are described that can be used for optimizing performance of kernels.

#### mad24

```c
intn mad24(intn x, intn y, intn z);
uintn mad24(uintn x, uintn y, uintn z);
```

Multiply two 24-bit integer values *x* and *y* and add the 32-bit integer result to the 32-bit integer *z*. Refer to definition of `mul24` to see how the 24-bit integer multiplication is performed.

```c
intn mul24(intn x, intn y);
uintn mul24(uintn x, uintn y);
```

Multiply two 24-bit integer values *x* and *y*. *x* and *y* are 32-bit integers but only the low 24-bits are used to perform the multiplication. `mul24` should only be used when values in *x* and *y* are in the range [-2^23, 2^23-1] if *x* and *y* are signed integers and in the range [0, 2^24-1] if *x* and *y* are unsigned integers. If *x* and *y* are not in this range, the multiplication result is implementation-defined.

## 3.21. Relational Functions

The relational and equality operators (`<`, `<=`, `>`, `>=`, `!=`, `==`) can be used with scalar and vector built-in types and produce a scalar or vector boolean result respectively as described in the *Expressions* section.

Here *gentype* matches: `charn`, `ucharn`, `shortn`, `ushortn`, `intn`, `uintn`, `longn`, `ulongn`, `halfn` [4], `floatn` and `doublen` [18].

The relational functions `isequal`, `isgreater`, `isgreaterequal`, `isless`, `islessequal`, and `islessgreater` always return `false` if either argument is not a number (NaN). `isnotequal` returns `true` if one or both arguments are not a number (NaN).

### 3.21.1. Header <opencl_relational> Synopsis

```c
namespace cl
{
#ifdef cl_khr_fp16
booln isequal( halfn x, halfn y);
booln isnotequal( halfn x, halfn y);
booln isgreater( halfn x, halfn y);
booln isgreaterequal( halfn x, halfn y);
booln isless( halfn x, halfn y);
booln islessequal( halfn x, halfn y);
booln islessgreater( halfn x, halfn y);
booln isordered( halfn x, halfn y);
booln isunordered( halfn x, halfn y);
booln isfinite( halfn t);
booln isinf( halfn t);
booln isnan( halfn t);
booln isnormal( halfn t);
bool signbit(halfn t);

#endif

#ifdef cl_khr_fp64
bool isequal(double x, double y);
bool isnotequal(double x, double y);
bool isgreater(double x, double y);
bool isgreaterequal(double x, double y);
bool isless(double x, double y);
bool islessequal(double x, double y);
bool islessgreater(double x, double y);
bool isordered(double x, double y);
bool isunordered(double x, double y);
bool isfinite(double t);
bool isinf(double t);
bool isnan(double t);
bool isnormal(double t);
bool signbit(double t);

#endif //cl_khr_fp64

bool isequal(floatn x, floatn y);
bool isnotequal(floatn x, floatn y);
bool isgreater(floatn x, floatn y);
bool isgreaterequal(floatn x, floatn y);
bool isless(floatn x, floatn y);
bool islessequal(floatn x, floatn y);
bool islessgreater(floatn x, floatn y);
bool isordered(floatn x, floatn y);
bool isunordered(floatn x, floatn y);
bool isfinite(floatn t);
bool isinf(floatn t);
bool isnan(floatn t);
bool isnormal(floatn t);
bool signbit(floatn t);

bool any(booln t);
bool all(booln t);

gentype bitselect(gentype a, gentype b, gentype c);
gentype select(gentype a, gentype b, booln c);

}
```

### 3.21.2. Comparison operations

#### isequal
