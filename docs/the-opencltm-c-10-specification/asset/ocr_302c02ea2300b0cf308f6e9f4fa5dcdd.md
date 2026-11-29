# ### vstore_half

```
```cpp
template <rounding_mode rmode = rounding_mode::rte, class T>
void vstore_half(T data, size_t offset, half* p);
```
```

The `T` value given by `data` is first converted to a `halfn` value using the appropriate rounding mode. The `half` value is then written to address computed as `(p+offset)`.

Requirements:

+   - The address computed as `(p+offset)` must be 16-bit aligned.
+   - `T` can be `float` or `double` [18].
+   - `double` version is only defined if double precision is supported.
+   - `vstore_half` function is only defined for `n = 1, 2, 3, 4, 8, 16`.

# ### 3.22.4. half array vload & vstore

# ### vloada_half

```
```cpp
template <size_t N>
make_vector_t<float, N> vloada_half(size_t offset, const half* p);

template <size_t N>
make_vector_t<float, N> vloada_half(size_t offset, const constant_ptr<half> p);
```
```

For `N = 2, 4, 8 and 16` read `sizeof(halfn)` bytes of data from address `(p+(offset*n))`. The data read is interpreted as a `halfn` value. The `halfn` value read is converted to a `floatn` value and the `floatn` value is returned.

Requirements:

+   - The address computed as `(p+(offset*n))` must be aligned to `sizeof(halfn)` bytes.
+   - For `n = 3`, `vloada_half` reads a `half3` from address `(p+(offset*4))` and returns a `float3`. The address computed as `(p+(offset*4))` must be aligned to `sizeof(half)*4` bytes.
+   - `vloada_half` function is only defined for `N = 2, 3, 4, 8, 16`.

# ### vstorea_half

```
```cpp
template <rounding_mode rmode = rounding_mode::rte, class T>
void vstorea_half(T data, size_t offset, half* p);
```
```

The `T` value is converted to a `halfn` value using the appropriate rounding mode. For `n = 2, 4, 8 or 16`, the `halfn` value is written to the address computed as `(p+(offset*n))`. For `n = 3`, the `half3` value is written to the address computed as `(p+(offset*4))`. The address computed as `(p+(offset*4))` must be aligned to `sizeof(half)*4` bytes.