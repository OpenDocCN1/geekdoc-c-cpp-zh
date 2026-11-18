

H_{0p}(u,v) = \frac{1}{1 + [D(u,v)/D_0]^{2n}} \\
H_{lp}(u,v) = 1 - \frac{1}{1 + [D(u,v)/D_l]^{2n}} \\
H_{bp}(u,v) = H_{0p}(u,v) * H_{lp}(u,v)

其中 n 为滤波器的阶数，D_0 和 D_l 分别为低通和高通滤波器的截止频率；D(u,v) 为到原点的距离。巴特沃斯滤波器具有“平滑”的传递函数，没有任何不连续点或明确的截止频率。

## 2.2 相关系数

Pearson 方法在计算机视觉、模式识别和图像处理中被广泛采用。在我们提出的方法中（在 3 节中详细讨论），它用于计算两个矩阵之间的差异。如公式 (2) 所示：

r = \frac{\sum_i \sum_j (K_{ij} - \bar{K})(L_{ij} - \bar{L})}{\sqrt{(\sum_i \sum_j (K_{ij} - \bar{K})^2) (\sum_i \sum_j (L_{ij} - \bar{L})^2)}}

其中 \bar{K} 为图像矩阵 K 的均值，\bar{L} 为图像矩阵 L 的均值。

## 3 拟方法

本节将描述基于激光斑点指纹的心跳测量拟方法的流程图和细节。

![](img/207b1156b3e1975e9436d1783250becc_2064_0.png)

图 2. 拟方法的工作流。

### 3.1 2D 巴特沃斯滤波器

本节所呈现的示例展示了将四阶巴特沃斯滤波器应用于指纹灰度图像的效果。结果表明，理想带通滤波器观察到的铃铛效应和模糊效应在巴特沃斯滤波器中不存在。

![](img/207b1156b3e1975e9436d1783250becc_2065_0.png)

图 3. (a) 原始激光斑点指纹和 (b) 巴特沃斯滤波后

### 3.2 2D 相关系数

在一般情况下，血管舒张与心跳同步。如果我们想用手指检测心跳，可以利用手指血液的收缩程度。通过使用激光斑点指纹视频作为输入，拟方法可以计算两幅相邻图像的相关系数。如果手指的血管舒张相似，2D 相关系数将大于不相似的情况。如图 4 所示，AB 的相关系数将大于 CD 的相关系数。通过了解相关系数，我们的方法可以测量心跳。

![](img/207b1156b3e1975e9436d1783250becc_2065_1.png)

图 4. 心跳检测案例中 2D 相关系数计算实现。

### 3.3 峰值检测

峰值检测用于检测相关系数序列中的峰值。在我们的方法中，峰值定义为相关系数值大于相邻值的点。找到峰值后，峰值数量应除以 2 以得到心跳数量。因为一次心跳包括一次收缩和一次舒张，所以峰值除以 2。如图 5 所示，有 3 次心跳和 6 个峰值。心跳速率定义如下：

Heartbeat rate = peaks/2×detected time(s)/ 60 (3)

![](img/207b1156b3e1975e9436d1783250becc_2066_0.png)

图 5. 峰值检测。

## 4 实验

### 4.1 实验环境

我们的实验使用了配备 Intel(R) Pentium(R) D 3.40GHz CPU 和 3.5 GB RAM 的计算机。操作系统是 Windows 7。拟方法使用 MathWorks MATLAB 2008 设计。激光斑点由 1394 数码相机捕获。

### 4.2 实验结果

图 6 显示了带有误差率比较的结果。在本节中，我们测试了 3 个指纹来测量心跳。如下所示，拟方法的准确率可以优于通用结果。此外，通过实现巴特沃斯滤波和相关系数，误差率可以显著降低。

| 受试者 | 真实值 | 无 2D 巴特沃斯滤波器 | 误差率 | 有 2D 巴特沃斯滤波器 | 误差率 |
|---|---|---|---|---|---|
| A | 94 | 88 | 6.38% | 91 | 3.19% |
| B | 60 | 50 | 16.67% | 57 | 5.00% |
| C | 88 | 81 | 7.95% | 93 | 5.68% |

图 6. 实验结果

## 5 结论

本文提出了一种用于人类心跳测量的激光斑点指纹识别系统。拟系统使用巴特沃斯滤波器对激光斑点图像进行预处理，以增强指纹的质量和边缘，并使用 2D 相关系数方法计算一组图像之间的关系，以预测脉搏速率。根据实验，拟系统在脉搏速率测量中实现了高精度，并能有效协助观察人类心跳。

## 致谢

