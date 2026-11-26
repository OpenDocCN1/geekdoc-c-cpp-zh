Let us now briefly explain the code of Listing 19.1. On line 4 the function `oneStep` randomly chooses a vertex of the graph. The expression `FRANDOM` is a macro generating a random number uniformly distributed in [0,1). This expression can be substituted with your preferred pseudorandom number generator, paying attention to the fact that this generator should never return the value 1, since in that case `site` may take on an invalid value (in a vector of $N$ elements, the index of the last element is $N - 1$).

To compute the difference in energy \(\Delta E\) between the proposed and the current configuration, we just need to add the contributions of the terms in (19.20) containing the variable \(s_i\) we propose to flip,

\(\Delta E = - \sum_{j \in V(i)} \Delta s_i s_j = 2s_i \sum_{j \in V(i)} s_j \ , \quad (19.24)\)

where \(\Delta s_i = -2s_i\) for a spin flip and \(V(i)\) represents the set of nearest neighbors of \(i\). In function `oneStep` of Listing 19.1 the variable `sum` is first used to compute the sum \(\sum_{j \in V(i)} s_j\) (lines 7-10) and then, from line 11 onward, to store the value of \(\Delta E/2\).

The construct `if` on line 12 checks whether one of the two sufficient conditions to accept the newly proposed configuration is verified. In case it is, the spin `s[site]` is flipped (line 13). Otherwise, the execution returns to the calling function without changing the configuration of the spins.

The two conditions to accept the new configuration (line 12) are \(\Delta E \le 0\), corresponding to the expression `sum <= 0`, or \(r \le \exp(-\Delta E/T)\) which we wrote as `FRANDOM < prob[sum]`. Note that the order of the conditions guarantees that, if the new configuration has been accepted because \(\Delta E \le 0\), no random number is extracted (thus saving time). Moreover, we can use the variable `sum` in the second condition on line 12 as an index of the array `prob[]`. Indeed, when the program starts to read `prob[sum]` the first condition is false and the variable `sum` certainly takes a positive integer value.

# 19.4.1 Use of look-up tables

We now discuss the form of the second condition of line 12 in more detail. As before, the macro `FRANDOM` represents a random number in [0,1), while in the array `prob[]` we list the values the expression \(\exp(-\Delta E/T)\) might take on. Because of the discrete nature of the variable \(\Delta E\), the expression \(\exp(-\Delta E/T)\) can only take a finite number of different values. Given that `sum` equals \(\Delta E/2\), we just need to assign `prob[i] = exp(-2.0 * i`