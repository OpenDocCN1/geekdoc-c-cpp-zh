# 2.1 Moting Observations

As the frame rate highly increasing to 60 Hz, the successive two frames have a stronger temporal-spatial correlation. Therefore, the final depth information or split structure of the current CTU is highly related to the neighboring CTUs’ in the previous frame. Figure 2 shows two certain frames of the test sequence encoded using low-delay configuration in the HEVC HM8.1 reference software [10]. As shown in Fig. 2, the split structures of the CTUs in the current frame, ex. Fig.2(a) and Fig. 2(b), are the same as or similar to the split structures of the temporally co-located CTUs of the previous frames shown in Fig. 2(a0) and Fig. 2(b0). On the other hand, there are also the same as or similar to the split structures of the spatial four neighbor CTUs in the current frame, ex. Fig. 2(c)~2(f). Thus, when encoding the current frame, the current CTU can be predicted through the nine split structure of the co-located CTU in the reference frame and the split structure of the spatial four neighboring CTUs in the current frame.

From Fig.2, we can see that there is significant correlation in depth informationamong temporal-spatialneighboring CTUs. Thus when encoding the current CTU, we canpredict the searching depths of the current CTU by using the depth information of temporal-spatial adjacent CTUs.Based on the above consideration, we should select the neighboring CTU candidates with high correlation as the reference CTU candidates.The neighboring CTUs are selected to predict the depth of the the current CTU as shown in Fig. 3.

![](bbox=[0.283, 0.48, 0.746, 0.65])

![](bbox=[0.353, 0.66, 0.646, 0.82])

Fig.3.Temporal-spatial neighboring CTUs of the current CTU.