
### 2.1 Motivation Observations

As the frame rate highly increasing to 60 Hz, the successive two frames have a stronger temporal-spatial correlation. Therefore, the final depth information or split structure of the current CTU is highly related to the neighboring CTUs’ in the previous frame. Figure 2 shows two certain frames of the test sequence encoded using low-delay configuration in the HEVC HM8.1 reference software [10]. As shown in Fig. 2, the split structures of the CTUs in the current frame, ex. Fig. 2(a) and Fig. 2(b), are the same as or similar to the split structures of the temporally co-located CTUs of the previous frames shown in Fig. 2(a0) and Fig. 2(b0). On the other hand, there are also the same as or similar to the split structures of the spatial four neighbor CTUs in the current frame, ex. Fig. 2(c)~2(f). Thus, when encoding the current frame, the current CTU can be predicted through the nine split structure of the co-located CTU in the reference frame and the split structure of the spatial four neighboring CTUs in the current frame.

From Fig. 2, we can see that there is significant correlation in depth information among temporal-spatial neighboring CTUs. Thus when encoding the current CTU, we can predict the searching depths of the current CTU by using the depth information of temporal-spatial adjacent CTUs. Based on the above consideration, we should select the neighboring CTU candidates with high correlation as the reference CTU candidates. The neighboring CTUs are selected to predict the depth of the current CTU as shown in Fig. 3.

![](img/207b1156b3e1975e9436d1783250becc_1322_0.png)

![](img/207b1156b3e1975e9436d1783250becc_1322_1.png)

Fig. 3. Temporal-spatial neighboring CTUs of the current CTU.

![](img/207b1156b3e1975e9436d1783250becc_1323_0.png)

Fig. 4. The corresponding coordinates of temporal neighboring CTUs and probability distribution.

![](img/207b1156b3e1975e9436d1783250becc_1323_1.png)

Fig. 5. The weights of temporal-spatial correlation values are set in the proposed FCUDRD.

To speed up CTU pruning, we make use of temporal-spatial correlations to analyze region properties and skip unnecessary CTU depths. The optimal CTU depth level of a block is predicted using temporal and spatial neighboring blocks, separately. The temporal predicted depth is defined as follows:

```
Depth_{temp\_pred} = \sum_{i=0}^{N-1} \omega_i \cdot d_i \quad (1)
```

where N is the number of previous encoded CTUs equal to 9, d_i is the value of depth level and \omega_i is the weight determined based on correlations between the current CTU and its spatiotemporal neighboring CTUs as shown in Fig. 3. On the other hand, the spatial predicted depth is defined as follows:

```
Depth_{spat\_pred} = \sum_{i=0}^{N-1} \alpha_i \cdot d_i \quad (2)
```

where N is the number of previous encoded CTUs equal to 4, d_i is the value of depth level and \alpha_i is the weight determined based on correlations between the current CTU and its spatial neighboring CTUs as shown in Fig. 3. The best predicted depth range of current CTU is determined from the intersection of two predicted depth range as follows:

```
Depth_{best\_pred} = Depth_{temp\_pred} \cap Depth_{spat\_pred} \quad (3)
```

For temporal predicted depth, the nine weights are normalized to have \(\sum_{i=0}^{N-1} \omega_i = 1\). Figure 4 shows the corresponding coordinate of temporal neighboring CTUs and statistical analysis of the same maximum CTU depth under different sequences. From Fig. 4, we can observe that the probability distribution in the previously coded frame approximates the Gaussian distribution. Therefore, the nine weights are normalized by two-dimension Gaussian function as follows:

\(G(x,y) = \frac{1}{2\pi\sigma^2} e^{-\frac{x^2+y^2}{2\sigma^2}}\) (4)

In the same statistical way, we can find that the probability distribution in the spatial neighboring CTUs in the horizontal directions have higher correlation of the current CTU than the vertical directions. Figure 5 shows the weights of temporal-spatial correlation values are set in the proposed method.

### 2.2 FCUDRD Algorithm

According to the predicted value of the best CTU depth, each block is divided into five types as follows:

- (1) If \(Depth_{best\_pred} = 0\), its best CTU depth is chosen to “0”. The dynamic depth range (DR) of current CTU is classified as Type 0.
- (2) If \(0 < Depth_{best\_pred} \le 0.5\), its best CTU depth is chosen to “0”. The dynamic DR of current CTU is classified as Type 1.
- (3) If \(0.5 < Depth_{best\_pred} \le 1.5\), its best CTU depth is chosen to “1”, The dynamic DR of current CTU is classified as Type 2.
- (4) If \(1.5 < Depth_{best\_pred} \le 2.5\), its best CTU depth is chosen to “2”. The dynamic DR of current CTU is classified as Type 3.
- (5) If \(Depth_{best\_pred} > 2.5\), its best CTU depth is chosen to “3”. The dynamic DR of current CTU is classified as Type 4.

Based on the above-mentioned, the candidate depth levels that will be tested using RDO for each CTU are summarized in Table 1. Therefore, the dynamic depth level range of CTU of the current CTU can be predicted by using the correlation weight and maximum depth levels of its neighboring blocks.

Table 1. Candidate depth levels for each CTU type.

| Type | Depth_best_pred | Depth Range [Depth_min, Depth_max] |
|---|---|---|
| Type 0 | \(Depth_{best\_pred} = 0\) | [0, 0] |
| Type 1 | \(0 < Depth_{best\_pred} \le 0.5\) | [0, 1] |
| Type 2 | \(0.5 < Depth_{best\_pred} \le 1.5\) | [0, 2] |
| Type 3 | \(1.5 < Depth_{best\_pred} \le 2.5\) | [1, 3] |
| Type 4 | \(Depth_{best\_pred} > 2.5\) | [2, 3] |

