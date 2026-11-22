as may easily be proved:

\sum_{j=0}^{n-1} \alpha^{kj} \alpha^{-kj'} = \sum_{j=0}^{n-1} \alpha^{(k-k')j}. (5.112a)

Summing the geometric series and using the fact that \alpha^n = 1, we obtain

\sum_{j=0}^{n-1} \alpha^{kj} \alpha^{-kj'} = \frac{\alpha^{(k-k')n} - 1}{\alpha^{k-k'} - 1} = 0, \quad \text{if } k \neq k'. (5.112b)

Returning to the definition (5.112a) we obtain directly

\sum_{j=0}^{n-1} \alpha^{kj} \alpha^{-kj} = \sum_{j=0}^{n-1} (\alpha^0)^2 = \sum_{j=0}^{n-1} 1 = n, \quad \text{if } k = k'. (5.112c)

This property is analogous to the orthogonality relation (5.72b). The functions \alpha^j are plotted for the case t = 2 in figure 5.22.

The most useful types of Fermat number transforms arise when \alpha is a power of two, when they are called the Rader (1972) transform (rt). In this case all the multiplications by powers of \alpha in equation (5.111) may be achieved by shifting, and especially rapid computer codes can be written. There is also a relation between the number of binary digits (bits) that are used in the number representation and the length n of the transform. Integers in the range 0, 1, ..., F_t - 1 = 2^b, where b = 2^t, require b + 1 bits for their representation because the number 2^b = -1 mod F_t (a one followed by b zeros) is included in the range. All other numbers in the range may be represented by b bits.

If \alpha = 2 the length of the transform is, in general,

n = 2b = 2^{t+1}, (5.113a)

and its reciprocal, that is required in equation (5.111b), is given by

n^{-1} = F_t - 2^{-(b+t+1)}. (5.113b)

If the binary digits are numbered from 0 to b, starting at the least significant digit, n^{-1} has ones in the zeroth bit and in bits b-1 to b-1-t inclusive. To prove equation (5.113b) we calculate
mn^{-1} = 2^{t+1}(F_t - 2^{-b+t+1}) = 2^{t+1}F_t - 2^b,

and, since 2^b = F_t - 1,
mn^{-1} = 2^{t+1}F_t - (F_t - 1)
= (2^{t+1} - 1)F_t + 1 = 1 mod F_t. (5.113c)