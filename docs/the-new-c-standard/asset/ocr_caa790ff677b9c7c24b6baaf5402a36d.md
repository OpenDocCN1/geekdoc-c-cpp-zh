# C++

Support for the FP_CONTRACT pragma is new in C99 and not specified in the C++ Standard.

# Example

Use of a fused add/multiple instruction can result in a symmetric expression returning a non-symmetric result. When x and y have the same value the argument to sqrt, in the following code, may be negative if a fused instruction is used (i.e., the two multiplications may be performed with different significant digits and rounding).

```
if (x == y)
    {
#pragma STDC FP_CONTRACT off
    return sqrt(x*x - y*y);
    }
```

Otherwise, whether and how expressions are contracted is implementation-defined.(76)

# Commentary

Contraction requires support from both the processor and the translator. (Even although fused instructions may be available on a processor, a translator may not provide the functionality needed to make use of them.) For instance, in a+b+c+d there are a number of options open to an implementation that supports a contracted multiply/add. The instruction sequence used to evaluate this expression is likely to be affected by the values from previous operations currently available in registers.

# C++

The C++ Standard does not give implementations any permission to contract expressions. This does not mean they cannot contract expressions, but it does mean that there is no special dispensation for potentially returning different results.

# Common Implementations

The operator combination multiply/add is the most commonly supported by processors because of the frequency of occurrence of this pair in FFT and matrix operations (these invariably occur in signal processing applications). Other forms of contraction have been proposed for other specialist applications (e.g., cryptography[1518]).

The floating-point units in the Intel i860[634] can operate in pipelined or scalar mode, with a variety of options on how the intermediate results are fed into the different units. Depending on the generated code it is possible for the evaluation of a+b×z to differ from c×d÷z, even when the products a+b and c×d are equal (this issue is discussed in WG14 document N291).

# Coding Guidelines

Even in those cases where a developer is aware that expression contraction may occur, there is no guarantee that it will be possible to estimate its impact. For complex expressions the implementation-defined behavior may be sufficiently complex that developers may have difficulty deducing which, if any, subexpression evaluations have been contracted. (One way of finding out the translator’s behavior is to examine a listing of the generated machine code.) Once known, what use is this information, on contracted expressions, to a developer? Probably none. The developer needs to look at the issue from a less-detailed perspective.

The only rationale for supporting contracted expressions is improved runtime performance. In those situations where the possible improvement in performance offered by contraction is not required it only introduces uncertainty, a cost for no benefit. Because the default behavior is implementation-defined (no contraction unless requested might have been a better default choice by the C Committee), it is necessary for the developer to ensure that contraction is explicitly switched off, unless it is explicitly required to be on.