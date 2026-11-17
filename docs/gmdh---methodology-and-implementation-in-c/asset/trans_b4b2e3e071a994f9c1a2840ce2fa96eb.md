

## 表 10.1 立铣实验的结果

| 试验编号 | 速度（米/分钟） | 进给量（毫米/转） | 切削深度（毫米） | 刀具磨损（微米） |
|---|---|---|---|---|
| 1 | 27 | 0.0188 | 0.5 | 8.0 |
| 2 | 27 | 0.0188 | 1.0 | 2.3 |
| 3 | 27 | 0.0188 | 1.5 | 2.6 |
| 4 | 27 | 0.0590 | 0.5 | 1.7 |
| 5 | 27 | 0.0590 | 1.0 | 2.45 |
| 6 | 27 | 0.0590 | 1.5 | 2.7 |
| 7 | 27 | 0.1684 | 0.5 | 1.95 |
| 8 | 27 | 0.1684 | 1.0 | 2.55 |
| 9 | 27 | 0.1684 | 1.5 | 2.85 |
| 10 | 36 | 0.0188 | 0.5 | 2.9 |
| 11 | 36 | 0.0188 | 1.0 | 3.35 |
| 12 | 36 | 0.0188 | 1.5 | 4.35 |
| 13 | 36 | 0.0590 | 0.5 | 3.105 |
| 14 | 36 | 0.0590 | 1.0 | 3.45 |
| 15 | 36 | 0.0590 | 1.5 | 4.5 |
| 16 | 36 | 0.1684 | 0.5 | 3.196 |
| 17 | 36 | 0.1684 | 1.0 | 3.95 |
| 18 | 36 | 0.1684 | 1.5 | 4.65 |
| 19 | 49 | 0.0188 | 0.5 | 4.95 |
| 20 | 49 | 0.0188 | 1.0 | 5.85 |
| 21 | 49 | 0.0188 | 1.5 | 7.7 |
| 22 | 49 | 0.0590 | 0.5 | 5.2 |
| 23 | 49 | 0.0590 | 1.0 | 6.25 |
| 24 | 49 | 0.0590 | 1.5 | 10.2 |
| 25 | 49 | 0.1684 | 0.5 | 5.45 |
| 26 | 49 | 0.1684 | 1.0 | 6.75 |
| 27 | 49 | 0.1684 | 1.5 | 19.51 |

x2，以及第二行系数：

$Y_2 = a_1 + a_2x_1 + a_3x_2 + a_4x_1^2 + a_5x_2^2 + a_6x_1x_2$

Y3 由 x3 和 y1 以及第三行系数构成：

$Y_3 = a_1 + a_2x_3 + a_3y_1 + a_4x_3^2 + a_5y_1^2 + a_6x_3y_1$

Y4 由 x1 和 y2 以及第四行系数构成：

$Y_4 = a_1 + a_2x_1 + a_3y_2 + a_4x_1^2 + a_5y_2^2 + a_6x_1y_2$

最后，我们正在寻找的多项式 Y5 由 y3 和 y4 以及第五行系数构成：

输出 = $Y_5 = a_1 + a_2y_3 + a_3y_4 + a_4y_3^2 + a_5y_4^2 + a_6y_3y_4$

![](img/2d438f11aab79acde5a004f211ec93df_296_0.png)

图 10.3 GMDH 型神经网络模型的展开结构；（a）伊斯法罕，（b）设拉子，（c）法拉比，（d）哈尔克，（e）阿巴丹，（f）阿拉克和（g）萨马耶。

## 表 10.2 石化公司的 GMDH 模型多项式方程

