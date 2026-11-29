# **323 — minimum value for an object of type long long int**

```
`LLONG_MIN -9223372036854775807 // -(2^63 -1)`
```

# **Commentary**

The minimum value a 64-bit, one’s complement or sign magnitude representation can support. This value is calculated in a way that is consistent with the other `_MIN` values. However, hardware support for 64-bit integer arithmetic is usually only available on modern processors, all of which use two’s complement (to the best of your author’s knowledge).

# **C90**

Support for the type **long long** and its associated macros is new in C99.

# **C++**

The type **long long** is not available in C++ (although many implementations support it).

# **Other Languages**

In Java the type **long** uses 64 bits; a **long long** type is not needed (unless support for 128-bit integers were added to the language).

# **Common Implementations**

This macro was supported in those C90 implementations that had added support for **long long** as an extension.

# **Coding Guidelines**

The **long long** data type is new in C99. It will be some time before it is widely supported. A source file that accesses this identifier will fail to translate with a C90 implementation. The issue encountered is likely to be one of nontranslation, not one of different behavior. Deciding to create programs that require at least a 64-bit data type is an application-based issue that is outside the scope of these coding guidelines.

# **324 — maximum value for an object of type long long int**

```
`LLONG_MAX +9223372036854775807 // 2^63 -1`
```

# **C90**

Support for the type **long long** and its associated macros is new in C99.

# **C++**

The type **long long** is not available in C++ (although many implementations support it).

# **325 — maximum value for an object of type unsigned long long int**

```
`ULLONG_MAX 18446744073709551615 // 2^64 -1`
```

# **Commentary**

There is no requirement that ULLONG_MAX equals `2^{sizeof(long long)×CHAR_BIT} − 1`.

574 object representation