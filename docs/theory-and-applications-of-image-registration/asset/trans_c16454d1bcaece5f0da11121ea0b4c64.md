

从图像中的同源点出发，确定适当的变换模型来注册图像。如何将3-D特征点检测方法扩展到4-D？请注意，4-D中的三个维度代表空间，而第四个维度代表时间。将3-D点检测器扩展到4-D需要将时间维度转换为空间。

确定4-D图像中的同源点需要开发4-D模板匹配方法，并设计4-D旋转不变描述子。

将体样条扩展到4-D看起来很简单，但加权线性和移动最小二乘法呢？哪种变换模型最适合注册4-D图像？

## 参考文献

- 1. S. Belongie, J. Malik, and J. Puzicha, 基于形状上下文的形状匹配与目标识别, *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 24(4):509–522, 2002.
- 2. K. Mikolajczyk and C. Schmid, 局部描述子性能评估, *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 27:1615–1630, 2005.
- 3. A. Goshtasby, 散乱线的曲面逼近, *Computer-Aided Design and Applications*, 4(1–4):277–286, 2007.
- 4. A. Goshtasby, 来自散乱测量的曲面重建, *Curves and Surfaces in Computer Vision and Graphics III*, Boston, MA, 247–256, 1992.
- 5. G. Borgefors, 数字图像中的距离变换, *Computer Vision, Graphics, and Image Processing*, 34:344–371, 1986.
- 6. P. E. Danielsson, 欧氏距离映射, *Computer Graphics and Image Processing*, 14:227–248, 1980.
- 7. F. Bergholm, 边缘聚焦, *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 9:726–741, 1987.
- 8. A. Goshtasby, 论边缘聚焦, *Image and Vision Computing*, 12(4):247–256, 1994.
- 9. R. T. Hummel and R. Moniot, 尺度空间中零交叉的重建, *IEEE Transactions on Acoustics, Speech, and Signal Processing*, 37(12):2111–2130, 1989.
- 10. J. M. Blackall, S. Ahmad, M. E. Miquel, J. R. McClelland, D. B. Landau, and D. J. Hawkes, 基于MRI的呼吸运动变异性测量及放射治疗规划成像策略评估, *Physics in Medicine and Biology*, 51(17):4147–4169, 2006.
- 11. P. Keal, 四维计算机断层扫描成像与治疗规划, *Seminars in Radiation Oncology*, 14(1):81–90, 2004.
- 12. K. Murphy, B. van Ginneken, J. M. Reinhardt, et al., 胸部CT注册方法评估：EMPIRE10挑战, *IEEE Transactions on Medical Imaging*, 30(11):1901–1920, 2011.
- 13. V. Boldea, G. C. Sharp, S. B. Jiang, and D. Sarrut, 基于可变形注册的4-D-CT肺运动估计：运动非线性和滞后量化, *Medical Physics*, 35(3):1008–1018, 2008.
- 14. R. I. Ionasec, I. Voigt, B. Georgescu, et al., 基于4-D心脏CT和TEE的主动脉瓣和二尖瓣患者特异性建模与量化, *IEEE Transactions on Medical Imaging*, 29(9):1636–1651, 2010.
- 15. Z. Wu, E. Rietzel, V. Boldea, D. Sarrut, and G. C. Sharp, 基于子解剖区域分割的患者肺4DCT可变形注册评估, *Medical Physics*, 35(2):775–781, 2008.
- 16. H. Zhang, A. Wahle, R. K. Johnson, T. D. Scholz, and M. Sonka, 4-D心脏MR图像分析：左心室和右心室形态与功能, *IEEE Transactions on Medical Imaging*, 29(2):350–364, 2010.

## 术语表

**affine** *仿射变换* 关联两个从很远处拍摄的平面场景图像的几何结构。*仿射变换* 保持平行性，但不保持距离和角度。

**blob** *模糊区域* 是包含极少细节的模糊图像区域。

**corner** *角点* 是两条线段相交的点。它是一个几何特征，在互相垂直方向上的梯度乘积在局部达到最大值。建筑物的角点和道路的交叉口是角点的例子。

**correlation** *相关性* 衡量两组数字序列之间的相互依赖性。当序列中对应的数字一起变化时，序列被认为高度相关。当序列表示单位向量时，相关性值介于−1和1之间。在这种情况下，相关性称为*相关系数*。

**dissimilarity** *不相似性* 表示n维空间中两点之间的距离。

**distance** 给定n维空间中的两点，它们之间的距离可以通过不同方式确定。*距离度量* 的例子包括L1范数或曼哈顿距离、L2范数或欧氏距离，以及L∞范数。

**edge** *边缘* 是图像中沿梯度方向梯度幅值在局部达到最大值的点。当图像中沿梯度方向的二阶导数强度变为0时，也会出现边缘。*边缘轮廓* 是一系列连接的边缘，表示物体的边界或将不同属性的区域相互分开。

**elastic** *弹性变换* 是一种可以表示场景两幅图像之间局部几何差异的变换。

**entropy** *熵* 衡量无法正确猜测结果的程度。在变化很小的图像中，猜测的强度正确的可能性很高，而在高度详细的图像中，猜测的强度正确的可能性很低。

**feature** *特征* 是可以测量并用数字表示的属性。例如强度、梯度、距离、圆度等。

**filter** *滤波器* 是一种图像操作，在某些像素处保留图像属性，而在其他像素处修改图像属性。例如，低通滤波器是一种操作，在变化很小的区域保留强度，在变化大的区域修改强度，从而产生比输入更平滑的输出强度。

**gradient** *梯度* 与一阶导数相同。*强度梯度* 是一阶导数强度。在二维及更高维度中，梯度成为一个向量，具有幅值和方向。

**homography** *单应性变换*，也称为2-D投影变换，显示平面场景及其图像之间的关系，或两幅平面场景图像之间的关系。*单应性变换* 保持线性。也就是说，一幅图像中的直线映射到另一幅图像中的直线。单应性不保持平行性、角度或距离。

**line** *特征线*，或简称*线*，是图像中具有位置和方向的几何特征。线的位置是线上距离原点最近的点，线的方向是线法线与x轴所成的角度。线段是由两个端点界定的线。

**mean** *均值* 与平均值相同。*均值滤波器* 是一种图像操作，用像素处的邻近像素强度的平均值替换该像素处的强度。

**median** *中值* 是中间值。给定一组从小到大排序的值，序列的中值即为序列中的中间值。*中值滤波器* 是一种图像操作，用以像素为中心的小邻域内强度的中值替换该像素处的强度。

**noise** 噪声可以是辐射噪声或几何噪声。*辐射噪声* 是传感器添加到捕获强度中的不确定性。传感器噪声通常是零均值的（即，如果在较长时间内测量像素处的强度，则像素处的平均强度将接近像素处的真实强度）。*几何噪声* 取决于图像的分辨率。场景点在投影到图像平面时从其真实位置的位移代表几何噪声。几何噪声也称为数字噪声。

