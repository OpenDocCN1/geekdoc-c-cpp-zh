# 3.2 Experiment environment and computational complexity

Our algorithm is completed implemented in languages C/C++ with OpenCV2.3.1 library: the hardware tested is on a PC with Intel(R) Core(TM)2 Duo CPU E8300 @2.83GHz with 4.0GB RAM. The tested video sequences is obtained from the related paper work, as listed in Table 1. The Table shows our method is fast in comparison with [8-10]. For example, for sequence Road with frame resolution 960*540, [8] [9]'s method required 27 minutes to compute just one frame and [10] need 5 minutes per frame, but we only cost 59 seconds per frame.

# 4 Conclusion

We use adaptive support-weight block matching to ensure the depth estimation with good boundary of depth edges. We also use optical flow to extract the depth and propagate the depth with affine transform parameters and RANSAC algorithm. These depths are then merged by the Kalman filter to keep the depth smoothness in temporal axis. The experiments show that the proposed method could achieve visually pleasing, and temporally consistent depth estimation results with reasonable speed in comparison with other literature works

# Acknowledgements

This work is supported by the Ministry of Science and Technology (Grant number: MOST 103-2221-E-027-039) .

# References

+   1. C. Fehn, “Depth-image-based Rendering (DIBR), Compression, and Transmission for A New Approach in 3D-TV,” Proc. of the SPIE, vol. 5291, pp. 93-104, 2004
+   2. Kuk-Jin Yoon, In-So Kweon, “Adaptive Support-Weight Approach for correspond-ence Search,” IEEE Transactions on Pattern Analysis and Machine Intelligence, vol. 28, no. 4, April 2006.
+   3. A. Bruhn, J.Weickert and C. Schnorr,”Lucas/Kanade meets Horn/Schunk: combining local and global optical flow methods,”International Journal of Computer Vision (IJCV), 61(3):211–231, 2005
+   4. P. Felzenszwalb and D. Huttenlocher, “Efficient Graph-Based Image Segmentation,” Int’l J. Comput. Vision, vol. 59, no. 2, pp. 167–181, 2004.
+   5. J. Y. Bouguet, “Pyramidal Implementation of the Lucas Kanade Feature Tracker,” Intel Corporation, Microprocessor Research Labs, 2000.
+   6. S. Battiato, S. Curti, M. L. Cascio; M. Tortora, and E. Scordato, “Depth-map Generation by Image Classification,” Proc. SPIE on Three-Dimensional Image Capture and Applications, vol. 5302, 95, April 2004.