

## REFERENCES

- 1. Chang, C. C., The Duc Kieu, & Chou, Y. C. 使用两个隐写图像的可逆数据隐藏方案. IEEE TENCON (2007) 1-4.
- 2. Hong, W., & Chen, T. S. 基于预测和直方图移位的局部方差控制可逆数据隐藏方法. Journal of Systems and Software, Vol. 83 (2010) 2653-2663.
- 3. Lin, C. C., & Hsuai, N. I. 基于三像素块差分的无损数据隐藏方案. Pattern Recognition, Vol. 41, Issue 4 (2008) 1415-1425.
- 4. Li, X. C., Tai, W. L., & Chang, C. C. 基于差分图像直方图修改的多级可逆数据隐藏. Pattern Recognition, Vol. 41, Issue 12 (2008) 3582-3591.
- 5. Lee, C. F., & Huang, Y. L. 基于双隐写图像的可逆数据隐藏方案. Proceedings of the Third International Conference on Ubiquitous Information Management and Communication. SKKU, Suwon, Korea (2009) 336-341.
- 6. Lee, C. F., & Huang, Y. L. 基于方向组合的双隐写图像可逆数据隐藏方案. Telecommunication Systems Journal (2011) 1-11.
- 7. Ni, Z., Shi, Y. Q., Ansari, N., & Su, W. 可逆数据隐藏. Proceedings of IEEE Transactions on Circuits and Systems for Video Technology, Vol. 2 (2006) II-912-11-915.
- 8. Peng, F., Li, X., & Yang, B. 改进的基于PVO的可逆数据隐藏. Digital Signal Processing. Vol. 23 (2013) 255-265.
- 9. Tian, J. 使用差分扩展的可逆数据嵌入. IEEE Transactions on Circuits and Systems for Video Technology, Vol. 13, No. 8 (2003) 890-896.
- 10. Tsai, P., Hu, Y. C., & Yeh, H. L. 使用预测编码和直方图移位的可逆图像隐藏方案. Signal Processing, Vol. 89 (2009) 1129-1143.
- 11. Wen, J., Lei, J. Wan, Y. 通过自适应预测和预测误差直方图修改的可逆数据隐藏. International Journal of Fuzzy Systems, Vol. 14, No. 2 (2012) 244-256.
- 12. Yang, C. H., & Tsai, M. H. 通过交错预测改进基于直方图的可逆数据隐藏. IET Image Processing, Vol. 4 (2009) 223-234.
- 13. Zhang, X., & Wang, S. 利用修改方向的高效隐写嵌入. IEEE Communications Letters, Vol. 10 (2006) 781-783.
- 14. Zhao, Z., Luo, H., Lu, Z. M. & Pan, J. S. 基于多级直方图修改和序列恢复的可逆数据隐藏. AEU - International Journal of Electronics and Communications, 65 (2011) 814-826.

## 基于替换函数和小波变换的信息隐藏方案

Tzu-Chuen Lu, Sue-Chen Hsueh, Chun-Ya Tseng and Pei-Lun Chen

Department of Information Management, Chaoyang University of Technology (CYUT) Taichung, Taiwan, R.O.C.

{tclu, scshueh, s10033901, s9614601}@cyut.edu.tw

Abstract. 本文提出了一种利用整数小波变换（IWT）和替换函数的信息隐藏方法。首先，通过IWT将载体图像转换为频率系数。然后，使用运行长度编码（RLE）技术压缩秘密消息。此外，利用模函数和最低有效位（LSB）匹配将压缩结果嵌入频率系数中。当接收器接收到隐写图像时，可以通过模函数和二进制函数从隐写图像的频率系数中获得压缩结果。在实验结果中，秘密消息的嵌入容量和隐写图像的质量良好。

Keywords: 隐写术, 小波变换, 运行长度编码, 最低有效位匹配, 模函数

### 1 引言

