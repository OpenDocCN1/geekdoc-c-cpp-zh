

## 表 1. 实验中使用的四个视频

| 视频 | 帧数 | 分辨率 | 摄像机 | 物体 |
|---|---|---|---|---|
| Jump | 116 | 320x240 | 移动 | 缩放 |
| Dance | 186 | 320x240 | 移动 | 平移 |
| Skiing | 78 | 320x240 | 移动 | 旋转 |
| Crossroad | 3116 | 320x240 | 静止 | 刚性 |

## 表 2. 最先进方法与我们方法的平均可重复性

| 视频 | Harris [12] | DOG [2] | FAST [1] | HL [13] | STIP [17] | Hessian3D [18] | FAST3D [19] | ST-FAST |
|---|---|---|---|---|---|---|---|---|
| Jump | 0.728 | 0.797 | 0.767 | 0.777 | 0.791 | 0.784 | 0.726 | **0.801** |
| Dance | 0.722 | 0.765 | 0.724 | 0.749 | 0.509 | 0.525 | 0.506 | **0.795** |
| Skiing | 0.777 | 0.763 | 0.734 | **0.800** | 0.764 | 0.753 | 0.734 | 0.798 |
| Crossroad | 0.653 | 0.709 | 0.710 | 0.665 | 0.667 | 0.679 | 0.547 | **0.713** |

## 表 3. 各种方法的计算效率（每秒帧数，FPS）

| 视频 | Harris [12] | DOG [2] | FAST [1] | HL [13] | STIP [17] | Hessian3D [18] | FAST3D [19] | ST-FAST |
|---|---|---|---|---|---|---|---|---|
| Jump | 54.691 | 5.802 | **81.575** | 52.299 | 0.873 | 0.849 | 64.123 | _74.790_ |
| Dance | 91.308 | 7.187 | **112.650** | 98.628 | 0.840 | 0.835 | 58.953 | _109.292_ |
| Skiing | 121.913 | 7.019 | **170.995** | 117.210 | 0.868 | 0.850 | 54.975 | _156.435_ |
| Crossroad | 4.960 | 6.803 | **67.089** | 9.111 | 0.845 | 0.930 | 46.683 | _53.291_ |

在视频Skiing上获得第二高的可重复性。图1至4分别展示了四个视频上各种方法检测到的角点。可以观察到，所提出的ST-FAST检测器可以以高可重复性检索更密集的角点。相比之下，与FAST和ST-FAST相比，FAST3D检测器检索到的角点少得多，因为它在角点检测过程中应用了额外的时间域准则。因此，ST-FAST有助于后续的视频处理任务，如关键点匹配和轨迹提取。有关详细检测结果，请参阅我们的演示视频。

所提方法在个人计算机上使用Microsoft Visual C++ 2010和OpenCV 2.4.4实现，该计算机配备Intel Core i7 3.4GHz CPU和16GB主内存。表3展示了各种方法的计算效率，以每秒帧数（FPS）为单位。在表3中，FPS更高的方法具有更好的计算效率，因为它们每秒可以从更多视频帧中检测角点。如我们所期望，FAST是所有比较方法中效率最高的方法。因为在时空角点检测方法中，如STIP

![](img/207b1156b3e1975e9436d1783250becc_1303_0.png)

图1. 视频Jump六个示例帧上各种方法检测到的角点，包括(a) Harris [12] (b) DOG [2] (c) FAST [1] (d) HL [13] (e) STIP [17] (f) Hessian3D [18] (g) FAST3D [19] 和 (h) ST-FAST。

![](img/207b1156b3e1975e9436d1783250becc_1304_0.png)

图2. 视频Dance六个示例帧上各种方法检测到的角点，包括(a) Harris [12] (b) DOG [2] (c) FAST [1] (d) HL [13] (e) STIP [17] (f) Hessian3D [18] (g) FAST3D [19] 和 (h) ST-FAST。

![](img/207b1156b3e1975e9436d1783250becc_1305_0.png)

图3. 视频Skiing六个示例帧上各种方法检测到的角点，包括(a) Harris [12] (b) DOG [2] (c) FAST [1] (d) HL [13] (e) STIP [17] (f) Hessian3D [18] (g) FAST3D [19] 和 (h) ST-FAST。

![](img/207b1156b3e1975e9436d1783250becc_1306_0.png)

图4. 视频Crossroad六个示例帧上各种方法检测到的角点，包括(a) Harris [12] (b) DOG [2] (c) FAST [1] (d) HL [13] (e) STIP [17] (f) Hessian3D [18] (g) FAST3D [19] 和 (h) ST-FAST。

和Hessian3D，它们比空间角点检测方法慢得多。我们的方法同时利用空间和时间信息以产生连贯的角点，并采用高效实现，因此不受高计算成本问题的困扰。

## 4 结论

