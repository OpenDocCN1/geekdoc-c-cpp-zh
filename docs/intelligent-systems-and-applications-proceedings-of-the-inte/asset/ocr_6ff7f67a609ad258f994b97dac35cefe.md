![](bbox=[0.105, 0.082, 0.875, 0.275])

Fig. 5. (a) Time consumptions of BFM and FFM against different numbers of compared feature vectors, and (b) time reducing rate using FFM.

# Table 2. Ground truth and the estimated starting time of five tested videos of dance routine.

| Video Index | A | B | C | D | E |
|---|---|---|---|---|---|
| Video Length (sec) | 231 | 216 | 213 | 107 | 219 |
| Ground Truth (sec) | 0 | 3.47 | 8.6 | 0.43 | 3.6 |
| Estimated Results (sec) | 0 | 3.52 | 8.57 | 0.47 | 3.58 |

matching, and chronological ordering of ViSA were 32.8 seconds, 48.51 seconds, and 0.0066 second. Brute force matching spent 11010.72 seconds. Hence, FFM reduces 99.56% computing time in feature matching. The experiment results of video seriation were put on website [15].

In the third experiment, FFM was compared with BFM based on audio feature matching for 40 tested videos. The smallest and the largest time lengths of the tested videos were, respectively, 26 seconds and 231 seconds. Fig.5(a) shows the time consumptions of BFM and FFM against different numbers of compared feature vectors. Fig.5(b) shows time reducing rate using FFM compared with BFM. It is obvious that FFM reduces more than 98% computing time than BFM does.

# 5 Conclusion

The proposed fast video seriation algorithm, named ViSA, is introduced in this paper. The proposed method is capable of estimating time differences among homogenous-content videos and seriating those videos by synchronizing video time. The experiment results demonstrate that fast feature matching reduces more than 50% computing time and 98% computing time for visual feature matching and audio feature matching, respectively. Furthermore, the average error of estimated video time is smaller than 0.1 second. Our method has been implemented to music video, fireworks video, dance routine video, and wedding video, successfully.