t(N) = O(f(N))

The formal meaning of this expression is that f(N) is an approximation of t(N) with the following characteristic: it must be possible to find a constant N₀ and a positive constant C so that for every value of N ≥ N₀, the following condition holds:

t(N) ≤ C × f(N)

In other words, as long as N is “large enough,” the function t(N) is always bounded by a constant multiple of the function f(N).

When it is used to express computational complexity, the function t(N) represents the actual running time of the algorithm, which is usually difficult to compute. The function f(N) is a much simpler formula that nonetheless provides a reasonable qualitative estimate for how the running time changes as a function of N, because the condition expressed in the mathematical definition of big-O ensures that the actual running time cannot grow faster than f(N).

To see how the formal definition applies, it is useful to go back to the selection sort example. Analyzing the loop structure of selection sort showed that the operations in the innermost loop were executed

(N² + N) / 2

times and that the running time was presumably roughly proportional to this formula. When this complexity was expressed in terms of big-O notation, the constants and low-order terms were eliminated, leaving only the assertion that the execution time was O(N²), which is in fact an assertion that

(N² + N) / 2 = O(N²)

To see that this expression is indeed true under the formal definition of big-O, all you need to do is find constants C and N₀ so that

(N² + N) / 2 ≤ C × N²

for all values of N ≥ N₀. This particular example is extremely simple. All you need to do to satisfy the constraints is to set the constants C and N₀ both to 1. After all, as long as N is no smaller than 1, you know that N² ≥ N. It must therefore be the case that

(N² + N) / 2 ≤ (N² + N²) / 2