| 公司 | 多项式方程 |
|---|---|
| 设拉子 | Y1 = 0.1073 + 6.4957 z1 + 4.0967 z2 - 1.1740 z3 + 0.4185 z4 + 10.7362 z2 z3<br>Y2 = 798.3403 - 1.5289 z1 + 3.717632 z3 + 0.4897 z2 - 0.02278 z2^2 + 0.2282 z2 z3<br>Y3 = 0.1073 + 6.4957 z1 + 4.0967 z2 - 1.1740 z3 + 0.4135 z2^2 + 10.7362 z2 z3<br>Y4 = 0.0006 + 2.0071 Y1 - 0.8481 Y2 - 0.0027 Y3^2 - 0.0014 Y2^2 + 0.0040 Y3 Y2<br>Y5 = -2.2330 + 0.1003 Y3 + 98.3436 z2 + 0.0012 Y3^2 - 3.1300 z2^2 - 0.1226 Y3 z2<br>值 = -89.7228 - 1.0128 Y4 + 2.2259 Y5 - 0.0046 Y2^2 - 0.0065 Y3^2 + 0.0111 Y1 Y5 |
| 伊斯法罕 | Y1 = -134.7807 + 27.2696 z1 - 1548.2494 z2 - 0.0026 z1^2 + 53.2196 z2^2 - 0.5187 z1 z2<br>Y2 = -66.57 - 630.6858 z1 + 19.7359 z2 + 22.7433 z1^2 - 0.0014 z2^2 + 0.4537 z1 z2<br>Y3 = -0.000003 + 0.6922 Y1 + 1.7129 z4 + 0.000007 Y1^2 + 0.0001 z4^2 - 0.00006 Y1 z4<br>Y4 = 0.00008 + 0.0004 z3 + 0.8542 Y2 + 0.0004 z2^2 - 0.000005 Y2^2 + 0.0290 z2 Y2<br>值 = 0.00001 + 1.5189 Y3 - 0.4930 Y4 + 0.000008 Y3^2 + 0.00005 Y4^2 - 0.00006 Y3 Y4 |
| 法拉比 | Y1 = -68.3041 - 641.5866 z1 + 23.1970 z2 + 22.2012 z1^2 - 0.0034 z2^2 - 0.5165 z1 z2<br>Y2 = 25.0309 + 123.1376 z2 + 30.4524 z4 + 14.7334 z2^2 - 0.0012 z4^2 - 0.5544 z2 z4<br>Y3 = 0.0001 + 0.6813 Y1 + 0.7147 Y2 + 0.000003 Y1^2 - 0.0007 Y2^2 - 0.0001 Y1 Y2<br>值 = -1.0988 + 1.1949 Y3 - 15.6237 z4 - 0.00009 Y3^2 - 147.4012 z2^2 + 0.2267 Y3 z3 |
| 阿拉克 | Y1 = -0.0119 - 9.3280 z1 + 11.3407 z4 + 0.0121 z1^2 + 0.0022 z4^2 - 0.0107 z1 z4<br>Y2 = -184.18243 - 1089.5347 z4 - 5.1400 z2 - 105.3306 z4^2 + 0.000003 z2^2 + 0.0001 z4 z2<br>Y3 = 17.2712 + 4.7087 z1 + 331.2762 z2 + 0.0047 z1^2 + 1.1394 z2^2 - 0.5430 z1 z2<br>Y4 = 6.4663 + 138.2428 z1 + 7.6589 z2 + 8.9832 z1^2 + 0.0032 z2^2 - 0.6169 z1 z2<br>Y5 = 0.00005 - 0.00612 Y1 + 1.0051 Y2 + 0.00002 Y1^2 - 0.000005 Y2^2 - 0.00002 Y1 Y2<br>Y6 = -0.0016 - 4.9120 Y3 + 5.8479 Y4 + 0.0008 Y3^2 + 0.0001 Y4^2 - 0.0000 Y3 Y4<br>值 = 0.0002 + 1.1486 Y5 - 0.4897 Y6 + 0.00008 Y5^2 + 0.0001 Y6^2 - 0.0002 Y5 Y6 |
| 哈尔克 | Y1 = 1.8217 - 122.3323 z3 + 122.9404 z2 - 0.2778 z3^2 - 0.2789 z2^2 + 0.5567 z3 z2<br>Y2 = 0.0043 + 2.8490 z4 + 142.5122 z2 - 0.00002 z4^2 - 0.0027 z2^2<br>Y3 = 0.0957 - 0.1938 Y1 + 2.9876 z2 + 0.000005 Y1^2 - 53.7941 z2^2 - 0.0028 Y1 z2<br>Y4 = -0.0002 - 0.0137 z2 + 1.4763 Y2 - 0.5366 z2^2 - 0.0001 Y2^2 - 0.0167 z2 Y2<br>值 = 0.0001 - 0.8514 Y3 + 1.3565 Y4 - 0.00001 Y3^2 - 0.0001 Y4^2 + 0.0001 Y3 Y4 |
| 萨马耶 | Y1 = -3874.9378 + 30.6341 z1 + 4.5220 z4 - 0.0449 z1^2 + 0.0039 z4^2 - 0.0010 z1 z4<br>Y2 = -801.5454 + 223.7983 z2 + 3.2927 z4 + 6.6109 z2^2 - 0.0053 z4^2 - 0.3271 z2 z4<br>Y3 = -3349.1296 + 429.6301 z2 + 12.4168 z4 + 3.7547 z2^2 - 0.0142 z4^2 + 0.0021 z2 z4<br>Y4 = -21.5325 + 4.3674 Y1 - 308.2390 z2 - 0.0005 Y1^2 + 15.7149 z2^2 - 0.1532 Y1 z2<br>Y5 = -0.0002 + 1.2659 Y2 - 0.2874 Y3 + 0.0005 Y2^2 - 0.0007 Y3^2 - 0.0012 Y2 Y3<br>值 = 0.0006 - 0.3223 Y4 + 1.2797 Y5 + 0.0002 Y4^2 - 0.0002 Y5^2 - 0.0001 Y4 Y5 |
| 阿巴丹 | Y1 = 16.3105 + 663.3962 z2 - 3.0005 z4 - 43.7022 z2^2 + 0.0013 z4^2 + 0.1972 z2 z4<br>Y2 = 4.3618 + 1215.5348 z2 + 176.0822 z4 - 10.6186 z2^2 - 0.0002 z4^2 - 1.1669 z2 z4<br>Y3 = 4870.5965 + 284.3232 z2 + 1.0028 z4 - 0.00003 Y2^2 - 0.0002 z2^2 - 0.4929 z2 z4<br>Y4 = 13.6406 + 0.3340 Y1 + 585.8047 z2 - 0.00052 Y1^2 - 0.6374 Y2^2 + 0.3029 Y1 z2<br>Y5 = 0.0001 + 0.6750 Y1 + 0.3700 Y2 - 0.000009 Y1^2 - 0.00005 Y2^2 + 0.00003 Y1 Y2<br>Y6 = 0.0001 - 0.4506 Y3 + 1.2645 Y4 + 0.00001 Y3^2 - 0.00004 Y4^2 + 0.00005 Y3 Y4<br>值 = 0.0003 + 1.0106 Y5 - 0.0058 Y6 + 0.00008 Y5^2 + 0.0001 Y6^2 - 0.0002 Y5 Y6 |

