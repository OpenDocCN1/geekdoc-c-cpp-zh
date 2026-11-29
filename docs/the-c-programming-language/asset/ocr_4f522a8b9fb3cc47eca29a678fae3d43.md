If no suffix is provided, the compiler gives an integer literal a suitable type based on its value and the implementation's integer sizes (§6.2.4.2).

It is a good idea to limit the use of nonobvious constants to a few well-commented const (§7.5), constexpr (§10.4), and enumerator (§8.4) initializers.

# 6.2.4 Types of Integer Literals

In general, the type of an integer literal depends on its form, value, and suffix:

+   - If it is decimal and has no suffix, it has the first of these types in which its value can be represented: int, long int, long long int.
+   - If it is octal or hexadecimal and has no suffix, it has the first of these types in which its value can be represented: int, unsigned int, long int, unsigned long int, long long int, unsigned long long int.
+   - If it is suffixed by u or U, its type is the first of these types in which its value can be represented: unsigned int, unsigned long int, unsigned long long int.
+   - If it is decimal and suffixed by l or L, its type is the first of these types in which its value can be represented: long int, long long int.
+   - If it is octal or hexadecimal and suffixed by l or L, its type is the first of these types in which its value can be represented: long int, unsigned long int, long long int, unsigned long long int.
+   - If it is suffixed by ul, lu, uL, Lu, UL, LU, ul, or LU, its type is the first of these types in which its value can be represented: unsigned long int, unsigned long long int.
+   - If it is decimal and is suffixed by ll or LL, its type is long long int.
+   - If it is octal or hexadecimal and is suffixed by ll or LL, its type is the first of these types in which its value can be represented: long long int, unsigned long long int.
+   - If it is suffixed by llU, luL, ULL, LLU, llLU, uLL, or ULL, its type is unsigned long long int.

For example, 100000 is of type int on a machine with 32-bit ints but of type long int on a machine with 16-bit ints and 32-bit longs. Similarly, 0XA000 is of type int on a machine with 32-bit ints but of type unsigned int on a machine with 16-bit ints. These implementation dependencies can be avoided by using suffixes: 100000L is of type long int on all machines and 0XA000U is of type unsigned int on all machines.

# 6.2.5 Floating-Point Types

The floating-point types represent floating-point numbers. A floating-point number is an approximation of a real number represented in a fixed amount of memory. There are three floating-point types: float (single-precision), double (double-precision), and long double (extended-precision).

The exact meaning of single-, double-, and extended-precision is implementation-defined. Choosing the right precision for a problem where the choice matters requires significant understanding of floating-point computation. If you don't have that understanding, get advice, take the time to learn, or use double and hope for the best.

# 6.2.5.1 Floating-Point Literals

By default, a floating-point literal is of type double. Again, a compiler ought to warn about floating-point literals that are too large to be represented. Here are some floating-point literals: