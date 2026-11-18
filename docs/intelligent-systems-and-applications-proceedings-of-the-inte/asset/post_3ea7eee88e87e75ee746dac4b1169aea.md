
prefix block-interchanges on $k$-ary strings, where $k \ge 3$, or design an approximate algorithm to solve the prefix block-interchange distance problem on binary strings.

## References

- 1. Chitturi, B., Sudborough, H.: Bounding prefix transposition distance for strings and permutations. Theoretical Computer Science 421, 15-24 (2012)
- 2. Christie, D. A., Irving, R. W.: Sorting strings by reversals and by transpositions. SIAM Journal on Discrete Mathematics 14, 289-300 (2001)
- 3. Dutta, A. K., Hasan, M., Rahman, M. S.: Prefix transpositions on binary strings. Information Processing Letters 113, 265-270 (2013)
- 4. Fertin, G., Labarre, A., Rusu, I., Tannier, E., Vialette, S.: Combinatorics of genome rearrangements. MIT Press, Cambridge, Massachusetts (2009)
- 5. Garey, M. R., Johnson, D. S.: Computers and Intractability: A Guide to the Theory of NP-completeness. W. H. Freeman, San Francisco, CA, (1979)
- 6. Hurkens, C. A. J., Iersel, L. van, Keijsper, J., Kelk, S., Stougie, L., Tromp, J.: Prefix reversals on binary and ternary strings. SIAM Journal on Discrete Mathematics 21, 592-611 (2007)
- 7. Radcliffe, A. J., Scott, A. D., Wilmer, E. L.: Reversals and transpositions over finite alphabets. SIAM Journal on Discrete Mathematics 19, 224-244 (2006)
- 8. Sankoff, D.: Gene and genome duplication. Current Opinion in Genetics & Development 11, 681-684 (2001)

## Weighted Radial Basis Function Kernel-Based Support Vector Machines for Multispectral Magnetic Resonance Brain Image Classification

Clayton Chi-Chang Chen$^{1,2}$, Shih-Yu Chen$^{1}$, Hsian-Min Chen$^{4}$, Bor-Hung Lin$^{5}$, Yen-Chieh Ouyang$^{6}$, Jyh-Wen Chai$^{1,7}$, Ching-Wen Yang$^{1}$, San-Kan Lee$^{1}$, and Chein-I Chang$^{8}$

$^{1}$Department of Radiology, Taichung Veterans General Hospital, Taichung, Taiwan
$^{2}$Department of Radiological Technology, Central Taiwan University of Science and Technology, Taichung, Taiwan
$^{3}$Department of Computer Science and Information Engineering, National Yunlin University of Science and Technology, Yunlin, Taiwan
sychen@yuntech.edu.tw
$^{4}$Department of Medical research, Taichung Veterans General Hospital, Taichung, Taiwan
$^{5}$Department of Electrical Engineering, National Chung Hsing University, Taichung, Taiwan
$^{6}$Department of Radiology, China Medical University Hospital, Taichung, Taiwan
$^{7}$Computer Center, Taichung Veterans General Hospital, Taichung, Taiwan
$^{8}$Department of Computer Science and Electrical Engineering University of Maryland, Baltimore County, Baltimore, MD 21250

**Abstract.** One commonly used kernel in kernel-based support vector machine (SVM) approaches is radial basis function (RBF). This paper develops a weighted RBF (WRBF)-SVM by extending RBF kernels used by SVM to weighted RBF (WRBF) kernels by introducing a weighting matrix $\Lambda$ into RBF kernels in which case there is no need of determining optimal values of parameters used in SVM, a long-standing issue encountered in implementing SVM. A key to success in implementing WRBF kernels is to design different appropriate weighting matrices to implement WRBF kernels. Three weighting matrices are of particular interest, covariance matrix, correlation matrix and within-class scatter matrix. Experimental results demonstrate that WRBF kernels significantly improve over un-weighted RBF kernels in SVM-classification. Most importantly, WRBF-SVM offers a significant advantage over kernel-based SVM (KSVM) in that there is no need of determining optimal values of the parameters used by SVM.

**Keywords:** Radial basis function (RBF) kernel. Weighted RBF (WRBF). Support Vector Machines (SVMs).

## 1 Introduction

Kernel-based classifiers generally use non-linear kernels to solve linear non-separable problems. The most notable example is kernel-based support vector machines (SVMs) which have received considerable interests in recent years [1-13]. However, in order for an SVM to perform effectively, the selection of kernels plays a key role in its success. Among all available kernels the radial basis function (RBF) is the most widely used kernel. But determining the value of its user parameter, i.e., the width of the kernel, is crucial. In the past, a general approach to finding an appropriate value of kernel is somewhat trial and error. This paper presents a weighted RBF kernel (WRBF) approach where the idea of WRBF kernels can be traced back to the work [14]. Interestingly, its application to RBF kernels is new and has not been investigated or explored before. It includes SVMs using RBF as its special case with the commonly used RBF being considered to uniformly weighted. Two advantages can be gained from WRBF kernels. One is to introduce a weighting matrix to account for significance of data samples used to form an RBF kernel. The other is to determine the value of the parameter via set of training samples. Three matrices, covariance matrix, correlation matrix and within-class scatter matrix derived in [14] can be used to design WRBF kernels. According to our conducted experiments SVMs using WRBF kernels generally perform better than SVMs using only RBF.

