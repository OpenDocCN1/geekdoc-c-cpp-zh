
- 22. F. Luisier, T. Blu, and M. Unser, “A New SURE Approach to Image Denoising: Interscale Orthonormal Wavelet Thresholding”, IEEE Transactions on Image Processing, vol. 16, no. 3, pp. 593-606, March 2007.

- 23. O. Tumišys, R. Raišutis, “Reduction of a structural noise by application of the wavelet transform with level-dependent thresholds,” Ultrasonics Journal, Nr. 1, pp. 18-23, 2007.

- 24. Y. Ozaki, H. Sumitani, T. Tomoda and M. Tanaka, “A new system for real-time synthetic aperture ultrasonic imaging,” IEEE Transactions on Ultrasonics, Ferroelectrics, and Frequency Control, vol. 35, no. 6, pp. 828-838, Nov. 1988.

- 25. C. H. Chen, “Pattern recognition in nondestructive evaluation of materials”, in Handbook of Pattern Recognition and Computer Vision, ed. by Chen, Pau and Wang, World Scientific, 1992.

## For Multimedia Technologies

This page intentionally left blank

## Rain Removal Using Single Image based on Non-negative Matrix Factorization

Pin-Hsian Liu¹, Chih-Yang Lin²³, Chia-Hung Yeh¹⁴, Li-Wei Kang¹, Kyle Shih-Huang Lo¹, Tai-Hwei Hwang¹ and Chia-Chen Kuo⁶

¹Department of Electrical Engineering, National Sun Yat-sen University, Kaohsiung, Taiwan, [M003010144, b00310119]@student.nsysu.edu.tw, yeh@mail.ee.nsysu.edu.tw ²Dept. of Computer Science & Information Engineering, Asia University, Taichung, Taiwan, ³Dept. of Medical Research, China Medical University Hospital, China Medical University, Taichung, Taiwan, andrewlin@asia.edu.tw ⁴Dept. of Computer Science & Engineering, National Yunlin University of Science and Technology, Yunlin, Taiwan, lwkang@yuntech.edu.tw ⁵Computational Intelligence Technology Center, Industrial Technology Research Institute ⁶National Center of High-Performance Computing, under the National Applied Research Laboratories, Hsinchu, Taiwan

**Abstract.** Rain streak in an image can degrade the human vision, as well as the image’s quality. However, the rain removal of a single image is a challenging problem, because the rain is moving fast and may become torrential. In this paper, a single image rain removal process based on the non-negative matrix factorization is proposed. In the proposed method, the rain image is decomposed into a low-frequency part and a high-frequency part by a Gaussian filter. Therefore, the rain component, which is usually in the middle frequency, could be discarded in high and low frequency domains. In this paper, the non-negative matrix factorization (NMF) method is applied to deal with the rain streak in the low frequency, while in the high frequency part, the concept of Canny edge detection and block copy strategy are utilized separately to remove the rain hidden in high frequency and improve the image quality. By comparing with the state-of-the-art approaches, our proposed method does not need the extra image database to train the desirable dictionary, but still reaches similar results.

**Keywords:** rain removal, non-negative matrix factorization (NMF), Canny edge detection, connected component based rain removal.

### 1 Introduction

Removing weather effects by image processing techniques has received a great deal of attention recently [1-10] because the selfie or photographing oneself, has become very popular with a hand-held digital camera, but the rain or snow causes streak visual effects and degrades the image quality. Rain removal in a video is easier than a single image because the temporal information in a video can be effectively used to remove the rain. Hence, single image rain removal is still a big challenge. Barnum et al.[2] researched the feature of rain and found that it is mainly in the middle frequency with specific angles, so the rain interference in any image can be added or removed. Although the rain in the middle frequency with specific angles can be removed by changing the corresponding frequency coefficients, the detail part of the image will be affected and the image quality is not acceptable. In addition, it is hard to determine the accurate angles of the rain in the middle frequency, and the rain in the low and high frequency still exists.