## 表 10.3 用于股价预测的 GMDH 型神经网络模型的统计量与信息

| 公司 | 数据集 | R² | RMSE | MAD |
|---|---|---|---|---|
| 设拉子 | 训练 | 0.99 | 110 | 71 |
| 设拉子 | 测试 | 0.99 | 52 | 43 |
| 哈尔克 | 训练 | 0.98 | 1069 | 1316 |
| 哈尔克 | 测试 | 0.99 | 1069 | 863 |
| 阿巴丹 | 训练 | 0.99 | 876 | 663 |
| 阿巴丹 | 测试 | 0.98 | 1667 | 1235 |
| 法拉比 | 训练 | 0.99 | 1338 | 979 |
| 法拉比 | 测试 | 0.99 | 1176 | 940 |
| 阿拉克 | 训练 | 0.98 | 1135 | 937 |
| 阿拉克 | 测试 | 0.99 | 888 | 664 |
| 萨马耶 | 训练 | 0.98 | 530 | 427 |
| 萨马耶 | 测试 | 0.99 | 531 | 495 |
| 伊斯法罕 | 训练 | 0.98 | 3082 | 1958 |
| 伊斯法罕 | 测试 | 0.99 | 1460 | 1158 |

Fallahi 等人（2011）[10] 使用 GMDH 方法对伊朗水泥行业的股价预测采用了类似的指标。