提出了一种简单但高效且有效的视频角点检测方法。我们的方法同时利用空间和时间证据，提取具有高时空连贯性的密集角点。它采用两步流程快速滤除大部分非角点，从而支持实时检测。已与最先进的角点检测器进行了全面比较。结果表明，我们的方法在准确性和效率方面都具有优越性。未来，我们将把所提角点检测器应用于更多视频进行评估。我们还将考虑不同的视频处理任务，并检查在密集且连贯角点的辅助下是否能获得更好的性能。

## 致谢

该工作部分得到NSC 101-2221-E-005-086-MY3和NSC 102-2221-E-001-025资助。该研究还在中华民国经济部补助的资讯工业策进会“数字融合关键技术与系统开发计划”下进行。

## 参考文献

- 1. Rosten, E., Porter, R., Drummond, T.: 更快更好：一种基于机器学习的角点检测方法. IEEE Trans. on Pattern Analysis and Machine Intelligence. 32(1), 105–119 (2010)
- 2. Lowe, D.: 基于尺度不变关键点的独特图像特征. International Journal of Computer Vision. 60(2), 91–110 (2004)
- 3. Bay, H., Ess, A., Tuytelaars, T., Gool, L. V.: SURF：加速稳健特征. Computer Vision and Image Understanding. 110(3), 346–359 (2008)
- 4. Huang, C.-R., Chen, C.-S., Chung, P.-C.: 对比上下文直方图 - 一种用于物体识别和图像匹配的高效判别性局部描述子. Pattern Recognition. 41(10), 3071–3077 (2008)
- 5. Calonder, M., Lepetit, V., Ozuysal, M., Trzcinski, T., Strecha, C., Fua, P.: BRIEF：极速计算局部二进制描述子. IEEE Trans. on Pattern Analysis and Machine Intelligence. 34(7), 1281–1298 (2012)
- 6. Huang, G.-H., Huang, C.-R.: 使用星系采样的二进制不变交叉颜色描述子. In: International Conference on Pattern Recognition, pp. 2610–2613. (2012)
- 7. Mikolajczyk, K., Schmid, C.: 局部描述子性能评估. IEEE Trans. Pattern Analysis and Machine Intelligence. 27(10), 1615–1630 (2005)
- 8. Ke, Y., Sthankhar, R.: PCA-SIFT：一种更具区分度的局部图像描述子表示. In: IEEE Conference Computer Vision and Pattern Recognition, pp. 506–513. (2004)
- 9. Rublee, E., Rabaud, V., Konolige, K., Bradski, G.: ORB：SIFT或SURF的高效替代方案. In: International Conference on Computer Vision, pp. 2564–2571. (2011)
- 10. Zabih, R., Woodfill, J.: 用于计算视觉对应的非参数局部变换. In: European Conference on Computer Vision, pp. 151–158. (1994)
- 11. Sande, K.E.A., Gevers, T., Snoek, C. G. M.: 用于物体和场景识别的颜色描述子评估. IEEE Trans. Pattern Analysis and Machine Intelligence, 32(9), 1582–1596 (2010)
- 12. Harris, C., Stephens, M.: 一种组合角点和边缘检测器. In: Alvey Vision Conference, pp. 147–151. (1988)
- 13. Mikolajczyk, K., Schmid, C.: 基于尺度不变兴趣点的索引. In: International Conference on Computer Vision, pp. 525–531. (2001)
- 14. Viola, P. A., Jones, M. J.: 使用增强级联简单特征的快速物体检测. In: IEEE Conference on Computer Vision and Pattern Recognition, pp. 511–518. (2001)
- 15. Wang, H., Ullah, M. M., Klaser, A., Laptev, I., Schmid, C.: 用于动作识别的局部时空特征评估. In: British Conference on Machine Vision, (2009)
- 16. Gaugltiz, S., Hiller, T., Turk, M.: 用于视觉跟踪的兴趣点检测器和特征描述子评估. International Journal of Computer Vision, 94(3), 335–360 (2011)
- 17. Laptev, I.: 关于时空兴趣点. International Journal of Computer Vision, 64(2–3), 107–123 (2005)
- 18. Willems, G., Tuytelaars, T., Van Gool, L.: 一种高效的密集且尺度不变的时空兴趣点检测器. In: European Conference on Computer Vision, pp. 650–663. (2008)
- 19. Koelstra, S., Patras, I.: 快速3D时空兴趣区域检测器. In: International Workshop on Image Analysis for Multimedia Interactive Services, pp. 242–245. (2009)
- 20. Huang, C.-R., Chung, P.-C., Yang, D.-K., Chen, H.-C., Huang, G.-J.: 用于在线监控视频概述的最大后验概率估计. IEEE Trans. Circuits and Systems for Video Technology, 24(8), 1417–1429 (2014).

