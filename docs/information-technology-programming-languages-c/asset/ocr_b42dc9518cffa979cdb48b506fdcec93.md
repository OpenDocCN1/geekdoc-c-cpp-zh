# Table 50 — Other transformations (continued)

| Template | Comments |
|---|---|
| `template <class T> struct underlying_type;` | The member typedef type names the underlying type of T. Requires: T shall be a complete enumeration type (10.2) |
| `template <class Fn, class... ArgTypes> struct invoke_result;` | If the expression INVOKE(declval<Fn>(), declval<ArgTypes>()...) is well formed when treated as an unevaluated operand (Clause 8), the member typedef type names the type decltype(INVOKE(declval<Fn>(), declval<ArgTypes>()...)); otherwise, there shall be no member type. Access checking is performed as if in a context unrelated to Fn and ArgTypes. Only the validity of the immediate context of the expression is considered. [Note: The compilation of the expression can result in side effects such as the instantiation of class template specializations and function template specializations, the generation of implicitly-defined functions, and so on. Such side effects are not in the “immediate context” and can result in the program being ill-formed. — end note] Requires: Fn and all types in the parameter pack ArgTypes shall be complete types, cv void, or arrays of unknown bound. |

1 [Note: A typical implementation would define aligned_storage as:
```
template <size_t Len, size_t Alignment>
struct aligned_storage {
  typedef struct {
    alignas(Alignment) unsigned char _data[Len];
  } type;
};
```
— end note]

2 It is implementation-defined whether any extended alignment is supported (6.11).

3 Note A: For the common_type trait applied to a parameter pack T of types, the member type shall be either defined or not present as follows:

+   (3.1) — If sizeof... (T) is zero, there shall be no member type.

+   (3.2) — If sizeof... (T) is one, let T0 denote the sole type constituting the pack T. The member typedef-name type shall denote the same type, if any, as common_type_t<T0, T0>; otherwise there shall be no member type.

+   (3.3) — If sizeof... (T) is two, let the first and second types constituting T be denoted by T1 and T2, respectively, and let D1 and D2 denote the same types as decay_t<T1> and decay_t<T2>, respectively.

+   (3.3.1) — If is_same_v<T1, D1> is false or is_same_v<T2, D2> is false, let C denote the same type, if any, as common_type_t<D1, D2>.

+   (3.3.2) — Otherwise, let C denote the same type, if any, as decay_t<decltype(false ? declval<D1>() : declval<D2>()))>
+   [Note: This will not apply if there is a specialization common_type<D1, D2>. — end note]

In either case, the member typedef-name type shall denote the same type, if any, as C. Otherwise, there shall be no member type.

+   (3.4) — If sizeof... (T) is greater than two, let T1, T2, and R, respectively, denote the first, second, and