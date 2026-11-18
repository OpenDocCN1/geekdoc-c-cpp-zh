where \( b^k_{HF} \) is the k-th patch extracted from \( I_{HF} \), and \( \theta^k_{HF} \) is the sparse coefficients of \( b^k_{HF} \) for the dictionary \( D_{HF} \), and \( L \) for the sparsity or the maximum number of nonzero coefficients in \( b^k_{HF} \). As to the dictionary learning, the patches extracted from \( I_{HF} \) will be the training examples, denoted as \( y^k \), to optimize \( D_{HF} \). The dictionary learning problem is formulated as follows.

```
\(\min_{D_{HF} \in R^{m \times n}, \theta^k \in R^n} \frac{1}{P} \sum_{k=1}^{P} \left( \frac{1}{2} \| y^k - D_{HF} \theta^k \|_2^2 + \lambda \| \theta^k \|_0 \right),\) (6)
```

where \( \theta^k \) is the sparse coefficients of \( y^k \) with respect to \( D_{HF} \), and \( \lambda \) is a regularization parameter for the dictionary. After the dictionary learning, the dictionary will be tested by a HOG descriptor and then partitioned into two clusters, rain component (\( F^r_{HF} \)) and geometric component (\( F^g_{HF} \)). Finally, the non-rain image can be reconstructed by the non-rain dictionaries defined as follows:

```
\( I^{Non\_Rain} = I_{LF} + I^{O}_{HF} \) (7)
```

# ## 3 PROPOSED METHOD

In this section, the proposed method that cooperates with NMF will be described. The rain removal flowchart is showed as in Fig.1.

The rain removal procedure is to first apply the Gaussian filter to the input image, so the low frequency part of I can be produced, denoted as \( I_{LF} \). Then, the high frequency (\( I_{HF} \)) part can be obtained straightforwardly by \( I - I_{LF} \). Next, the NMF is applied to \( I_{LF} \approx WH \), which means \( I_{LF} \) is decomposed and reconstructed by NMF. This step can greatly reduce the rain streaks in the low frequency part. In order to acquire a better image quality of the low frequency part, this process repeats several iterations until the image quality cannot be further improved. In the above process, each iteration will also produce an \( I_{HF} \) image. These \( I_{HF} \) images will then cooperate with each other to find the actual edges in the image in order to remove the rain hidden in the high frequency. If the actual edges are too complex to recover, the block copy method will be applied to preserve the image quality. The following subsections will describe the proposed method in detail.