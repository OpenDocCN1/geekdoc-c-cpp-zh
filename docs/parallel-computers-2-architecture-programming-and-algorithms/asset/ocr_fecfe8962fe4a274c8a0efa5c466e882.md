and similarly for \(\tilde{J}^{k,l}\) and \(f_{p,q}\). Equation (5.132a) permits the calculation of the Fourier harmonic amplitudes of the solution, \(\tilde{\Phi}^{k,l}\), by dividing the harmonics of the right-hand side, \(\tilde{J}^{k,l}\), by the known numerical factors in the square brackets. The following method of multiple Fourier transform (MFT) therefore suggests itself:

+   (a) Fourier analyse \(f_{p,q}\) using FFT, \(f_{p,q} \rightarrow \tilde{J}^{k,l}\);
+   (b) Parallel divide by \([\dots]\) of equation (5.132a), \(\tilde{J}^{k,l} \rightarrow \tilde{\Phi}^{k,l}\); (5.133)
+   (c) Fourier synthesis \(\tilde{\Phi}^{k,l}\) using FFT, \(\tilde{\Phi}^{k,l} \rightarrow \phi_{p,q}\).

Both the double Fourier analysis and the synthesis can conveniently be performed by first transforming all lines of data in the x direction as in figure 5.23(c) and then transforming the resulting data by lines in the y direction as in figures 5.23(d). This may clearly be seen by re-expressing equation (5.132b) equivalently as

```
\(\tilde{\Phi}^{k,l} = \frac{1}{n^2} \sum_n \left( \frac{1}{n} \sum_{p=0}^{n-1} \phi_{p,q} \exp(-2\pi i k p / n) \right) \exp(-2\pi i l q / n),\) (5.134)
```

where the inner summation is the transform in x and the outer summation the transform in y. We have assumed doubly periodic boundary conditions in the above explanation. However, Dirichlet (given value) conditions can be achieved if the finite sine transform is used and Neumann (given gradient) conditions if the finite cosine transform is used. These refinements do not affect the issues involved in parallel implementation.

The line transforms in equation (5.134) are all independent and may be performed in parallel with a parallelism of n or n\(^2\). In the first option we perform n real transforms in parallel using the best serial algorithm, that is to say the MULTFFT method of equation (5.100a) with m = n. The total time for the algorithm is therefore:

```
\(t_{\text{MULTFFT}} = 4 \times \frac{1}{2} \times 5n(n_{1/2} + n) \log_2 n,\) (5.135a)
\(= 10n(n_{1/2} + n) \log_2 n.\) (5.135b)
```

The factor of four in equation (5.135a) comes from the need to transform all points four times—an analysis and synthesis in both x and y directions—and the factor \(\frac{1}{2}\) arises because we are performing real rather than complex transforms. Alternatively if we perform n transforms in parallel using the parallel PARAFT\(_{\text{par}}\) algorithm then we have a parallelism of n\(^2\) and

```
\(t_{\text{PARAFT}_{\text{par}}} = 4 \times \frac{1}{2} \times 8(n_{1/2} + n^2) \log_2 n,\) (5.136a)
\(= 16(n_{1/2} + n^2) \log_2 n.\) (5.136b)
```