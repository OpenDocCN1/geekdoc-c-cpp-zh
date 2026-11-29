# **Common Implementations**

Many US- and European-based vendors use a value of 1. The GNU library uses a value of 16.

# **Coding Guidelines**

Using this identifier as the size in the definition, of an array used to hold the bytes of a multibyte character, implies that the bytes stored will not contain any redundant shift sequences.

— minimum value for an object of type short int

```
`SHRT_MIN -32767 // -(2^15-1)`
```

# **Commentary**

The minimum value a 16-bit, one’s complement or sign magnitude representation can support.

# **Other Languages**

Java defines short as having the full range of a two’s complement 16-bit value.

# **Common Implementations**

Most implementations support a 16-bit short type.

The token - is a unary operator; it is not part of the integer constant token. The expression -32768 has type long (assuming a 16-bit int type), (-32767)-1 has type int (assuming that two’s complement notation is being used). A value of (-32767-1) is invariably used in a 16-bit two’s complement representation.

— maximum value for an object of type short int

```
`SHRT_MAX +32767 // 2^15-1`
```

# **Commentary**

The commentary on SHRT_MIN is applicable here.

— maximum value for an object of type unsigned short int

```
`USHRT_MAX 65535 // 2^16-1`
```

# **Commentary**

There is no requirement that USHRT_MAX equals 2^sizeof(short) × CHAR_BIT − 1.

# **Common Implementations**

The standard does not prohibit an implementation giving USHRT_MAX the same value as SHRT_MAX (e.g., Unisys A Series[1425]). In practice the additional bit used to represent sign information, in a signed type, is invariably used to represent a greater range of positive values for unsigned types.

— minimum value for an object of type int

```
`INT_MIN -32767 // -(2^15-1)`
```

# **Commentary**

The minimum value a 16-bit, one’s complement or sign magnitude representation can support.

# **Other Languages**

Java defines int as holding the full range of a 32-bit two’s complement value. java.lang.Integer contains the member:

```
`public static final int MIN_VALUE = 0x80000000;`
```