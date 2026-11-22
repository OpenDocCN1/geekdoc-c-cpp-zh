Ignoring the factor of \( n^{-1} \) in equation (5.71a), which can be included outside the routine for Fourier transformation, both the direct and inverse transform can be expressed as

\( y_j = \sum_{j=0}^{n-1} \omega_n^{jk} x_j, \quad 0 \leqslant j \leqslant n-1, \quad (5.73a) \)

where

\( \omega_n = \begin{cases} \exp(-2\pi i/n) & \text{in analysis,} \\ \exp(+\pi i/n) & \text{in synthesis.} \end{cases} \quad (5.73b) \quad (5.73c) \)

The association of the negative sign with Fourier analysis in equation (5.73b) and the positive sign with Fourier synthesis is arbitrary. We have followed the conventions of transmission theory and Bracewell (1965). Clearly the choice is immaterial and can be accommodated by the appropriate choice of \( \omega_n \). The algorithm is the same in both cases. Being the \( n \)th root of unity, \( \omega_n \), has the important property that

\( \omega_n^n = 1, \quad (5.74a) \)

and thus

\( \omega_n^{s+t} = (\omega_n^s)\omega_n^t = \omega_n^{s+t}, \)

where \( s \) and \( t \) are integers. The definitions (5.73b,c) also show that any common factor may be removed from or inserted into both the subscript and superscript of \( \omega_n^s \) without altering its value. Thus, for example,

\( \omega_n^{n/2} = \omega_1^{1/2} = \omega_2 = -1. \quad (5.74b) \)

Frequently the function to be transformed is real, say \( g_j \), and the transforms are expressed in terms of sines and cosines. Thus, assuming \( n \) is even,

\( g_j = \frac{1}{n} [a_0 + a_{n/2}(-1)^j] + \sum_{k=1}^{n/2-1} [a_k \cos(2\pi jk/n) + b_k \sin(2\pi jk/n)], \quad (5.75a) \)

where

\( a_k = \frac{2}{n} \sum_{j=0}^{n-1} g_j \cos(2\pi jk/n) \quad (5.75b) \)

and

\( b_k = \frac{2}{n} \sum_{j=0}^{n-1} g_j \sin(2\pi jk/n). \quad (5.75c) \)

The coefficients of \( a_k \) and \( b_k \) of the real transform are simply related to the