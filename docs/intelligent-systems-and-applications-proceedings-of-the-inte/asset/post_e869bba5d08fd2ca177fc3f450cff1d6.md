
## 3 Simulation Results

For this proposed compression scheme, simulation results show that we can achieve acceptable visual quality and high compression ratio simultaneously. Furthermore, due to the small size of the codebook, we are able to reduce the computational time. The source coding performance of the proposed wavelet transform image coding system presented in this study is generally a gain better PSNR values than that of a conventionally design WT system. Simulation results obtained in this study are summarized in Tables 1-3. The output peak signal-to-noise ratio (PSNR), in dB, is defined as PSNR = 10log(x'_max^2 / sigma_e^2), where x'_max is the maximum input image pixel value in one block and sigma_e^2 is the reconstruction error variance.

![](img/207b1156b3e1975e9436d1783250becc_1293_0.png)

![](img/207b1156b3e1975e9436d1783250becc_1293_1.png)

### Table 1. Fixed blocksize Segmentation before/after DWT

| Fixed Blocksize (8x8) | PSNR (dB) | Rate (bpp) | MSE |
|---|---|---|---|
| Segmentation before DWT | 32.89 | 0.3 | 33.39 |
| Segmentation after DWT | 32.1 | 0.3 | 40.51 |

![](img/207b1156b3e1975e9436d1783250becc_1294_0.png)

Fig. 4. Fixed blocksize (8x8) Segmentation before DWT (left), after DWT (right)

### Table 2. Variable blocksize Segmentation before/after DWT

| Variable Blocksize | PSNR (dB) | Rate (bpp) | MSE |
|---|---|---|---|
| Segmentation before DWT | 33.07 | 0.2997 | 32.08 |
| Segmentation after DWT | 33.07 | 0.3 | 32.1 |

![](img/207b1156b3e1975e9436d1783250becc_1295_0.png)

Fig. 5. Variable blocksize Segmentation before DWT (left), after DWT (right)

### Table 3. Coding results Compared with Ref. [6]

| Coding method | Bit Rate (bpp) | PSNR (dB) |
|---|---|---|
| Proposed scheme | 0.3 | 33.02 |
| | 0.46 | 34 |
| | 0.37 | 30.85 |
| DWT/VQ in [6] | 0.5 | 34.14 |

### Table 4. Different Coding rate Results

| Rate | 0.159 | 0.17 | 0.193 | 0.231 | 0.25 | 0.289 | 0.296 | 0.351 | 0.383 | 0.46 | 0.6 | 0.67 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PSNR | 31.26 | 31.56 | 31.88 | 32.32 | 32.52 | 32.9 | 33.02 | 33.4 | 33.5 | 34 | 34.1 | 34.4 |
| MSE | 48.67 | 45.45 | 42.42 | 38.1 | 36.4 | 33.22 | 32.42 | 29.7 | 29.1 | 26.5 | 25.35 | 23.44 |

## 4 Conclusion

In this paper, we have proposed a quadtree segmented wavelet transform/combined-with vector quantization image compression scheme. The proposed scheme may reduce the codebook training time for vector quantization while possess good compression image quality. The pre-processing a given image by quadtree segmentation is to save the processing memory requirement and to reserve the characteristics consistent within the image block. As shown from the simulation results, for 0.3bpp, the PSNR value is about 2dB better than the un-segmented wavelet transform/vector quantization scheme.

## References

- 1. C.-C. Lee, "Image Fusion Using Wavelet Transform with Quadtree Segmentation," Master Thesis in EE Department, Daeyu University, June, 2001.
- 2. J.-D. Chiu, "Image Compression by Self-Organized Kohonen Map," Master Thesis in EE Department, Daeyu University, June, 1999.
- 3. A. Gersho and R. M. Gray, "Vector Quantization and Signal Processing," Kluwer Academic Publishers, 1991.
- 4. A. Gersho, "On the Structure of Vector Quantizers," IEEE Trans. On Inform. Theory, vol. 28, no. 2, pp. 157-162, Mar. 1982.
- 5. K. Jain, "Fundamental of Digital Image Processing," Prentice-Hall, Englewood Cliffs, NJ, 1989.
- 6. M. Antonini, M. Barlaud, P. Mathieu, and I. Daubechies, "Image coding using wavelet transform," IEEE Trans. Image Process., vol. 1, no. 2, pp. 205-220, Apr. 1992.
- 7. C.-Y. Wang, S.-J. Liao, and L.-W. Chang, "Wavelet Transform Coding Using Variable Blocksize Vector Quantization with Optimal Quadtree Segmentation," TENCON 97. IEEE Region 10 Annual Conference. Speech and Image Technologies for Computing and Telecommunications", Proceedings of IEEE, volume. 2, 2-4 Dec 1997.
- 8. C.-T. Chen, "Adaptive Transform Coding via Quadtree-Based Variable Blocksize DCT," In Proc. IEEE Int. Conf. Acoust., Speech, Signal Processing, pp. 1854-1857, 1989.
- 9. G. J. Sullivan and R. L. Baker, "Efficient Quadtree Coding of Images and Video," IEEE Trans. Image Processing, vol. 3, pp. 327-331, May 1994.
- 10. N. Mohsenian and N. Nasrabadi, "Edge-Based Subband VQ Techniques for Images and Video," IEEE Transactions on Circuits and Systems for Video Technology, volume: 4, pp. 53-67, Feb 1994.
- 11. N. M. Nasrabadi and R. A. King, "Image Coding Using Vector Quantization : a Review," IEEE Trans. On Communication, vol. 36, no. 8, pp. 957-971, Aug. 1988.
- 12. J. Vaisey and A. Gersho, "Variable Block-Size Image Coding", Acoustics, Speech, and Signal Processing, IEEE International Conference on ICASSP '87., volume: 12, pp. 1051-1054 Apr 1987.
- 13. J. Vaisey and A. Gersho, "Image Compression with Variable Block Size Segmentation," Signal Processing. IEEE Transactions on, volume: 40 issue: 8, pp. 2040-2060 Aug 1992.
- 14. R. M. Gray, "Vector Quantization," IEEE Acoust., Speech, Signal Processing Magazine, Apr. 1984.
- 15. Y. Teng and D. L. Neuhoff, "A New Quadtree Predictive Image Coder," image processing 1995. Proceeding. International Conference on, vol. 2, pp. 73-76, 1995.
- 16. J. C. Wu and D. G. Daut, "Adaptive Non-Stationary DPCM Image Coding with Variable Blocksize," in the 1997 symposium on Visual Communications and Image Processing, SPIE vol. 3024, pp. 4447-458, Feb. 1997.
- 17. Rioul and M. Vetterli, "Wavelets and Signal Processing," IEEE Signal Processing Magazine, October 1991, pp. 14-35.
- 18. Y. Linde, A. Buzo and R. M. Gray, "An Algorithm for Vector Quantizer Design," IEEE Trans. on Communication, vol. COM-28, no. 1, pp. 84-95, Jan. 1980.
- 19. L. Torres and J. Huguet, "An Improvement on Codebook Search for Vector Quantization," IEEE Trans. on Communication, vol. 42, no. 2/3/4, Feb. 1994.
- 20. S. Mallat, "A Theory for Multiresolution Signal Decomposition: the Wavelet Representation," IEEE Trans. on Pattern Analysis and Machine Intelligence, vol. 11, no. 7, pp. 674-693, July 1989.
- 21. P. H. Westerink, D. E. Boekee, J. Biemond and J. W. Woods, "Subband Coding of Images Using Vector Quantization," IEEE Trans. Comm, COM-36(6), 713-719, 1988.
- 22. M. Vetterli and C. Herley, "Wavelets and Filter Banks: Theory and Design," IEEE Trans. Sig. Proc, Sep 1992, pp. 2207-2232.
- 23. Yu-Chen Hsu and Chin-Chen Chang, "Variable Rate Vector Quantization Scheme Based on Vector Quantization Sequency," IEEE Transactions on Consumer Electronics, vol. 45, No. 2, 310-317, May 1999.
- 24. C.-L. Chang, and B. Gborid, "Direction-Adaptive Discrete Wavelet Transform for Image Compression," IEEE Trans. Image Processing, vol. 16, no. 5, pp. 1289-1302, May 2007.
- 25. D. Taubman and A. Zakhor, "Orientation adaptive subband coding of images," IEEE Trans. Image Process., vol. 3, no. 4, pp. 421-437, Jul. 1994.
- 26. V. Velisavljevic, B. Beferull-Lozano, M. Vetterli, and P. L. Dragotti, "Directionlets: Anisotropic multi-directional representation with separable filtering," IEEE Trans. Image Process., vol. 15, no. 7, pp. 1916-1933, Jul. 2006.
- 27. S. Lin and E. Salari, "Image coding using wavelet transform and classified vector quantisation," IEE Proc.-Vis. Image Signal Process., Vol. 143, No. 5, pp. 285-291, October 1996

## Spatial-Temporal FAST Corner Detector for Videos

Chia-Chun Lee¹, Yun-Jung Chang¹,², Yen-Yu Lin², Chun-Rong Huang¹

¹ Department of Computer Science and Engineering,
National Chung Hsing University, Taiwan
² Research Center for Information Technology Innovation,
Academia Sinica, Taiwan
crhuang@nchu.edu.tw

Abstract. Due to the increase of large-scale videos, efficient and effective corner detectors are necessary to facilitate video processing and the underlying applications. Designing a good corner detector often faces an accuracy/efficiency trade-off problem. To address this problem, a highly efficient and effective approach named spatial-temporal FAST corner detector is proposed to detecting corners for videos. Our approach considers both spatial and temporal evidence to extract corners, each of which is an extreme when comparing it with the pixels on the surface of the spatial-temporal tube centered on it. To efficiently obtain spatial-temporal FAST corners, a two-step procedure is adopted. The FAST detector [1] is firstly used to filter out most non-corner pixels. Then, temporal consistency is checked for FAST corners to identify if these corners are spatial-temporal FAST corners. As a result, the detected corners are spatial-temporal coherent. In the experiments, seven state-of-the-art corner detectors are compared. The results show the superiority of our approach in both repeatability and efficiency.

Keywords: corner detection, spatial-temporal information, video processing;

### 1 Introduction

Invariant local descriptors, e.g., [2]-[11], have been shown their great applicability on image/video processing and analysis. They are already applied to widespread tasks, such as image matching and event recognition. The effectiveness of these descriptors relies on good corner detectors, which are expected to repeatedly detect the same salient points across images/videos.

The corner detection methods can be divided into two main categories, spatial corner detectors in images and spatial-corner detectors in videos. Spatial corner detectors are developed to locate corners from images. Harris corner detector [12], which constructs the Harris matrix composed by gradients along both x and y directions, is pro-
