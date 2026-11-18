# Table 1. Four videos used in the experiments

| Video | # of frames | Resolution | Camera | Object |
|---|---|---|---|---|
| Jump | 116 | 320x240 | moving | Scaling |
| Dance | 186 | 320x240 | moving | Translation |
| Skiing | 78 | 320x240 | moving | Rotation |
| Crossroad | 3116 | 320x240 | stationary | Rigid |

# Table 2. Average repeatability of the state-of-the-art approaches and our approach.

| Video | Harris [12] | DOG [2] | FAST [1] | HL [13] | STIP [17] | Hessian3D [18] | FAST3D [19] | ST-FAST |
|---|---|---|---|---|---|---|---|---|
| Jump | 0.728 | 0.797 | 0.767 | 0.777 | 0.791 | 0.784 | 0.726 | **0.801** |
| Dance | 0.722 | 0.765 | 0.724 | 0.749 | 0.509 | 0.525 | 0.506 | **0.795** |
| Skiing | 0.777 | 0.763 | 0.734 | **0.800** | 0.764 | 0.753 | 0.734 | 0.798 |
| Crossroad | 0.653 | 0.709 | 0.710 | 0.665 | 0.667 | 0.679 | 0.547 | **0.713** |

# Table 3. Computation efficiency of various approaches in frames per second (FPS).

| Video | Harris [12] | DOG [2] | FAST [1] | HL [13] | STIP [17] | Hessian3D [18] | FAST3D [19] | ST-FAST |
|---|---|---|---|---|---|---|---|---|
| Jump | 54.691 | 5.802 | **81.575** | 52.299 | 0.873 | 0.849 | 64.123 | _74.790_ |
| Dance | 91.308 | 7.187 | **112.650** | 98.628 | 0.840 | 0.835 | 58.953 | _109.292_ |
| Skiing | 121.913 | 7.019 | **170.995** | 117.210 | 0.868 | 0.850 | 54.975 | _156.435_ |
| Crossroad | 4.960 | 6.803 | **67.089** | 9.111 | 0.845 | 0.930 | 46.683 | _53.291_ |

second highest repeatability on video Skiing. Fig. 1 to 4 show the detected corners of various methods on the four videos, respectively. It can be observed that the proposed ST-FAST detector can retrieve denser corners with high repeatability. In contrast, the FAST3D detector retrieves much fewer corners compared with FAST and ST-FAST, because it applies additional temporal criterion during corner detection. As a result, ST-FAST facilitates the successive tasks of video processing, such as keypoint matching and trajectory extraction. For the detailed detection results, please refer to our demo video.

The proposed method is implemented by using Microsoft Visual C++ 2010 and OpenCV 2.4.4 on a personal computer with an Intel Core i7 3.4GHz CPU and 16GB main memory. Table 3 shows the computational efficiency of various methods in terms of frames per second (FPS). In Table 3, the methods with higher FPS have better computational efficiency because they can detect corners from more video frames in a second. As we expect, the FAST is the most efficient method among all the compared approaches. Because the corner responses in both spatial and temporal domains are required in the spatial-temporal corner detection methods, such as STIP