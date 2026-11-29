implementation-defined.

# **native_math::rsqrt**

```
```
floatn native_math::rsqrt(floatn x);
```
```

Compute inverse square root over an implementation-defined range. The maximum error is implementation-defined.

# **native_math::sin**

```
```
floatn native_math::sin(floatn x);
```
```

Compute sine over an implementation-defined range, where $x$ is an angle in radians. The maximum error is implementation-defined.

# **native_math::sqrt**

```
```
floatn native_math::sqrt(floatn x);
```
```

Compute square root over an implementation-defined range. The maximum error is implementation-defined.

# **native_math::tan**

```
```
floatn native_math::tan(floatn x);
```
```

Compute tangent over an implementation-defined range, where $x$ is an angle in radians. The maximum error is implementation-defined.

# **3.19.10. Half functions**

This section describes the following functions:

+   * A subset of functions from previous sections that are defined in the `cl::half_math` namespace. These functions are implemented with a minimum of 10-bits of accuracy i.e. an ULP value <= 8192 ulp.
+   * half functions for following basic operations: divide and reciprocal.
+   * Support for denormal values is optional for `half_math::` functions. The `half_math::` functions may return any result allowed by the *Edge Case Behavior in Flush To Zero Mode* section, even when `-cl-denorms-are-zero` is not in force.