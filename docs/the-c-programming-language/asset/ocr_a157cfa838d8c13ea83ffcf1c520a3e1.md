+   - A bit-field (§8.2.7) is converted to an `int` if `int` can represent all the values of the bit-field; otherwise, it is converted to `unsigned int` if `unsigned int` can represent all the values of the bit-field. Otherwise, no integral promotion applies to it.
+   - A `bool` is converted to an `int`; `false` becomes `0` and `true` becomes `1`.

Promotions are used as part of the usual arithmetic conversions (§10.5.3).

# ## 10.5.2 Conversions

The fundamental types can be implicitly converted into each other in a bewildering number of ways (§8.0.4). In my opinion, too many conversions are allowed. For example:

```
```cpp
void f(double d)
{
    char c = d;       // beware: double-precision floating-point to char conversion
}
```
```

When writing code, you should always aim to avoid undefined behavior and conversions that quietly throw away information (“narrowing conversions”). A compiler can warn about many questionable conversions. Fortunately, many compilers do. The {}-initializer syntax prevents narrowing (§6.3.5). For example:

```
```cpp
void f(double d)
{
    char c {d};       // error: double-precision floating-point to char conversion
}
```
```

If potentially narrowing conversions are unavoidable, consider using some form of run-time checked conversion function, such as `narrow_cast<>()` (§11.5).

# ### 10.5.2.1 Integral Conversions

An integer can be converted to another integer type. A plain enumeration value can be converted to an integer type (§8.4.2).

If the destination type is `unsigned`, the resulting value is simply as many bits from the source as will fit in the destination (high-order bits are thrown away if necessary). More precisely, the result is the least unsigned integer congruent to the source integer modulo 2 to the nth, where n is the number of bits used to represent the unsigned type. For example:

```
```cpp
unsigned char uc = 1023;  // binary 1111111111: uc becomes binary 11111111, that is, 255
```
```

If the destination type is `signed`, the value is unchanged if it can be represented in the destination type; otherwise, the value is implementation-defined:

```
```cpp
signed char sc = 1023;  // implementation-defined
```
```

Plausible results are 127 and -1 (§6.2.3).

A Boolean or plain enumeration value can be implicitly converted to its integer equivalent (§6.2.2, §8.4).