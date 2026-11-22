In order to concentrate on essentials, the above discussion of routing has assumed that one is performing a single one-dimensional transform of length equal to the number of available processors. For a discussion of routing delays for multiple and multi-dimensional transforms which do not necessarily match the size of the processor array, the reader is referred to the original papers, particularly Jesshope (1980a, b).

# 5.5.6 Number theoretic transforms

Number theoretic transforms, in particular the Fermat number transform, have important applications in picture processing, and in the solution of partial differential equations (see §5.6.2) as was first considered by Eastwood and Jesshope (1977). These transforms have also been advantageously employed in digital signal processing by Pollard (1971), Rader (1972) and Agarwal and Burrus (1974, 1975). They play an analogous role to the Fourier transform when arithmetic is conducted modulo \(F_r = 2^{2^r} + 1\), the rth Fermat number, and functional values are confined to the integers \(0, 1, ..., F_r - 1\) (technically a ring of integers). In this case one may define the number theoretic transforms as

\(\hat{x}_k = \sum_{j=0}^{n-1} \alpha^{-kj} x_j (\text{mod } F_r),\) (5.111a)

which has the inverse

\(x_j = n^{-1} \sum_{k=0}^{n-1} \alpha^{kj} \hat{x}_k (\text{mod } F_r),\) (5.111b)

where \(x\) is the \(n\)th root of unity (modulo \(F_r\)). Thus

\(\alpha^n = 1.\) (5.111c)

Comparing equations (5.111) with the definition of the finite Fourier transform (5.73) and (5.74), we see that \(x\) has the same properties in the ring of integer values as does \(\omega\) in the field of complex numbers. Consequently all the fast algorithms that were developed for the Fourier transform in §§5.5.2 to §5.5.5 can be applied equally well to the calculation of the number theoretic transform, provided that the arithmetic is conducted modulo \(F_r\). Note however that it is usual to associate the scale factor \(n^{-1}\) with the inverse transform (5.111b). This is the opposite convention to that used for the Fourier transform, in which the factor was associated with the forward transform (5.71a).

The integer functions \(\alpha^{kj}\) and \(\alpha^{-kj}\) are orthogonal, like the functions \(\omega^{\pm kj}\),