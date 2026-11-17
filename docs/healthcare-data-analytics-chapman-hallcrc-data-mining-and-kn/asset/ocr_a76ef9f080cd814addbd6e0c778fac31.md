![](bbox=[0.29, 0.06, 0.72, 0.31])

FIGURE 5.14: An example of SVD for ECG signal denoising. The signal is denoised by retaining only the first two singular values.

and noise subspaces, and the remaining N - (M1 + M2) singular values belong to the noise subspace. In such cases a filter f is designed in such a way that the singular values in the SVD mapping are modified. The expression for the filter function f_i, i = 1, 2, ..., P is defined as [91]

```
f_i = \left\{ \begin{array}{ll} 1, & i \le M1 \\ e^{-\beta(i-M1)} & M1 < i \le M2 \\ 0, & i > M1 + M2 \end{array} \right. (5.40)
```

is applied to the singular values, \sigma_i = f_i * \sigma_i, to obtain modified singular value matrix \hat{S}. Here \beta is a weighting coefficient. Finally, the \hat{S} matrix is used to reconstruct the noise-free matrix X by X = U\hat{S}V^T. Figure 5.14 shows an application of SVD for signal denoising.

# 5.4.2 Wavelet Filtering

Discrete Wavelet Transform (DWT) is a method, which has the ability to represent a large class of well-behaved functions with a sparse representation in wavelet space. So, when DWT is applied to a noisy ECG signal, the noise-free component of the signal (true signal) will be concentrated in a small number of larger coefficients, while the noise will be distributed as smaller coefficients. So by applying simple threshold to the smaller coefficients and by performing the inverse wavelet transform (IDWT), noise-free ECG reconstruction can be obtained (Figure 5.14). However, choice of the threshold value and the thresholding scheme play a crucial role in denoising the ECG signal.

Let y_m(n) = u_m(n) + v_m(n) be the wavelet coefficients obtained by performing DWT on the noisy signal, x(n), in which u_m(n) are the coefficients of the noise-free signal and v_m(n) are the coefficients of the noise, m being the level of decomposition that denotes the n^th frequency band. The threshold levels for modification of the wavelet coefficients should be set for each decomposition level m with respect to the noise level v_m (its standard deviation \sigma_{v,m}). When the noise level is low, the threshold values are low, and the risk of corrupting the true signal, s(n) is low. Donoho [34] has proposed a universal thresholding method where the threshold value is given by \sqrt{2 \log G}, where G is the number of wavelet coefficients. Universal threshold yields near-optimal mean-squared error (MSE) rates over a range of signal smoothness classes, and produces visually appealing reconstruction irrespective of the size of the samples, G. However, it is well known that universal threshold