该工作得到台湾中山科学技术研究院在编号 XV98K61P134P、CSIST-757-V204 和 CSIST-757-V305 下的资助，台湾科学技术部在编号 MOST102-2221-E-110-032-MY3、MOST103-2221-E-110-045-MY3 和 MOST103-3113-E-110-002 下的资助，以及国家应用研究实验室下的国家高性能计算中心在编号 103A7-03103A7100 下的资助。

## 参考文献

- 1. S. Jin, D. Kim, T. T. Nguyen, D. Kim, M. Kim and J. W. Jeon, “基于 FPGA 的高速人脸检测流水线数据路径的设计与实现,” IEEE Trans. Ind. Inf., vol. 8, no. 1, pp. 158–167, Feb. 2012.
- 2. M. López-García, R. Ramos-Lara, O. Miguel-Hurtado and E. Cánto-Navarro, “用于生物特征在线签名验证的嵌入式系统,” IEEE Trans. Inf. Forens. vol. 10, no. 1, pp. 491–501, Feb. 2014.
- 3. C. H. Yeh, H. T. Chang, H. C. Chein and C. J. Kuo, “用于分层安全系统的级联密钥设计,” Applied optics, vol. 41, no. 29, pp. 6128–6134, Oct. 2002.
- 4. J. D. R. Buchanan, R. P. Cowburn, A. Jausovec, D. Petit, P. Seem, G. Xiong, D. Atkinson, K. Fenton, D. A. Allwood and M. T. Bryan, “伪造：指纹、文档和包装,” Nature, pp. 436–475, 2005.
- 5. A. K. Jain, L. Hong, S. Pankanti and R. Bolle, “基于指纹的身份认证系统,” Proceedings of the IEEE, vol. 85, no. 9, pp. 1365–1388, Sept. 1997.
- 6. R. N. Yeh, P. Y. Sung, C. H. Yeh, W. Y. Tseng, J. W. Yeh and Y. H. Chang, “激光斑点计量学及其识别技术的发展,” in Proceedings of IEEE International Conference on Machine Learning and Cybernetics, pp. 1381–1385, 2011.
- 7. P. Prangtarote, C. Y. Lin and C. H. Yeh, “用于多媒体分发的高效联合指纹和解密,” in Proceedings of IEEE International Conference on Information, Communications and Signal Processing (ICICS), pp. 1–5, Dec. 2013.
- 8. H. T. Chang, C. C. Hsu, C. H. Yeh and D. F. Shen, “基于小波域水印嵌入的带篡改定位的图像认证,” Optics Express, vol. 48, no. 5, May 2009.
- 9. C. H. Yeh, P. Y. Sung, C. H. Kuo and R.N. Yeh, “用于真实性识别的鲁棒激光斑点识别系统,” Optics Express, vol. 20, no. 22, pp. 24382-24393, Oct. 2012.
- 10. C. Y. Lin, P. Prangtarote, C. H. Yeh and H. F. Ng, “基于边匹配矢量量化的可逆联合指纹和解密,” Signal Processing, vol. 98, pp. 52-61, May 2014.

## 磁共振成像中多光谱脑图像分割的特征选择

Jyh-Wen Chai, Jachih Fu, Chia-Hao Chen, Carol Troy, Hsian-Min Chen, Clayton Chi-Chang Chen

1 台中荣民总医院放射科，台中，台湾
2 国立云林科技大学工业工程与管理系，云林，台湾
3 大叶大学国际商务管理系 / 英语语言系，彰化，台湾
4 中国医药大学医学院，台中，台湾
5 台中荣民总医院医学研究部，台中，台湾
*fujc@yuntech.edu.tw

摘要. 提出了一种多光谱图像分割算法的特征选择方法，用于在本机坐标空间中分割脑磁共振成像（MRI），无需转换到标准坐标空间或概率图来启动分割。拟方法是一种源自多光谱遥感技术的简单基于体素的算法。拟方法需要最少的交互输入，即手动描绘三个 3x3 像素的灰质（GM）、白质（WM）和脑脊液（CSF）组织簇，以分割 3D 高分辨率多切片多光谱 MRI。在本研究中，序列浮动前向选择（SFFS）被用于选择分类和分割的输入特征向量。支持向量机（SVM）被用于按类型分类脑组织。相似度指数，表示分割结果与真值之间的重叠，被用作性能评估。真值图像从 BrainWeb 获得。对于未被 SFFS 选择的特征值，GM、WM 和 CSF 的分割性能分别为 95.4%、96.6% 和 95.7%。在 SFFS 特征选择后，GM、WM 和 CSF 的分割性能分别提高到 99.9%、99.9% 和 99.8%。统计 t 检验分析表明，SFFS 选择的输入特征图像显著提高了分割性能。本研究的输出为其他类型的 MRI 模态（如扩散张量成像（DTI）和动态造影增强 MRI（DCE-MRI））提供了基本的分割和定量工具。

关键词：磁共振成像，图像分割，特征选择

