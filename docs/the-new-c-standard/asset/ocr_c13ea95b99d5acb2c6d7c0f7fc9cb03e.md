Ratliff[1165] modified vpc[331] to attempt to minimize the amount of stack frame storage required for locally defined objects (by using the same storage for different objects, based on the regions of code over which those objects were accessed; the SPARC architecture was used, which has alignment requirements). Table 1529.1 showed the affect of inlining on the amount of storage that is saved.

# Table 1529.1: Number of bytes of stack space needed by various programs before and after inlining (automatically performed by vpc). Bytes saved refers to the amount of storage saved by optimizing the allocation of locally defined objects. Adapted from Ratliff.[1165]

| Program | Stack Size | Bytes Saved (%) | Inlined Stack Size | Inlined Bytes Saved (%) | Program | Stack Size | Bytes Saved (%) | Inlined Stack Size | Inlined Bytes Saved (%) |
|---|---|---|---|---|---|---|---|---|---|
| ackerman | 312 | 8 (2.56) | 232 | 8 (3.45) | linpack | 1.504 | 48 (3.19) | 3,312 | 112 ( 3.38) |
| bubblesort | 568 | 8 ( 1.41) | 136 | 8 (5.88) | mincost | 1.216 | 0 (--) | 192 | 8 ( 4.17) |
| ca | 396 | 0 (--) | 96 | 0 (--) | perf | 1.536 | 0 (--) | 400 | 40 (10.00) |
| cpp | 668 | 0 (--) | 192 | 0 (--) | scilab | 2.536 | 0 (--) | 5,784 | 16 ( 2.78) |
| csplit | 1,488 | 0 (--) | 728 | 0 (--) | spline | 560 | 8 (1.43) | 200 | 8 ( 4.00) |
| ctags | 8,144 | 0 (--) | 24,544 | 88 (0.36) | tr | 192 | 0 (--) | 96 | 0 (--) |
| dhrystone | 664 | 0 (--) | 200 | 8 (4.00) | tsp | 3.008 | 8 (0.27) | 2,216 | 56 ( 2.53) |
| grep | 592 | 0 (--) | 304 | 0 (--) | whetstone | 568 | 0 (--) | 488 | 296 (60.56) |
| join | 480 | 0 (--) | 96 | 0 (--) | yacc | 4.232 | 0 (--) | 1,360 | 8 ( 0.59) |
| lex | 8,472 | 0 (--) | 7,208 | 8 (0.11) | average | 1.989 | 4 (0.47) | 2.510 | 34 ( 5.23) |

Automatically inlining all functions can lead to very large program images. While heuristics based on number of calls and function size can reduce code expansion, information on which functions are frequently called during program execution enables a more targeted approach to inlining to be made (see Arnold, Fink, Sarkar, and Sweeney[57] for a comparison of inlining performance based on using static and dynamic information, Java based).

The translator for the HP-was DEC-Tru64 platform supports the __forceinline storage-class modifier.[610] Functions declared using this modifier are unconditionally inlined by the translator.

# Coding Guidelines

The term type safe macro (because the types of the arguments are checked) or simply safe macro (because the arguments are only evaluated once) are sometimes applied to the use of inline functions.

> The extent to which such suggestions are effective is implementation-defined.[119]

# Commentary

There is no requirement on an implementation to handle calls to a function defined with the inline function specifier any differently than calls to a function defined without one. This behavior parallels that for the register storage-class specifier.

# C++

```
7.1.2p2 An implementation is not required to perform this inline substitution at the point of call;
```

A C++ implementation is not required to document its behavior.

# Coding Guidelines

Drawing parallels with the implementation-defined behavior of the register storage class would suggest that although this behavior is implementation-defined, no recommendation against its use be given. However, there is an argument for recommending the use of inline in some circumstances. Developers sometimes use macros because of a perceived performance advantage. Suggesting that an inline function be used instead may satisfy the perceived need for performance (whether or not the translator performs any inlining is often not relevant), gaining the actual benefit of argument type checking and a nested scope for any object definitions.