
## Table 1. Four videos used in the experiments

| Video | # of frames | Resolution | Camera | Object |
|---|---|---|---|---|
| Jump | 116 | 320x240 | moving | Scaling |
| Dance | 186 | 320x240 | moving | Translation |
| Skiing | 78 | 320x240 | moving | Rotation |
| Crossroad | 3116 | 320x240 | stationary | Rigid |

## Table 2. Average repeatability of the state-of-the-art approaches and our approach.

| Video | Harris [12] | DOG [2] | FAST [1] | HL [13] | STIP [17] | Hessian3D [18] | FAST3D [19] | ST-FAST |
|---|---|---|---|---|---|---|---|---|
| Jump | 0.728 | 0.797 | 0.767 | 0.777 | 0.791 | 0.784 | 0.726 | **0.801** |
| Dance | 0.722 | 0.765 | 0.724 | 0.749 | 0.509 | 0.525 | 0.506 | **0.795** |
| Skiing | 0.777 | 0.763 | 0.734 | **0.800** | 0.764 | 0.753 | 0.734 | 0.798 |
| Crossroad | 0.653 | 0.709 | 0.710 | 0.665 | 0.667 | 0.679 | 0.547 | **0.713** |

## Table 3. Computation efficiency of various approaches in frames per second (FPS).

| Video | Harris [12] | DOG [2] | FAST [1] | HL [13] | STIP [17] | Hessian3D [18] | FAST3D [19] | ST-FAST |
|---|---|---|---|---|---|---|---|---|
| Jump | 54.691 | 5.802 | **81.575** | 52.299 | 0.873 | 0.849 | 64.123 | _74.790_ |
| Dance | 91.308 | 7.187 | **112.650** | 98.628 | 0.840 | 0.835 | 58.953 | _109.292_ |
| Skiing | 121.913 | 7.019 | **170.995** | 117.210 | 0.868 | 0.850 | 54.975 | _156.435_ |
| Crossroad | 4.960 | 6.803 | **67.089** | 9.111 | 0.845 | 0.930 | 46.683 | _53.291_ |

second highest repeatability on video Skiing. Fig. 1 to 4 show the detected corners of various methods on the four videos, respectively. It can be observed that the proposed ST-FAST detector can retrieve denser corners with high repeatability. In contrast, the FAST3D detector retrieves much fewer corners compared with FAST and ST-FAST, because it applies additional temporal criterion during corner detection. As a result, ST-FAST facilitates the successive tasks of video processing, such as keypoint matching and trajectory extraction. For the detailed detection results, please refer to our demo video.

The proposed method is implemented by using Microsoft Visual C++ 2010 and OpenCV 2.4.4 on a personal computer with an Intel Core i7 3.4GHz CPU and 16GB main memory. Table 3 shows the computational efficiency of various methods in terms of frames per second (FPS). In Table 3, the methods with higher FPS have better computational efficiency because they can detect corners from more video frames in a second. As we expect, the FAST is the most efficient method among all the compared approaches. Because the corner responses in both spatial and temporal domains are required in the spatial-temporal corner detection methods, such as STIP

![](img/207b1156b3e1975e9436d1783250becc_1303_0.png)

Fig. 1. The detected corners of various methods on six sample frames of video Jump, including (a) Harris [12] (b) DOG [2], (c) FAST [1], (d) HL [13], (e) STIP [17], (f) Hessian3D [18], (g) FAST3D [19], and (h) ST-FAST.

![](img/207b1156b3e1975e9436d1783250becc_1304_0.png)

Fig. 2. The detected corners of various methods on six sample frames of video Dance, including (a) Harris [12] (b) DOG [2], (c) FAST [1], (d) HL [13], (e) STIP [17], (f) Hessian3D [18], (g) FAST3D [19], and (h) ST-FAST.

![](img/207b1156b3e1975e9436d1783250becc_1305_0.png)

Fig. 3. The detected corners of various methods on six sample frames of video Skiing, including (a) Harris [12] (b) DOG [2], (c) FAST [1], (d) HL [13], (e) STIP [17], (f) Hessian3D [18], (g) FAST3D [19], and (h) ST-FAST.

![](img/207b1156b3e1975e9436d1783250becc_1306_0.png)

Fig. 4. The detected corners of various methods on six sample frames of video Crossroad, including (a) Harris [12] (b) DOG [2], (c) FAST [1], (d) HL [13], (e) STIP [17], (f) Hessian3D [18], (g) FAST3D [19], and (h) ST-FAST.

and Hessian3D, they are significantly slower than the spatial corner detection methods. Our method leverages both spatial and temporal information to yield coherent corners, and employs an efficient implementation so that it does not suffer from the problem of a high computational cost.

## 4 Conclusions