## 2 SVM Using Weighted RBF Kernels

### Kernels Used in SVM

Let \(\{s_k\}_{k=1}^K\) be support vectors used to train SVMs where \(s_k\) is \(k^{th}\) support vector for class i. To implement kernels three types of kernels, RBF kernel, polynomial kernel and sigmoid function kernel, are generally used and described as follows.

- 1. Polynomial kernel, \(\left(1 + \mathbf{x}^T \mathbf{y}\right)^p\),

- 2. RBF kernel, 
- \[ \exp\left( - \frac{1}{2\sigma_{SVM}^2} \| \mathbf{x} - \mathbf{y} \|^2 \right) \] (1)

where the subscript of \(\sigma_{SVM}\) indicates the parameter \(\sigma\) is used to perform SVM.

- 3. Sigmoid function kernel, \(\tanh(\beta_0 + \beta_1 \mathbf{x}^T \mathbf{y})\).

### A.1 White Gaussian Kernels

The RBF kernel given by (1) is the most popular one that has been widely used by many kernel-based approaches. Interestingly, \(\| \mathbf{x} - \mathbf{y} \|^2\) in the exponent of (1) can be re-expressed and re-interpreted by various ways such as Euclidean distance, least squares error, inner product, < > etc. Specifically, if the **x** and **y** in (1) are considered as a data sample vector and the sample mean respectively, (1) becomes

$$ \exp\left(-\frac{1}{2\sigma^2}(\mathbf{x}-\boldsymbol{\mu})^T(\mathbf{x}-\boldsymbol{\mu})\right) $$ (2)

which is an independent identically Gaussian distributed random vector with the variance given by $\sigma^2$. In this case, the kernel described by (2) is referred to as white Gaussian kernel.

### A.2 Color Gaussian Kernels

It is natural to extend the white Gaussian kernel (2) to color Gaussian kernel by incorporating the sample covariance matrix K into (2) as follows.

$$ \exp\left(-\frac{1}{2}(\mathbf{x}-\boldsymbol{\mu})^T \mathbf{K}^{-1}(\mathbf{x}-\boldsymbol{\mu})\right) $$ (3)

If the sample covariance matrix K is replaced by $\sigma^2 I$ with I being identity matrix, the color Gaussian kernel (3) is then reduced to the white Gaussian kernel (2). Since the exponent of (3), $(\mathbf{x} - \boldsymbol{\mu})^T \mathbf{K}^{-1} (\mathbf{x} - \boldsymbol{\mu})$ in (3), is also the Mahalanobis distance, the color Gaussian kernel can be called Mahalanobis kernel.

### Fisher's RBF Kernels

Assume that there are n training sample vectors, $\{ \mathbf{r}_{i_j} \}_{j=1}^{n_j}$ for $j^{th}$ class $C_j, j=1, 2, \cdots, p$ with $n_j$ being the number of training sample vectors in $C_j$. Let $\bar{\mathbf{r}}$ be the global mean of the entire training sample vectors, $\{ \mathbf{r}_{i_j} \}_{j=1}^{n_j}_{i=1}^{n_j} = \{ \mathbf{r}_i \}_{i=1}^n$, denoted by $\boldsymbol{\mu}$ where $n_i = \sum_{j=1}^p n_j$ and $\boldsymbol{\mu}_j$ be the means of the training sample vectors in the $j^{th}$ class $C_j$, denoted by $\boldsymbol{\mu}_j = (1/n_i) \sum_{\mathbf{r} \in C_j} \mathbf{r}_j$. Fisher's linear discriminant analysis (FLDA) is to find a set of vectors that projects all data sample vectors into a new data space, called feature space so that the projected data sample vectors in this feature space can have maximum separation among $p$ classes. Let $\mathbf{w}$ denote the projection vector and the training sample vectors $\{ \mathbf{r}_{i_j} \}_{j=1}^{n_j}$ projected in this new feature space be given by $\{ \mathbf{y}_{i_j} \}_{j=1}^{n_j}$ with $\hat{\mathbf{r}} = \mathbf{w}^T \mathbf{r}_i$. The optimal weighting vector $\mathbf{w}^*$ should be the one that maximizes the following criterion Fisher's ratio or Rayleigh's quotient as follows

$$ J(\mathbf{w}) = \frac{\mathbf{w}^T \mathbf{S}_b \mathbf{w}}{\mathbf{w}^T \mathbf{S}_w \mathbf{w}} $$ (4)

where $\mathbf{S}_b$ and $\mathbf{S}_w$ are referred as between-class and within-class scatter matrices respectively and given by

$$ \mathbf{S}_b = \sum_{j=1}^p n_j (\boldsymbol{\mu}_j - \boldsymbol{\mu})(\boldsymbol{\mu}_j - \boldsymbol{\mu})^T $$ (5)

and

$$ \mathbf{S}_w = \sum_{j=1}^p \sum_{\mathbf{r} \in C_j} (\mathbf{r}_j - \boldsymbol{\mu}_j)(\mathbf{r}_j - \boldsymbol{\mu}_j)^T $$ (6)

By taking advantage of (6) and following a similar idea in [14] the RBF kernel (1) can be extended by including the within-class scatter matrix $\mathbf{S}_w$ in Fisher's ratio (4) to derive