信息隐藏旨在将重要的秘密消息嵌入到数字媒体中，例如图片、音频、文本、图像等。信息隐藏技术可分为空间域和频率域。常见的空间域技术包括Patchwork、纹理块编码、最低有效位（LSB）、矢量量化（VQ）编码等[5,6,10]。频率域技术包括离散小波变换（DWT）、离散余弦变换（DCT）、离散傅里叶变换（DFT）等。空间域技术[1,3,4,7-9,11-13]直接将秘密消息嵌入隐写媒体中。然而，它更容易被检测和破坏。因此，大多数研究将秘密消息嵌入频率系数中，以避免潜在的检测和破坏。

安全的信息隐藏技术由其特性、不可感知性、安全性、有效载荷和鲁棒性来区分。然而，不可感知性和信息有效载荷在信息隐藏中是一个两难困境。我们嵌入到媒体中的容量越大，对隐写媒体造成的损害就越大。如何在图像质量和嵌入容量之间取得平衡是信息隐藏中的一个重要研究问题。在本文中，我们提出了一种信息隐藏技术，该技术利用图像变换后的频率域系数作为嵌入目标。所提方法首先将图像转换为整数小波系数，然后利用运行长度编码（RLE）将秘密消息压缩为压缩码。接着，利用模函数和最低有效位匹配（LSB Matching）将压缩码嵌入整数小波系数中。该方法可以在图像中嵌入大量消息。尽管如此，隐写图像仍然控制在一定水平内。

### 2 相关工作

本节介绍相关技术。

#### 2.1 整数小波变换（IWT）

Haar于1910年提出了一种将空间域数据转换为频率域系数的技术。该方法已广泛应用于视频压缩。该方法首先在水平方向上处理图像，如图1所示。在图1(a)中，A、B、C和D是四个像素。每对像素的和与差的平均值分别放置在图形的左侧和右侧，如图1(b)所示。然后对水平切割的结果进行垂直处理，如图2所示。图2(a)中的W、X、Y和Z是水平操作后的四个系数。每对像素的和与差的平均值分别放置在图形的上方和下方，如图2(b)所示。这些系数可分为四个子频段LL、HL、LH和HH，其中LL是最重要的频段，如图3所示。

当图像从空间域转换为频率域时，像素的能量将集中在低频位置。这一特性非常重要，因此该变换被广泛用于图像压缩和信息隐藏。

| A | B | C | D | (A+B)/2 | (C+D)/2 | ... |
|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |

图1. 水平方向的DWT系数

| W | X | Y | Z | (W+X)/2 | (Y+Z)/2 | ... |
|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |

图2. 垂直方向的DWT系数

| LL | HL |
|---|---|
| LH | HH |

图3. 单级DWT系数

#### 2.2 运行长度编码（RLE）

RLE是一种无损媒体压缩格式。二进制图像仅由0和1组成，因此可以表示为(RC, RV)对，其中RC是数据长度，RV是数据值。

#### 2.3 模函数（MF）

Thien和Lin于2003年提出了模函数嵌入方法[7]。该方法假设秘密消息由k个不同的数字组成，即嵌入的秘密消息为m ∈ {0,1,2,...,k-1}。如果要将秘密消息m = 2嵌入到灰度像素值A = 153中。首先，通过公式(1)计算余数r。然后，使用公式(2)获得秘密消息m与余数r之间的差值d。

r = A mod k, (1)
d = m - r. (2)

在此示例中，差值为d = -1。使用公式(3)，我们可以确定像素的修改，以嵌入秘密消息，同时减少隐写像素与原始像素之间的像素差异。

d' = {
  d, if - floor((k-1)/2) <= d <= floor((k-1)/2),
  d + k, if -k + 1 <= d <= - floor((k-1)/2),
  d - k, if floor((k-1)/2) < d < k.
} (3)

在此示例中，根据公式(3)，当d = -1时，我们有d' = d + k = 4。最后，使用公式(4)获得隐写像素A' = 153 + 4 = 157。如果隐写像素大于255或小于0，为了适应灰度图像的[0, 255]范围，我们使用公式(5)修改像素以防止潜在的下溢或上溢。

A' = A + d', (4)

A' = {
  A' + d' + k, if (A + d') < 0,
  A' + d' - k, if (A + d') > 255.
} (5)

秘密消息可以通过对隐写像素取模k来轻松检索，m = A' mod k。例如，在此示例中，秘密消息为m = 157 mod 5 = 2。

