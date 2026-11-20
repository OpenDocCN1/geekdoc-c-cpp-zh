Goal: simple randomized alg. with O(n) running time with high probability. (whp) whp means Prob. >= 1 - 1/n^c for const c>0. in this case, c=1/4. (can boost with slower run time)

Idea: Find l & u in S where l <= m <= u & C=center l and u are close to n/2 largest.

Then let C be those x in S where l <= x <= u By we know |C| is small

So sort C, check |S<l| & output (n/2 - |S<l|)th smallest of C.

Need |S| = |C| = o(n) we'll aim for |C| = n^(3/4)

How to find "good" l & u?