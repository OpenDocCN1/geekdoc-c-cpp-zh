# 4.4.12 Exact Solution as a Series of Chebychev Polynomials

The Chebychev polynomials of the second kind are defined by (II.5.129b) ≡ (4.259a) implying (4.259b, c):

\( U_N(\cos \phi) = 2^{1-N} \frac{\sin[(N+1)\phi]}{\sin \phi}, \) (4.259a)

\( N = 2n - 2m - 1: \quad \sin^2[2(n-m)\phi] = 2^{2n-2m-2} \sin \phi U_{2n-2m-1}(\cos \phi). \) (4.259b, c)

Substitution of (4.259c) in (4.251) specifies the inverse elliptic sine as a series of Chebychev polynomials of second kind:

\(\arg \sin(\phi, q) = A\phi + \sum_{m=1}^{\infty} \left(\frac{q}{2}\right)^m \frac{(2n-1)!}{(2n)!!} \sum_{m=0}^{n-1} \frac{(-)^{\gamma-m}}{n-m} \binom{2n}{m} \times 2^{2n-2m-2} \sin \phi U_{2n-2m-1}(\cos \phi). \) (4.260)

Using (4.246a; 4.259c) in (4.254a) leads to the equivalent result:

\(\omega_0 t \sqrt{1+\gamma} = A \arcsin\left(\frac{x}{a}\right) + \frac{x}{a} \sum_{m=1}^{\infty} \left(-\frac{\gamma}{\gamma+1}\right)^m \left[\frac{(2n)!}{(n!)^2 2^{2n}}\right]^2 \times \sum_{m=0}^{n-1} \frac{(-)^{\gamma-m}}{n-m \ m!} \frac{2^{2n-m-2}}{(2n-m)!} U_{2n-2m-1}\left(\sqrt{1-\frac{x^2}{a^2}}\right), \) (4.261)

that specifies (problem 111) in inverse form the trajectory of the anharmonic oscillator for (4.215a) with biquadratic potential (4.215b) in terms of a Chebychev polynomial of the second kind (4.259a) using the amplitude a in (4.218b), natural frequency (4.221c), and non-linearity parameter (4.244c). In the linear case \(\gamma = 0\), only the first term on the r.h.s. of (4.261) remains, leading to the harmonic oscillator (4.223b) since \(A = 1\) in (4.256b). The lowest order \(O(\gamma)\) non-linear perturbation is considered next as concerns: (i) the frequency (subsection 4.4.13); (ii) the amplitude (subsection 4.4.14); and (iii) the generation of harmonics (subsection 4.4.15).