| QP = 32 | RA | LD |
| :--- | :--- | :--- |
| Sequence | HM8.1 / Proposed | HM8.1 / Proposed |
| | ΔBitrate (%) | ΔPSNRY (dB) | TIR (%) | ΔBitrate (%) | ΔPSNRY (dB) | TIR (%) |
| Traffic | 1.67 | -0.12 | -42.32 | - | - | - |
| Kimono | 0.55 | -0.01 | -71.23 | 1.09 | -0.01 | -76.23 |
| ParkScene | 0.77 | -0.08 | -56.29 | 1.39 | -0.03 | -69.21 |
| Cactus | 2.47 | -0.06 | -55.36 | 1.75 | -0.02 | -56.22 |
| BasketballDrive | 2.35 | -0.04 | -66.68 | 0.98 | -0.02 | -80.00 |
| BQTerrace | -0.08 | -0.05 | -53.88 | -1.18 | -0.07 | -63.99 |
| BasketballDrill | 1.61 | -0.06 | -55.70 | 2.09 | -0.04 | -82.49 |
| BQMall | 2.12 | -0.11 | -48.77 | 4.37 | -0.06 | -52.90 |
| PartyScene | 0.64 | -0.04 | -51.34 | 0.92 | -0.01 | -46.13 |
| Average | 1.34 | -0.06 | -55.73 | 1.43 | -0.03 | -65.77 |

| QP = 32 | RA | LD |
| :--- | :--- | :--- |
| Sequence | ACDRUD / Proposed | ACDRUD / Proposed |
| | ΔBitrate (%) | ΔPSNRY (dB) | TIR (%) | ΔBitrate (%) | ΔPSNRY (dB) | TIR (%) |
| Traffic | 0.86 | -0.08 | -2.16 | - | - | - |
| Kimono | 0.13 | 0.00 | -44.79 | 0.77 | 0.01 | -17.70 |
| ParkScene | 0.07 | -0.05 | -19.42 | 0.67 | -0.01 | -13.28 |
| Cactus | 1.24 | -0.04 | -15.41 | 0.82 | -0.01 | -10.32 |
| BasketballDrive | 1.23 | -0.02 | -19.15 | 0.46 | -0.01 | -10.76 |
| BQTerrace | -0.06 | -0.04 | -1.62 | -0.96 | -0.06 | -26.07 |
| BasketballDrill | 0.72 | -0.02 | -15.03 | 0.70 | -0.01 | -6.26 |
| BQMall | 0.81 | -0.09 | -23.63 | 2.56 | -0.01 | -8.40 |
| PartyScene | 0.21 | -0.03 | -23.76 | 0.51 | 0.00 | -5.68 |
| Average | 0.58 | -0.04 | -18.33 | 0.69 | -0.01 | -12.31 |

## 3 Experimental Results

The coding performance is evaluated by the comparisons of ΔBitrate, ΔPSNRY and time improving ratio (TIR) between the HEVC test model (HM8.1) [10], ACDRUD [8] and the proposed FCUDRD method. ΔBitrate, ΔPSNRY and TIR are respectively defined as follows:

```
ΔBitrate = BitrateProposed − BitrateHM8.1 / BitrateHM8.1 × 100% (5)
ΔPSNRY = PSNRYProposed − PSNRYHM8.1 (6)
TIR = TimeProposed − TimeHM8.1 / TimeHM8.1 × 100% (7)
```

To evaluate the performance of the proposed method, we incorporated it into test model HM8.1 and implemented it using test sequences recommended by JCT-VC in different resolutions including 2560×1600 (Traffic), 1920×1080 (Kimono, ParkScene, Cactus, BasketballDrive, BQTerrace) and 832×480 (BasketballDrill, BQMall, PartyScene). For comparison, we also implemented the ACDURD algorithm in [8], Tables 2 and 3 show the performances obtained by testing the HM8.1, the ACUD RD and the proposed FCUD RD with QP=32.

As shown in the Table 2, in a high-efficiency setting with the random access (RA) and the low delay (LD) scenarios, the CTU processing time of FCUDRD method can achieve TIR about 55.73% for RA and 65.77% for LD on average, respectively, as compared to the HM8.1 with insignificant loss of rate distortion (RD) performance which includes bitrate and image quality. On the other hand, Table 3 also shows the performances between the ACUD RD and the proposed method with the same scenario. We also find that our method can further achieve an average TIR of 18.33% and 12.31% with RA and LD scenarios, respectively, as compared with the ACUD RD algorithm. It is clear that the proposed FCUDRD method indeed efficiently reduce the computational complexity in CTU module with insignificant loss of RD performance.

## 4 Conclusions

We propose a fast CU depth range decision (FCUDRD) method by exploiting the characteristics of high temporal-spatial correlation exists in nature video sequences. The simulation results show that the proposed algorithm can achieve an average TIR about 42%~71% for RA and 46%~83% for LD, respectively, when compared to HEVC (HM8.1). Compared with ACUD RD algorithm, the proposed algorithm can further achieve an average TIR about 2%~45% for RA profile and 6%~26% for LD profile. It is clear that the proposed FCUDRD algorithm can efficiently reduce the computational complexity of HEVC encoder with insignificant loss in terms of image quality and bitrate.

## Acknowledgments

This work was supported by the I-Shou University, Taiwan, R.O.C., under Contract ISU 103-01-05A.

## References

- 1. “Advanced video coding for generic audiovisual services”, ITU-T Rec. H.264 and ISO/IEC 14496 10, ITU-T and ISO/IEC, 2010.
- 2. “Joint call for proposals on video compression technology,” Kyoto, Japan, document VCEG-AM91 of ITU-T Q6/16 and N1113 of JTC1/SC29/WG11, Jan. 2010.
