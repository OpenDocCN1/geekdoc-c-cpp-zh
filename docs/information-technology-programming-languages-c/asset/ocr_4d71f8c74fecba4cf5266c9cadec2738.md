```
```cpp
// 23.15.4.2, composite type categories
template <class T> inline constexpr bool is_reference_v
    = is_reference<T>::value;
template <class T> inline constexpr bool is_arithmetic_v
    = is_arithmetic<T>::value;
template <class T> inline constexpr bool is_fundamental_v
    = is_fundamental<T>::value;
template <class T> inline constexpr bool is_object_v
    = is_object<T>::value;
template <class T> inline constexpr bool is_scalar_v
    = is_scalar<T>::value;
template <class T> inline constexpr bool is_compound_v
    = is_compound<T>::value;
template <class T> inline constexpr bool is_member_pointer_v
    = is_member_pointer<T>::value;
```
```

```
```cpp
// 23.15.4.3, type properties
template <class T> inline constexpr bool is_const_v
    = is_const<T>::value;
template <class T> inline constexpr bool is_volatile_v
    = is_volatile<T>::value;
template <class T> inline constexpr bool is_trivial_v
    = is_trivial<T>::value;
template <class T> inline constexpr bool is_trivially_copyable_v
    = is_trivially_copyable<T>::value;
template <class T> inline constexpr bool is_standard_layout_v
    = is_standard_layout<T>::value;
template <class T> inline constexpr bool is_pod_v
    = is_pod<T>::value;
template <class T> inline constexpr bool is_empty_v
    = is_empty<T>::value;
template <class T> inline constexpr bool is_polymorphic_v
    = is_polymorphic<T>::value;
template <class T> inline constexpr bool is_abstract_v
    = is_abstract<T>::value;
template <class T> inline constexpr bool is_final_v
    = is_final<T>::value;
template <class T> inline constexpr bool is_aggregate_v
    = is_aggregate<T>::value;
template <class T> inline constexpr bool is_signed_v
    = is_signed<T>::value;
template <class T> inline constexpr bool is_unsigned_v
    = is_unsigned<T>::value;
template <class T, class... Args> inline constexpr bool is_constructible_v
    = is_constructible<T, Args...>::value;
template <class T> inline constexpr bool is_default_constructible_v
    = is_default_constructible<T>::value;
template <class T> inline constexpr bool is_copy_constructible_v
    = is_copy_constructible<T>::value;
template <class T> inline constexpr bool is_move_constructible_v
    = is_move_constructible<T>::value;
template <class T, class U> inline constexpr bool is_assignable_v
    = is_assignable<T, U>::value;
template <class T> inline constexpr bool is_copy_assignable_v
    = is_copy_assignable<T, U>::value;
```
```