Sparse representation is used to decompose an image into different details for achieving this purpose [11, 12]. Another research of rain removal [3] focuses on sparse representation. It uses dictionary learning to acquire the raindrop directions in images and then uses the geometric component to reconstruct the non-rain image. However, the desired results of [3] relied on an extended dictionary, which means that the database needs to collect various kinds of non-rain images to train a good quality dictionary for removing rain in images. This is a time consuming process and the image quality will depend on the collected non-rain images. Therefore, in this paper, we propose a new rain removal method based on non-negative matrix factorization (NMF) without using the extra dictionary, but it can achieve similar results. The NMF is suitable for rain removal in the low frequency part. As to the high frequency part, we apply the concepts of Canny edge detection and block copy to compensate and preserve image quality.

The following parts of this paper are organized as follows: Firstly, a brief review on NMF and sparse coding is provided in Section 2. Next, the proposed method is presented in Section 3. Then the experimental results are discussed in Section 4. Finally, conclusions are presented in Section 5.

### 2 PREVIOUS WORK

#### 2.1 Non-negative Matrix Factorization(NMF)

Unsupervised learning algorithms like principal components analysis (PCA) and vector quantization (VQ) are doing factorization to the data matrix under different constraints. The result factors can have very different representational properties that depend on the utilized constraints. Therefore, how to choose the constraints is an important issue for these methods. PCA is a statistical procedure for determining the major components in a multidimensional data set that distinguish the differences in the observations; on the contrary, vector quantization takes the advantage of a hard winner-take-all strategy that causes the same cluster data classified as several exclusive prototypes.

In NMF, the non-negativity is a useful constraint that learns a partial representation of the input data. The learned distributed nonnegative basis vectors are used for sparse combinations, which can bring about expressiveness for reconstruction.

NMF[13, 14] is a useful way to decompose valuable data. There are two different multiplicative algorithms for NMF; one is to minimize the conventional least square error, while the other is to minimize the generalized Kullback-Leibler divergence.

They differ only slightly on the multiplicative factor used in the update rules. The convergences of both algorithms can be guaranteed by the proof via the Expectation-Maximization algorithm.

NMF is a procedure to solve the optimization problem. Giving a non-negative matrix V, the goal of NMF is to find non-negative matrix factors W and H that the multiplication of WxH would approximate to the given matrix V.

```
V \approx WH
```

NMF is a powerful technique in statistical analysis of multivariate data. By giving a set of n-dimensional multivariate data vectors, which are placed into a n x m matrix V, where m is the length of the data set. Then the given matrix V is approximately divided into a matrix W with n x r elements, and a matrix H with r x m elements. The dimension r is a user defined variable that is usually chosen to be smaller than n or m, to make the factorized matrices W and H smaller than the given matrix V.

There are two of the most commonly used approximations to accomplish the factorization. The two approximation methods design the corresponding cost function of NMF, which can guarantee the convergence of the factorization. In order to produce sharper images, the Kullback-Leibler divergence version is chosen in this paper. The Kullback-Leibler divergence is defined in Eq. (2), where the lower bound 0 happens if and only if A=B.

```
D(A \| B) = \sum_{ij} (A_{ij} \log(\frac{A_{ij}}{B_{ij}}) - A_{ij} + B_{ij})
```

The cost function along with Kullback-Leibler divergence has the update rules for W and H presented as follows.

```
H_{ia} \leftarrow H_{ia} \frac{\sum_u W_{ui} V_{ua} / (WH)_{ua}}{\sum_k W_{ki}}
```

```
W_{ui} \leftarrow W_{ui} \frac{\sum_a H_{ia} V_{ua} / (WH)_{ua}}{\sum_a H_{ia}}
```

#### 2.2 Sparse Coding Image De-raining and Kang et al.'s Method [3]

Sparse coding of an image means to decompose the image into several linear combinations of multiple source components. These components are combined with their associated weights that are calculated by an optimization procedure. Then the actual components of the image can be learned. Therefore, to remove rain streaks in the image, the non-rain components in the image should be learned first to reconstruct the non-rain image.

The problem of rain removal of an image I (=I_{LF}+I_{HF}) in [3] is to decompose I into high frequency (I_{HF}) and low frequency (I_{LF}) parts. The image decomposition can be formulated as:

```
\min_{\theta_{HF} \in R^c} \| b_{HF}^k - D_{HF} - \theta_{HF} \theta_{HF}^T \|_2^2, s.t. \|\theta_{HF}\| \le L,
```
