Simple computation (on types or values) not using compile-time tests or iteration, for example, && of Booleans (§24.4) or addition of units (§28.7.1)

+   [3] Computation using explicit compile-time tests, for example, a compile-time if (§28.3).

+   [4] Computation using compile-time iteration (in the form of recursion; §28.3.2).

# Section 28.1

# Introduction

The ordering indicates the level of complexity, with implications for the difficulty of the task, the difficulty of debugging, and the likelihood of error.

So, metaprogramming is a combination of “meta” and programming: _a metaprogram is a compile-time computation yielding types or functions to be used at run time._ Note that I don’t say

“template metaprogramming” because the computation may be done using **constexpr** functions.

Note also that you can rely on other people’s metaprogramming without actually doing metaprogramming yourself: calling a **constexpr** function hiding a metaprogram (§28.2.2) or extracting the type from a template type function (§28.2.4) is not in itself metaprogramming; it just uses a metaprogram.

Generic programming usually falls into the first, “no computation” category, but it is quite possible to support generic programming using