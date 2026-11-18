cientgreater than adjacent values. After finding peaks, the number of peaks should be divided by 2 to be the number of heartbeat. Because one heartbeat include one systole and onediastole, the peaks divided by 2.In the Fig. 5, there are 3 heartbeat and 6 peaks. The heartbeat rate is defined as the following:

Heart beat rate = peaks/2×detected time(s)/ 60 (3)

![](bbox=[0.3, 0.21, 0.7, 0.4])

Fig. 5. Peak Detection.

# ## 4 Experiments

# ### 4.1 Experimental Environment

Our experiment used the computer which had Intel(R) Pentium(R) D 3.40GHz CPU and 3.5 GB RAM. The operating system is windows 7.The proposed is designed with Mathwork Matlab 2008. The Laser speckle is captured by 1394 Digital Camera.

# ### 4.2 Experimental Results

Fig. 6 shows the results with error rate comparison. In this section, we test 3 fingerprints to measure the heartbeat. As shown below, that the accuracy of proposed method can outperform the generic result. In addition, the error-rate can be significantly reduced by implementing Butterworth filtering and correlation coefficient.

| Subjects | ground truth | without 2d-Butterworth filter | Error-rate | with 2d-Butterworth filter | Error-rate |
|---|---|---|---|---|---|
| A | 94 | 88 | 6.38% | 91 | 3.19% |
| B | 60 | 50 | 16.67% | 57 | 5.00% |
| C | 88 | 81 | 7.95% | 93 | 5.68% |

Fig. 6. Experimental results