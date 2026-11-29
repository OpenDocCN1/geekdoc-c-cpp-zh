# Commentary

The minimum value a 32-bit, one’s complement or sign magnitude representation can support.

# Other Languages

java.lang.Long contains the member:

```
```
public static final long MIN_VALUE = 0x8000000000000000L;
```
```

# Common Implementations

A value of (-2147483647-1) is invariably used in a 32-bit two’s complement representation. Prior to the introduction of the type **long long** in C99, some implementations targeting 64-bit processors chose to use the value (-9223372036854775807-1), while others extended the language to support a **long long** type and kept long at 32 bits.

The number of bits used to represent the type **long** is not always the same as, or an integer multiple of, the number of bits in the type **int**. The ability to represent a greater range of values (than is possible in the type **int**) may be required, but processor costs may also be a consideration. For instance, the Texas Instruments TMS320C6000,[1372] a DSP processor, uses 32 bits to represent the type **int** and 40 bits to represent the type **long** (this choice is not uncommon). Those processors (usually DSP) that use 24 bits to represent the type **int**,[798] often use 48 bits to represent the type **long**. The use of 24/48 bit integer type representations can be driven by application requirements where a 32/64-bit integer type representation are not cost effective.[979]

# Coding Guidelines

Some developers assume that **LONG_MIN** is the most negative value that a program can generate. The introduction of **long long**, in C99, means that this assumption is no longer true.

# — maximum value for an object of type **long long int**

```
```
LONG_MAX +2147483647 // 2^31 - 1
```
```

# Other Languages

java.lang.Long contains the member:

```
```
public static final long MAX_VALUE = 0x7fffffffffffffffL;
```
```

# Common Implementations

The value given in the standard is the one almost always used by implementations.

# — maximum value for an object of type **unsigned long int**

```
```
ULONG_MAX 4294967295 // 2^32 - 1
```
```

# Commentary

There is no requirement that **ULONG_MAX** equal 2^sizeof(long)×CHAR_BIT − 1.

# Common Implementations

The standard does not prohibit an implementation giving **ULONG_MAX** the same value as **LONG_MAX** (Unisys A Series[1423]). In practice the additional bit used to represent sign information, in a signed type, is invariably used to represent a greater range of positive values for unsigned types.

The value given in the standard is the one almost always used by implementations.

# Coding Guidelines

Some developers assume that **ULONG_MAX** is the largest value that a program can generate. The introduction of the type **long long** means that this assumption is no longer true.