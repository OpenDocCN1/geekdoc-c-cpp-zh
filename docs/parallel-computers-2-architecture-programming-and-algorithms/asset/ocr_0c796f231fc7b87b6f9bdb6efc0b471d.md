This list of applications is by no means exhaustive. Other applications involving digital filtering, calculation of covariances and spectral densities, averaging and smoothing and the Laplace transform are discussed by Cooley et al (1967).

# 5.5.1 Fast Fourier transform

The fast Fourier transform is a collective term for a group of methods for the rapid evaluation of the finite Fourier transform (or Fourier analysis):

\(\hat{T}^k = \frac{1}{n} \sum_{j=0}^{n-1} \exp(-2\pi i j k / n) f_j, \quad 0 \leqslant k \leqslant n-1, \quad (5.71a)\)

where \(f_j\) are the set of \(n\) complex data to be transformed and \(\hat{T}^k\) are the set of \(n\) complex harmonic amplitudes resulting from the transformation. A direct evaluation of the definition (5.71a) would require \(n\) complex multiplications and \(n\) complex additions per harmonic, or a total of \(8n^2\) real arithmetic operations for the evaluation of all \(n\) harmonics. The value of the FFT algorithm is that it reduces this operation count to approximately \(5n \log_2 n\) real arithmetic operations. The ratio of the performance of the FFT to the direct evaluation on a serial computer is therefore

\(P_{FFT} / P_{DE} = 8n^2 / 5n \log_2 n \simeq n / \log_2 n. \quad (5.71b)\)

This ratio varies from about 18 (\(n = 128\)) to about 102 (\(n = 1024\)) and to about \(5 \times 10^4\) (\(n \approx 10^6\)). It is not surprising therefore that the publication of the FFT by Cooley and Tukey (1965) has led to a major revolution in numerical methods. Although Cooley, Lewis and Welch (1967) cite earlier works containing the idea for \(n \log_2 n\) methods (e.g. Runge and König 1924, Stumpff 1939, Danielson and Lanczos 1942, Thomas 1963) these were not generally known. Before 1965 Fourier transformation was thought to be a costly \(n^2\) process that could only be conducted sparingly and was usually best avoided; after 1965 it became a relatively cheap process, orders of magnitude faster than had been previously thought.

The transform (5.71a) has the inverse (or Fourier synthesis):

\(f_j = \sum_{k=0}^{n-1} \exp(2\pi i j k / n) \hat{T}^k, \quad 0 \leqslant j \leqslant n-1, \quad (5.72a)\)

which may be proved using the orthogonality relation:

\(\sum_{k=0}^{n-1} \exp[2\pi i k (j - j') / n] = n \delta_{jj'}, \quad (5.72b)\)

where \(\delta_{jj'}\) is the Kronecker delta:

\(\delta_{jj'} = \begin{cases} 0 & j \neq j', \\ 1 & j = j'. \end{cases} \quad (5.72c)\)