## 10.6 小结

在本章中，我们介绍了 GMDH-GA 混合系统，该系统已成功地用于设计 GMDH 型神经网络的系数以及连接配置，这些网络用于对各种复杂模型进行建模和预测。通过这种方式，我们提出了一种特定的编码方案，用于对 GMDH 型神经网络进行遗传设计。网络拓扑的这种通用性使得在隐藏层和/或神经元数量及其连接配置方面能够提供接近最优的网络，从而可以获得过程因变量的多项式表达式。本章报告的建模结果证实，GMDH-GA 混合系统对于解决实际中遇到的现实问题既高效又有效。

可进一步研究的方向包括针对输入工艺参数响应的基于多目标 Pareto 的优化过程。

## 参考文献

- [1] Nariman-Zadeh, N., Darvizeh, A. and Ahmad-Zadeh, G.R. (2003). Hybrid genetic design of GMDH-type Neural Networks using singular value decomposition for modelling and prediction of the explosive cutting process, *Proceedings of the I MECH E Part B Journal of Engineering Manufacturing*, **217**, pp. 779–790.
- [2] Nariman-zadeh, N., Darvizeh, A., Jamali, A. and Moeini, A. (2005). Evolutionary design of generalized polynomial neural networks for modelling and prediction of explosive forming process, *Journal of Material Processing and Technology*, **164-165**, pp. 1561–1571.
- [3] Vasechkina, E.F. and Yarin, V.D. (2001). Evolving polynomial neural network by means of genetic algorithm: Some application examples, *Complexity International*, **9**, pp. 1–13.
- [4] Ivakhnenko, A.G. (1966). Polynomial theory of complex systems, *IEEE Transactions on Systems, SMC-1*, **4**, pp. 364–378.
- [5] Nariman-Zadeh, N. and Jamali, A. (2006). Pareto genetic design of GMDH-type neural networks for nonlinear systems’, in Drehcil, J. and Koutnik, J. (eds.), *Proceedings of the International Workshop on Inductive Modelling*, Czech Technical University, Prague, Czech Republic, pp. 96–103.
- [6] Nariman-Zadeh, N. and Jamali, A. (2009). ‘Hybrid Genetic and GMDH Systems”, in, Onwubolu, G.C. (ed.), *Hybrid Self-Organizing Modeling Systems*, Springer, Berlin, pp. 99–138.
- [7] Onwubolu, G.C. (2007). Design of hybrid differential evolution and group method of data handling for inductive modelling, *Proceedings of International Workshop on Inductive Modelling*, Prague, Czech, pp. 87–95.
- [8] Onwubolu, G.C. (2008). Design of hybrid differential evolution and group method of data handling for inductive modelling and prediction, *Information Sciences*, **178**, pp. 3616–3634.
- [9] Shaverdi, M., Fallahi, S. and Bashiri, V. (2012). Prediction of stock price of Iranian petrochemical industry using GMDH-type neural network and genetic algorithm, *Applied Mathematical Sciences*, **6**, pp. 319–332.
- [10] Fallahi, S., Shaverdi, M. and Bashiri, V. (2011). Applying GMDH-type neural network and genetic algorithm for stock price prediction of Iranian cement sector, *Applications and Applied Mathematics (AAM): An International Journal*, **6**, Issue 12, pp. 572–591.

