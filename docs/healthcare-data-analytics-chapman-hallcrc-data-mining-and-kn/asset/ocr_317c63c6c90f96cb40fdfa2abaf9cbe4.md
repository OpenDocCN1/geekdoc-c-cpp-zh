x_i,l, where the indices i and l denote beat and lead numbers, respectively. Then, a straightforward approach to applying PCA on multichannel ECGs is to pile up the leads x_i,1, x_i,2,..., x_i,L of the i^th beat into a LP x 1 vector \hat{x}_i, defined by [21]

![](bbox=[0.445, 0.13, 0.895, 0.215])

For the ensemble of beats, M, the multichannel data matrix \hat{X} is represented by a LP x M matrix, which is written as

![](bbox=[0.445, 0.27, 0.895, 0.29])

Accordingly, \hat{X} replaces X in the above calculations. The formulation of X discussed in the previous section for a single-channel ECG denoising is applied again for determining the eigenvectors of the sample correlation matrix. Once PCA has been performed on the piled vector, the resulting eigenvectors are “depiled” so that the desired principal components coefficients can be determined for each lead.

# 5.4.1.3 Denoising Using Truncated Singular Value Decomposition

Instead of performing PCA on data matrix X, one can find the singular value decomposition of the P x M matrix X, which is defined as

![](bbox=[0.445, 0.47, 0.895, 0.49])

where, U is an P x P orthonormal matrix whose columns are the left singular vectors, and V is an M x M orthonormal matrix whose columns are the right singular vectors. The matrix S is a P x M nonnegative diagonal matrix containing the singular values \sigma_1, \sigma_2, ..., \sigma_p, such that \sigma_1 > \sigma_2 > ... > \sigma_p >= 0. Singular values of the signal preserve the information like noise level, the amount of signal energy, and the number of elements that make up the signal. The greater the singular values are, the more important the corresponding singular vectors are in representing the matrix X.

Since the segments of observed ECG signal are highly correlated, in the SVD domain, generally (for high SNR cases) higher observed singular values conserve the signal energy, whereas the lower singular values conserve the noise energy. Hence, by truncating the lower singular values, the effect of noise components in the signal reconstruction can be minimized. This technique is called the truncated singular value decomposition (TSVD) method [53]. The TSVD method involves the following steps.

+   1. Perform SVD on matrix X, and identify the nonsignificant singular values in the matrix S.

+   2. Set the nonsignificant singular values to zero and form a new diagonal matrix \hat{S}.

+   3. Reconstruct a denoised matrix \hat{X} = \mathbf{U}\hat{S}\mathbf{V}^T, which approximates matrix X in least squares sense.

+   4. Reconstruct a denoised ECG signal by concatenating the time segments.

One important aspect while applying the TSVD is the selection of singular values that belong to signal and noise subspace. For the lower SNR cases, the singular values of the signal and noise cannot be perfectly separated from each other (slow varying singular values). Assume that M1 singular values clearly belong to the signal subspace, next M2 singular values belong to both signal