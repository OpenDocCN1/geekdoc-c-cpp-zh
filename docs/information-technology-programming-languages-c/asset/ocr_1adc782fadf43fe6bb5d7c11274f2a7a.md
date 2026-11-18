+   2. `template <class T> constexpr bool operator!=(const optional<T>& x, nullopt_t) noexcept;`
+      `template <class T> constexpr bool operator!=(nullopt_t, const optional<T>& x) noexcept;`
+      `Returns: bool(x).`
+   
+   3. `template <class T> constexpr bool operator<(const optional<T>& x, nullopt_t) noexcept;`
+      `Returns: false.`
+   
+   4. `template <class T> constexpr bool operator<(nullopt_t, const optional<T>& x) noexcept;`
+      `Returns: bool(x).`
+   
+   5. `template <class T> constexpr bool operator<=(const optional<T>& x, nullopt_t) noexcept;`
+      `Returns: !x.`
+   
+   6. `template <class T> constexpr bool operator<=(nullopt_t, const optional<T>& x) noexcept;`
+      `Returns: true.`
+   
+   7. `template <class T> constexpr bool operator>(const optional<T>& x, nullopt_t) noexcept;`
+      `Returns: bool(x).`
+   
+   8. `template <class T> constexpr bool operator>(nullopt_t, const optional<T>& x) noexcept;`
+      `Returns: false.`
+   
+   9. `template <class T> constexpr bool operator>=(const optional<T>& x, nullopt_t) noexcept;`
+      `Returns: true.`
+   
+   10. `template <class T> constexpr bool operator>=(nullopt_t, const optional<T>& x) noexcept;`
+       `Returns: !x.`

# 23.6.8 Comparison with T [optional.comp_with_t]

+   1. `template <class T, class U> constexpr bool operator==(const optional<T>& x, const U& v);`
+      `Requires: The expression *x == v shall be well-formed and its result shall be convertible to bool.`
+      `[Note: T need not be EqualityComparable. — end note]`
+      `Effects: Equivalent to: return bool(x) ? *x == v : false;`
+   
+   2. `template <class T, class U> constexpr bool operator==(const U& v, const optional<T>& x);`
+      `Requires: The expression v == *x shall be well-formed and its result shall be convertible to bool.`
+      `Effects: Equivalent to: return bool(x) ? v == *x : false;`
+   
+   3. `template <class T, class U> constexpr bool operator!=(const optional<T>& x, const U& v);`
+      `Requires: The expression v == *x shall be well-formed and its result shall be convertible to bool.`
+      `Effects: Equivalent to: return bool(x) ? v == *x : false;`
+   
+   4. `template <class T, class U> constexpr bool operator!=(const U& v, const optional<T>& x);`
+      `Requires: The expression v == *x shall be well-formed and its result shall be convertible to bool.`
+      `Effects: Equivalent to: return bool(x) ? v == *x : false;`
+   
+   5. `template <class T, class U> constexpr bool operator<(const optional<T>& x, const U& v);`
+      `Requires: The expression *x < v shall be well-formed and its result shall be convertible to bool.`
+      `Effects: Equivalent to: return bool(x) ? *x < v : true;`
+   
+   6. `template <class T, class U> constexpr bool operator<(const U& v, const optional<T>& x);`
+      `Requires: The expression v < *x shall be well-formed and its result shall be convertible to bool.`
+      `Effects: Equivalent to: return bool(x) ? v < *x : true;`
+   
+   7. `template <class T, class U> constexpr bool operator<=(const optional<T>& x, const U& v);`
+      `Requires: The expression v <= *x shall be well-formed and its result shall be convertible to bool.`
+      `Effects: Equivalent to: return bool(x) ? v <= *x : true;`
+   
+   8. `template <class T, class U> constexpr bool operator<=(const U& v, const optional<T>& x);`
+      `Requires: The expression v <= *x shall be well-formed and its result shall be convertible to bool.`
+      `Effects: Equivalent to: return bool(x) ? v <= *x : true;`
+   
+   9. `template <class T, class U> constexpr bool operator<(const optional<T>& x, const U& v);`
+      `Requires: The expression *x < v shall be well-formed and its result shall be convertible to bool.`