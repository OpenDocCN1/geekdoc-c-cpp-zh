| Trait | Effect |
| :--- | :--- |
| `rank<?` | Number of dimensions of an array type (or 0) |
| `extent<?, I=0>` | Extent of dimension I (or 0) |
| `remove_extent<T>` | Element types for arrays (same type otherwise) |
| `remove_all_extents<T>` | Element type for multidimensional arrays (same type otherwise) |
| `underlying_type<T>` | Underlying type of an enumeration type (see Section 3.1.13, page 32) |
| `decay<T>` | Transfers to corresponding "by-value" type |
| `enable_if<B, T=void>` | Yields type T only if bool B is true |
| `conditional<B, F, T>` | Yields type T if bool B is true and type F otherwise |
| `common_type<T1,...>` | Common type of all passed types |
| `result_of<F, ArgTypes>` | Type of calling F with argument types ArgTypes |
| `alignment_of<T>` | Equivalent to `alignof(T)` |
| `aligned_storage<Len>` | Type of Len bytes with default alignment |
| `aligned_storage<Len, Align>` | Type of Len bytes aligned according to a divisor of size_t Align |
| `aligned_union<Len, Types...>` | Type of Len bytes aligned for a union of Types... |

# Table 5.17. Other Type Traits

The traits that deal with ranks and extents allow you to deal with (multidimensional) arrays.

For example:

```
rank<int>::value // 0
rank<int[1]>::value // 1
rank<int[5]>::value // 1
rank<int[1][7]>::value // 2
rank<int[5][7]>::value // 2
extent<int>::value // 0
extent<int[1]>::value // 0
extent<int[5]>::value // 5
extent<int[1][7]>::value // 0
extent<int[5][7]>::value // 5
extent<int[1][7], 1>::value // 7
extent<int[5][7], 1>::value // 7
extent<int[5][7], 2>::value // 0
remove_extent<int>::type // int
remove_extent<int[1]>::type // int
remove_extent<int[5]>::type // int
remove_extent<int[1][7]>::type // int[7]
remove_extent<int[5][7]>::type // int[7]
remove_all_extents<int>::type // int
```