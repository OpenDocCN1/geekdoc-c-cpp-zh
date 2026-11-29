```
1 #define _XCONCAT_(A, B) A ## B
2 #define _CONCAT_(A, B) _XCONCAT_(A, B)
3
4 #define _XCONCAT_U_(A) A # # u
5 #define CONCAT_U_(A) _XCONCAT_U_(A)
6 #define ULONG32_X(_c) _CONCAT_( _CONCAT_U_( _c ), 1)
7 #define ULONG32_MAX ULONG32_X(ULONG32(0x7fffffff))
8
unsigned long max = ULONG32_MAX;
```

Table 1959.1: Occurrence of the ## preprocessor operator (as a percentage of all occurrences of that operator). The form, ## identifier is a gcc extension (described in the Common Implementations subclause). Based on the visible form of the .c and .h files.

| Preprocessing Token Sequence | % |
| :--- | :--- |
| identifier ## identifier | 70.2 |
| , ## identifier | 24.2 |
| identifier ## identifier ## identifier | 15.7 |
| others | 4.8 |
| integer-constant ## identifier | 1.8 |
| integer-constant ## identifier ## integer-constant | 1.0 |
| identifier ## integer-constant | 1.0 |

# Semantics

1959 If, in the replacement list of a function-like macro, a parameter is immediately preceded or followed by a ## preprocessing token, the parameter is replaced by the corresponding argument's preprocessing token sequence;

# Commentary

In this case the argument will not have been macro expanded before this replacement occurs (so if it consists of more than one preprocessing token only the first, and/or the last, are operated on).

Another facility relied on in much current practice but not specified in K&R is “token pasting” or building a new token by macro argument substitution. One pre-C89 implementation replaced a comment within a macro expansion by no characters instead of the single space called for in K&R. The C89 Committee considered this practice unacceptable.

As with “stringizing”, the facility was considered desirable, but not the extant implementation of this facility, so the C89 Committee invented another preprocessing operator. The ## operator within a macro expansion causes concatenation of the tokens on either side of it into a new composite token.

The specification of this pasting operator is based on these principles:

+   - Paste operations are explicit in the source.
+   - The ## operator is associative.
+   - A formal parameter as an operand for ## is not expanded before pasting. The actual parameter is substituted for the formal parameter; but the actual parameter is not replaced. Given, for example
+     1 #define a(n) aaa ## n
+     2 #define b 2
+     the expansion of a(b) is aaa, not aaa2 or aaan.
+   - A normal operand for ## is not expanded before pasting.