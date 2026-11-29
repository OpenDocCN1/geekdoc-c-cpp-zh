# **tgamma**

```
```cpp
gentype tgamma(gentype x);
```
```

Compute the gamma function.

# ### 3.19.9. Native functions

This section describes the following functions:

+   - A subset of functions from previous sections that are defined in the `cl::native_math` namespace. These functions may map to one or more native device instructions and will typically have better performance compared to the corresponding functions (without the `native_math` namespace) described in the *Trigonometric functions*, *Logarithmic functions*, *Exponential functions*, *Floating-point functions*, *Comparison functions* and *Other functions* sections. The accuracy (and in some cases the input range(s)) of these functions is implementation-defined.
+   - Native functions for following basic operations: divide and reciprocal.
+   - Support for denormal values is implementation-defined for native functions.

# **native_math::cos**

```
```cpp
floatn native_math::cos(floatn x);
```
```

Compute cosine over an implementation-defined range, where *x* is an angle in radians. The maximum error is implementation-defined.

# **native_math::divide**

```
```cpp
floatn native_math::divide(floatn x, floatn y);
```
```

Compute *x* / *y* over an implementation-defined range. The maximum error is implementation-defined.

# **native_math::exp**

```
```cpp
floatn native_math::exp(floatn x);
```
```

Compute the base *e* exponential of *x* over an implementation-defined range. The maximum error is implementation-defined.

# **native_math::exp2**

```
```cpp
floatn native_math::exp2(floatn x);
```
```