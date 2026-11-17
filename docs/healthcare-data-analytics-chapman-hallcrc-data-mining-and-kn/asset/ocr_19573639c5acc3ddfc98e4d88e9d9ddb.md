matrices, and \(\phi_0\) is the diagonal matrix of full column rank. The dimension of \(\phi_0\) can be made square if it is not a square matrix by pruning a few singular values that are either zero or are close to zero. Let the pruned matrix \(\phi_0\) be denoted as \(\Phi\). Accordingly, the corresponding columns of \(V_0\) needs to be pruned. Let the pruned version of \(V_0\) be \(V\). Thus, the truncated matrix A can be written as \(A = V\Phi U\), where \(\phi\) is the \(n \times n\) dimension matrix and \(V\) is the \(m \times n\) dimension matrix. Substituting matrix A into Equation 5.48 results in

\(\mathbf{X}(t) = V\Phi \mathbf{U}(s(t)) = V\Phi \mathbf{z}(t)\) (5.50)

where

\(\mathbf{z}(t) = \mathbf{U}S(t),\) (5.51)

is the whitened mixed signals and \(\Phi^{-1}V^T\) is the whitening matrix. The problem now reduces to solve Equation 5.51 using a following JADE criterion

\(JADE(\mathbf{U}) = \sum_{k,m,n=1}^N |cum[s_k(t), s_k^*(t), s_n(t), s_m^*(t)]|^2\) (5.52)

Equation 5.52 can be further simplified to

\(JADE(\mathbf{U}) = \sum_{r=1}^{N^2} \| diag(\mathbf{U}^H \mathbf{Q}_r(\mathbf{B}_r) \mathbf{U}) \|^2 = \sum_{k=1}^N \sum_{r=1}^{N^2} |\mathbf{u}_k^H \mathbf{Q}_r(\mathbf{B}_r) \mathbf{u}_k|^2\) (5.53)

where, \(\mathbf{u}_k\) is the k-th column of \(\mathbf{U}\), \(\mathbf{B}_r\) with \(r = 1, 2, ..., N^2\) constitute a set of orthonormal bases for the space of \(N \times N\) matrices, \(\mathbf{Q}_r(\mathbf{B}_r)\) is the cumulant matrix defined element-wise as

\([\mathbf{Q}_c(\mathbf{B}_r)]_{ij} = \sum_{p,q=1}^N cum[y_k(t), s_k^*(t), s_n(t), s_m^*(t)] b_{pq}^c\) (5.54)

In Equation 5.54, \(cum(\cdot)\) cumulant, * denotes complex conjugate, and \(b_{pq}^c\) the \((p,q)\)-th element of \(\mathbf{B}_r\). Making the cumulant as diagonal as possible is making the data as independent as possible. The matrix that performs the diagonalization on cumulants can be translated to perform separation of the mixed data. Thus, if \(\mathbf{R}\) is the rotation matrix that makes the cumulant matrices as diagonal as possible, then a demixing matrix can be estimated as \(\mathbf{R}^T \cdot \mathbf{z}\) [78].

As a case study, let us see how the JADE algorithm can be applied for the separation of fetal ECG from maternal ECG. For this data set from the Daisy Database [62] was used. The raw channel consists of eight-channel raw data measured from a pregnant woman for 10 seconds. Channels 1 to 5 correspond to abdomen measurements, while Channels 6 to 8 are thoraco measurements. The data is sampled to 250 Hz. Figure 5.22 shows the raw channel mixed data. Note that the data shows clearly that the maternal and fetal ECG are mixed and needs to be separated in the presence of other sources of noises such as baseline wander. After initial preprocessing such as removal of baseline wander, which is a slow respiratory component dominating the measurement. Channels 1 to 5 are fed to the JADE algorithm. Figure 5.23 shows the separation of individual components, with maternal ECG and fetal ECG in Channels 1 and 3, respectively. The other channels consist of noise components. Some of the researchers have used the noise separation characteristics of ICA for signal denoising [1, 115].