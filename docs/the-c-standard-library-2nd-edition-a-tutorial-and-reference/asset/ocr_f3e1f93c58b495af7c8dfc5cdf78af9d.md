# # 5.3 Numeric Limits

Numeric types in general have platform-dependent limits. The C++ standard library provides these limits in the template numeric_limits. These numeric limits replace and supplement the ordinary preprocessor C constants, which are still available for integer types in <climits> and <limits.h> and for floating-point types in <cfloat> and <float.h>. The new concept of numeric limits has two advantages: First, it offers more type safety. Second, it enables a programmer to write templates that evaluate these limits.

The numeric limits are discussed in the rest of this section. Note, however, that it is always better to write platform-independent code by using the minimum guaranteed precision of the types. These minimum values are provided in Table 5.8.

| Type | Minimum Size |
| :--- | :--- |
| char | 1 byte (8 bits) |
| short int | 2 bytes |
| int | 2 bytes |
| long int | 4 bytes |
| long long int | 8 bytes |
| float | 4 bytes |
| double | 8 bytes |
| long double | 8 bytes |

Table 5.8. Minimum Size of Built-In Types

# ## Class numeric_limits<

You usually use templates to implement something once for any type. However, you can also use templates to provide a common interface that is implemented for each type, where it is useful. You can do this by providing specializations of a general template. A typical example of this technique is numeric_limits, which works as follows:

+   * A general template provides the default numeric values for any type:
+     ```
+     namespace std {
+     // general numeric limits as default for any type
+     template <typename T>
+     class numeric_limits {
+     public:
+     // by default no specialization for any type T exists
+     static constexpr bool is_specialized = false;
+     }
+     ```

19 Note that “bytes” means an octet with 8 bits. Strictly speaking, it is possible that even a long int has one byte with at least 32 bits.