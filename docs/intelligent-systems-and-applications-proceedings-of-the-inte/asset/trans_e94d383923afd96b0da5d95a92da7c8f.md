

$(r_{i1}, r_{i2}, \ldots, r_{iN})^T$ 其中 $r_{ij}$ 表示第 $j$ 个频谱带中第 $i$ 个像素向量的像素。假设 $\{r_1, r_2, \ldots, r_N\}$ 是 MR 图像序列中所有图像像素的集合，其中 $N$ 是图像中像素的总数。令 $d$ 为 MS 病变的光谱签名。目标是设计一个由 $L$ 维向量 $w = (w_1, w_2, \ldots, w_L)^T$ 指定的有限冲激响应（FIR）线性滤波器，在约束其方向的前提下通过所需签名 $d$，同时最小化由方向与受约束方向不同的信号源向量引起的输出能量。

更具体地说，令 $y_i$ 表示由第 $i$ 个 MR 图像像素 $r_i$ 产生的设计 FIR 滤波器的输出。则 $y_i$ 可表示为
$$y_i = \sum_{l=1}^L w_l r_{il} = w^T r_i = r_i^T w$$ (1)

$\{r_1, r_2, \ldots, r_N\}$ 产生的平均滤波器输出能量由下式给出
$$\frac{1}{N} [\sum_{i=1}^N y_i^2] = \frac{1}{N} [\sum_{i=1}^N (r_i^T w) r_i^T r_i w] = w^T (\frac{1}{N} [\sum_{i=1}^N r_i r_i^T]) w = w^T R_{LxL} w$$ (2)

其中 $R_{LxL} = \frac{1}{N} [\sum_{i=1}^N r_i r_i^T]$ 是 MR 图像序列的自相关样本矩阵。因此，CEM 滤波器是求解以下线性约束优化问题的一个滤波器
$$min_w (w^T R_{LxL} w) subject to d^T w = 1$$ (3)

(3) 的解在 [9-11] 中给出，为
$$w^* = \frac{d^T R_{LxL}^{-1}}{d^T R_{LxL}^{-1} d}$$ (4)

将 (4) 给出的最优权重代入 (1) 中的 $w$，可得到 CEM 滤波器，该滤波器在图像像素向量 $r$ 上实现一个探测器 $\delta_{CEM}(r)$，并由下式给出
$$\delta_{CEM}(r) = (w^*)^T r = (\frac{d^T R_{LxL}^{-1}}{d^T R_{LxL}^{-1} d})^T r = \frac{d^T R_{LxL}^{-1} r}{d^T R_{LxL}^{-1} d}$$ (5)

CEM 方法得到的值表示图像像素中所含目标签名 $d$ 的估计丰度分数。因此，CEM 滤波器生成的图像通常是灰度图，其中每个图像像素的灰度值反映了像素中所需目标的检测丰度分数。随后基于生成的灰度图进行目标检测，并通过在单独图像中检测所需目标来进行分类。为了进行定量研究并与实地真值进行比较，我们将 CEM 生成的丰度分数图像转换为二值图像。在本研究中，使用自适应阈值作为截止丰度分数阈值，将 CEM 结果转换为二值图像。

## 2.3 Tanimoto 指数

一种称为 Tanimoto 指数 [12] 的准则被用于评估使用合成脑数据实验所得 MS 病变的定量结果。假设 X 和 Y 是两个数据集，Tanimoto 指数定义为

其中 n_X 和 n_Y 分别为集合 X 和 Y 中元素的个数，“∪” 和 “∩” 分别表示集合并集和集合交集。例如，Tanimoto 指数 = 0 表示两个数据集完全不同，而 Tanimoto 指数 = 1 表示两个数据集完全相同。

## 3 结果

CEM 方法可以清晰地从噪声水平为 0% 的合成图像中提取 MS 病变，如图 1 和 2 所示。

结果还显示，在合成脑数据中 MS 病变分类的 Tanimoto 指数较高，如表 1 所示。使用 CEM 方法，噪声水平为 0% 的合成数据中 MS 病变分类的 Tanimoto 指数为 0.877，高于文献中报道的其他结果。CEM 在各种参数设置下（如表 1 所示）在截止阈值为 0.71-0.78 时获得了最佳 Tanimoto 指数。结果还揭示了十次测量中操作者内部变异性非常低，变异系数为 3.5%。

表 1. 各种参数设置下合成 MRI 中 MS 病变定量的 Tanimoto 指数