A simple, but highly efficient and effective approach is presented to detect corners in videos. Our approach leverages both the spatial and temporal evidence to extract dense corners with high spatial-temporal coherence. It adopts a two-step procedure to quickly filter out most non-corner points, and hence supports real-time detection. A comprehensive comparison has been conducted with the state-of-the-art corner detectors. The results manifest the superiority of our approach in both accuracy and efficiency. In the future, we will apply the proposed corner detector to more videos for evaluation. We will also consider different video processing tasks, and check whether better performance can be achieved with the aid of the dense and coherent corners.

## Acknowledgements

This work is supported in part by grants NSC 101-2221-E-005-086-MY3 and NSC 102-2221-E-001-025. This study is also conducted under the “Digital Convergence Key Technology and System Develop Project” of the Institute for Information Industry which is subsidized by the Ministry of Economy Affairs of the Republic of China.

## References

- 1. Rosten, E., Porter, R., Drummond, T.: Faster and better: a machine learning approach to corner detection. IEEE Trans. on Pattern Analysis and Machine Intelligence. 32(1), 105–119 (2010)
- 2. Lowe, D.: Distinctive image features from scale invariant keypoints. International Journal of Computer Vision. 60(2), 91–110 (2004)
- 3. Bay, H., Ess, A., Tuytelaars, T., Gool, L. V.: Surf: Speeded up robust features. Computer Vision and Image Understanding. 110(3), 346–359 (2008)
- 4. Huang, C.-R., Chen, C.-S., Chung, P.-C.: Contrast context histogram - an efficient discriminating local descriptor for object recognition and image matching. Pattern Recognition. 41(10), 3071–3077 (2008)
- 5. Calonder, M., Lepetit, V., Ozuysal, M., Trzcinski, T., Strecha, C., Fua, P.: BRIEF: computing a local binary descriptor very fast. IEEE Trans. on Pattern Analysis and Machine Intelligence. 34(7), 1281–1298 (2012)
- 6. Huang, G.-H., Huang, C.-R.: Binary invariant cross color descriptor using galaxy sampling. In: International Conference on Pattern Recognition, pp. 2610–2613. (2012)
- 7. Mikolajczyk, K., Schmid, C.: A performance evaluation of local descriptors. IEEE Trans. Pattern Analysis and Machine Intelligence. 27(10), 1615–1630 (2005)
- 8. Ke, Y., Sthankhar, R.: PCA-SIFT: A more distinctive representation for local image descriptors. In: IEEE Conference Computer Vision and Pattern Recognition, pp. 506–513. (2004)
- 9. Rublee, E., Rabaud, V., Konolige, K., Bradski, G.: ORB: An efficient alternative to SIFT or SURF. In: International Conference on Computer Vision, pp. 2564–2571. (2011)
- 10. Zabih, R., Woodfill, J.: Non-parametric local transforms for computing visual correspondence. In: European Conference on Computer Vision, pp. 151–158. (1994)
- 11. Sande, K.E.A., Gevers, T., Snoek, C. G. M.: Evaluating color descriptors for object and scene recognition. IEEE Trans. Pattern Analysis and Machine Intelligence, 32(9), 1582–1596 (2010)
- 12. Harris, C., Stephens, M.: A combined corner and edge detector. In: Alvey Vision Conference, pp. 147–151. (1988)
- 13. Mikolajczyk, K., Schmid, C.: Indexing based on scale invariant interest points. In: International Conference on Computer Vision, pp. 525–531. (2001)
- 14. Viola, P. A., Jones, M. J.: Rapid object detection using a boosted cascade of simple features. In: IEEE Conference on Computer Vision and Pattern Recognition, pp. 511–518. (2001)
- 15. Wang, H., Ullah, M. M., Klaser, A., Laptev, I., Schmid, C.: Evaluation of local spatio-temporal features for action recognition. In: British Conference on Machine Vision, (2009)
- 16. Gaugltiz, S., Hiller, T., Turk, M.: Evaluation of interest point detectors and feature descriptors for visual tracking. International Journal of Computer Vision, 94(3), 335–360 (2011)
- 17. Laptev, I.: On space-time interest points. International Journal of Computer Vision, 64(2–3), 107–123 (2005)
- 18. Willems, G., Tuytelaars, T., Van Gool, L.: An efficient dense and scale-invariant spatio-temporal interest point detector. In: European Conference on Computer Vision, pp. 650–663. (2008)
- 19. Koelstra, S., Patras, I.: The fast-3D spatio-temporal interest region detector. In: International Workshop on Image Analysis for Multimedia Interactive Services, pp. 242–245. (2009)
- 20. Huang, C.-R., Chung, P.-C., Yang, D.-K., Chen, H.-C., Huang, G.-J.: Maximum a posteriori probability estimation for online surveillance video synopsis. IEEE Trans. Circuits and Systems for Video Technology, 24(8), 1417–1429 (2014).
