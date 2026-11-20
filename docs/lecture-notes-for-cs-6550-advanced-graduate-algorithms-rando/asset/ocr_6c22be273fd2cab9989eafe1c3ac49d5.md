# Theorem: [Azar, Broder, Karlin, Upfal '94]

Max load is O(loglogn) with high probability.

More generally, with d>=2 choices, it's O((loglogn)/logd)

# Proof high-level idea:

Let Bi = # of bins with load >= i at the end of the assignment

Suppose we could prove Bi <= beta whp

Then, Pr( ball i is assigned to a bin with load >= i ) <= (beta/n)^2

since need L(j), L(k) >= i for it to occur.

Thus, B_{i+1} <= Bin(n, (beta/n)^2)

the mean of is beta^2 / n

& it should be close by Chernoff bound.