| 强度非均匀性 | 噪声 | Tanimoto 指数 (T1-w, T2-w, PD) | 截止阈值 |
|---|---|---|---|
| 0% 强度非均匀性 | 噪声 0% | 0.877 | 0.78 |
| | 噪声 1% | 0.855 | 0.76 |
| | 噪声 3% | 0.816 | 0.73 |
| | 噪声 5% | 0.668 | 0.73 |
| 20% 强度非均匀性 | 噪声 1% | 0.865 | 0.74 |
| | 噪声 3% | 0.815 | 0.72 |
| | 噪声 5% | 0.707 | 0.71 |

![](img/207b1156b3e1975e9436d1783250becc_2080_0.png)

图 1. 带有 MS 病变的三张 MR 合成图像。

![](img/207b1156b3e1975e9436d1783250becc_2080_1.png)

图 2. (a) CEM 结果，(b) MS 病变的二值图像（阈值 = 0.78）。

## 4 结论

所提出的算法在多光谱脑 MRI 定量方面具有多项优势。首先，灰质（GM）、白质（WM）、脑脊液（CSF）和 MS 病变的同时分类允许全面研究 MS 病变负荷与基础脑疾病严重程度和状态之间的关系。其次，分类技术在原生空间中执行，无需转换到标准坐标空间或在坐标变换过程中使用平滑滤波器。这一优势将在很大程度上保留多光谱 MRI 的高空间分辨率，以准确定量 MS 病变负荷和正常脑组织。第三，分类初始化不需要概率图谱。受监督方法只需要基于操作者先验知识的一小组训练样本来启动过程，从而最大限度地减少操作者负担并获得与操作者无关的结果。第四，所提方法的计算过程简单，比其他分类工具耗时少得多。

总之，我们的实验结果揭示了 CEM 方法在合成脑 MRI 病变数据分类中具有显著的高准确性。所提方法可以有效增强脑病变的检测和分类。

## 5 参考文献

- 1. Wright, G.A.: 磁共振成像。IEEE Signal Processing Magazine. 14(1): 56-66(1997)
- 2. Garcia-Lorenzo, D., Francis, S., Narayanan, S., Arnold, D.L., Collins, D.L.: 传统磁共振成像中多发性硬化白质病变自动分割方法综述。Med Image Anal. 17(1):1-18(2013) doi: 10.1016/j.media.2012.09.004.
- 3. Polman, C.H., Reingold, S.C., Banwell, B., Clanet, M., Cohen, J.A., Filippi, M., Fujihara, K., Havrdova, E., Hutchinson, M., Kappos, L., Lublin, F.D., Montalban, X., O'Connor, P., Sandberg-Wollheim, M., Thompson, A.J., Waubant, E., Weinshenker, B., Wolinsky, J.S.: 多发性硬化症诊断标准：2010 年 McDonald 标准修订版。Annual Neurology 69: 292–302(2011)
- 4. Debette, S., Markus, H.S.: 脑磁共振成像中白质高信号的临床重要性：系统综述和荟萃分析。BMJ 341:c3666(2010) doi:10.1136/bmj.c3666
- 5. Mortazavi, D., Kouznazi, A. Z., Soltanian-Zadeh, H.: MR 图像中多发性硬化病变分类综述。Neuroradiology, 54, 299–320(2012)
- 6. Chang, C.-I.: 高光谱成像：光谱检测和分类技术。Kluwer Academic/Plenum Publishers, New York (2003)
- 7. Wang, C.M., Chen, C.C., Chung, Y.N., Yang, S.C., Chung, P.C., Yang, C.W., Chang, C.-I.: 用于分类的多光谱 MR 图像中光谱签名的检测。IEEE Trans Med Imaging, 22(1):50-61(2003)
- 8. http://www.bci.mni.mcgill.ca/brainweb，首次日期：1997 年 5 月；最后修改日期：2006 年 6 月。
- 9. Hansrani, J.C.: 高光谱图像序列中亚像素光谱签名的检测和分类。博士论文，电气工程系，马里兰大学巴尔的摩分校，巴尔的摩，马里兰州，1993。
- 10. Resmini, R.S., Kappus, M.E., Aldrich, W. S., Hansrani, J.C., Anderson, M.: 使用高光谱数字图像采集实验（HYDICE）传感器数据在内华达州 Cuprite 进行矿物制图。Int. J. Remote Sensing, 18(17): 1553–1570(1997)
- 11. Farrand, W., Harsanyi, J.C.: 通过使用受约束能量最小化技术，对爱达荷州 Coeur d’Alene 河谷矿尾矿分布进行制图。Remote Sensing of Environment, 59: 64–76(1997)
- 12. Theodoridis, S., Koutroumbas, K.: 模式识别。Academic Press (2008)

