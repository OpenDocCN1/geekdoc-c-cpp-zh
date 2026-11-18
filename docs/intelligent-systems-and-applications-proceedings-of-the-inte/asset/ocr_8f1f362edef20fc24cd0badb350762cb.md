![](bbox=[0.25, 0.08, 0.75, 0.16])

Fig. 4. The block diagram of the JPEG decompression procedure.

\( f(x, y) = \frac{1}{4} \left[ \sum_{u=0}^{7} \sum_{v=0}^{7} C(u)C(v)F(u, v) \cos \frac{(2x+1)u\pi}{16} \cos \frac{(2y+1)v\pi}{16} \right] \) (2)

where: \( C(u) = \begin{cases} \frac{1}{\sqrt{2}} & \text{u=0} \\ 1 & \text{otherwise} \end{cases} \)

# 2.2 Modified Quantization Table of the JQTM Scheme [2]

As we mentioned in the previous subsection, the quantization table can be modified according the user's preference. In order to obtain high stego-image quality, Chang et al. considered the modified quantization table shown in Fig. 5. In this

| 16 | 11 | 10 | 16 | 1 | 1 | 1 | 1 |
|---|---|---|---|---|---|---|---|
| 12 | 12 | 14 | 1 | 1 | 1 | 1 | 15 |
| 14 | 13 | 1 | 1 | 1 | 1 | 69 | 56 |
| 14 | 1 | 1 | 1 | 1 | 87 | 80 | 62 |
| 1 | 1 | 1 | 1 | 68 | 109 | 108 | 77 |
| 1 | 1 | 1 | 64 | 81 | 104 | 113 | 92 |
| 1 | 1 | 78 | 87 | 103 | 113 | 120 | 101 |
| 1 | 92 | 95 | 98 | 112 | 100 | 103 | 99 |

Fig. 5. The modified quantization table used in [2].

quantization table, all middle-frequent entries are set as 1. In this paper, we consider JPEG images obtained from the modified quantization table. As discussed above, such JPEG images from the modified quantization table have high image quality (their psnr values are at least 35dB) and acceptable file size (their compression ratios are at most 40%).