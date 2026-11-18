# Table 2. Comparison results with JQTM [2].

| Scheme | Lena EC | Lena PSNR | Lena FS(kB) | Peppers EC | Peppers PSNR | Peppers FS(kB) | Airplane EC | Airplane PSNR | Airplane FS(kB) | Baboon EC | Baboon PSNR | Baboon FS(kB) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| JQTM | 219992 | 38.92 | 80.31 | 219992 | 38.17 | 82.39 | 219992 | 39.21 | 81.63 | 219992 | 31.33 | 128.42 |
| RDH_HS(3) | 53155 | 38.39 | 83.54 | 49660 | 36.92 | 65.69 | 53877 | 39.38 | 92.37 | 18302 | 30.15 | 134.42 |
| RDH_HS(8) | 91066 | 36.67 | 97.68 | 90806 | 35.38 | 100.15 | 93046 | 37.10 | 96.53 | 47006 | 29.25 | 142.55 |
| RDH_HS(∞) | 100496 | 32.67 | 99.92 | 100496 | 32.41 | 102.43 | 100496 | 30.81 | 99.06 | 100496 | 25.97 | 131.14 |

image quality and acceptable file size compared to the JQTM scheme. The main drawback is the low capacity of the image Baboon. Note that the histogram of the image Baboon shown in Fig. 6 has a fatter shape than the other test images. Thus, the absolute values of two threshold values s and t for the image Baboon should be larger than the other test images. In particular, when |t| = |s| = ∞, the resulting scheme RDH_HS(∞) improves the low capacity of RDH_HS(8) for the image Baboon.

# 5 Conclusions

In this paper, we present a reversible data hiding scheme for JPG images generated from the modified quantization table which was previously proposed by Chang et al. [2]. To our knowledge, the proposed scheme is the first reversible data hiding scheme for this class of JPEG images. Experimental results show that our proposed scheme outperforms other reversible data hiding schemes for most test images on the embedding capacity and the stego-image quality. However, the JPG file size of our scheme is large due to using the modified quantization table proposed by Chang et al. [2].

# References

+   1. A. Almohammad, G. Ghinea, and R. M. Hierons. JPEG steganography: a performance evaluation of quantization tables. In Proceedings of IEEE International Conference on Advanced Information Networking and Applications, pages 471–478, 2009.
+   
+   2. C.-C. Chang, T.-S. Chen, and L.-Z. Chung. A steganographic method based upon JPEG and quantization table modification. Information Sciences, No.141 (1–2), pages 123–138, 2002.
+   
+   3. C.-C. Chang, C.-C. Lin, C.-S. Tseng, and W.-L. Tai. Reversible hiding in DCT-based compressed images. Information Sciences, No.177 (13), pages 2768–2786, 2007.
+   
+   4. J. Fridrich, M. Goljan, and R. Du. Invertible authentication watermark for JPEG images. In Proceedings of IEEE International Conference on Information Technology: Coding and Computing, pages 223–227, 2001.