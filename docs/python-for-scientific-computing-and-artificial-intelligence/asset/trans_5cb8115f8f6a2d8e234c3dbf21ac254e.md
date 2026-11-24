

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_109_0.png)

图 6.5 易感-感染-康复（SIR）流行病模型（6.5）的时间序列解。

## 6.4 单纤维肌肉中的滞后

2017 年，Ramos 等人[4]在伸长、保持和缩短条件下研究了小鼠单纤维肌肉。结果表明，系统中存在滞后现象。

**定义 6.4.1.** 滞后是系统状态对其历史的依赖。

**示例 6.4.1.** 复现论文[4]中的结果，以获取该论文中的图 20。

**解.** 用于创建肌肉长度分数随时间变化的数据的程序如下所示，参见图 6.6。该程序还求解 Hill 的常微分方程，得到图 6.7。

```python
# Program_6f.py: Hysteresis in Single Fiber Muscle.
# Create data for muscle model.
import numpy as np
import matplotlib.pyplot as plt
Length, a, b = 1200, 380*0.098, 0.325
F0 = a / 0.257     # Initial force.
vm, alpha, LSE0, k = F0*b/a, F0/0.1, 0.3, a/25

t = [0+0.01*i for i in range(1201)]   # Time.
A = [1.001+0.001*i for i in range(100)]
B = [1.099-0.001*i for i in range(100)]
C = np.ones(100).tolist()
D = [0.999-0.001*i for i in range(100)]
E = [0.901+0.001*i for i in range(100)]
F = np.ones(100).tolist()
G = [1.001+0.001*i for i in range(100)]
H = [1.099-0.001*i for i in range(100)]
HH = np.ones(100).tolist()
J = [0.999-0.001*i for i in range(100)]
K = [0.901+0.001*i for i in range(100)]
KK = np.ones(100).tolist()
L = A+B+C+D+E+F+G+H+HH+J+K+KK
plt.figure()
plt.plot(L)
plt.xlabel("Time (s)", fontsize=12)
plt.ylabel("Fraction of Muscle Length (L)", fontsize=12)
plt.tick_params(labelsize=12)
plt.show()
# Solve Hill's ODEs.
LSE = np.zeros(1200).tolist()   # Length series element.
LCE = np.zeros(1200).tolist()   # Length contractile element.
F = np.zeros(1201).tolist()
for i in range(1200):   # Hill's ODEs.
    LSE[i] = 0.3 + F[i]/alpha
    LCE[i] = L[i] - LSE[i]
    dt = t[i+1] - t[i]
    dL = L[i+1] - L[i]
    dF = alpha*((dL/dt)+b*((F0-F[i])/(a+F[i])))*dt
    F[i+1] = F[i] + dF
F = np.array(F)
FF = (F0/100)*np.random.randn(1201)
F = F + FF
F = F.tolist()
plt.figure()
plt.plot(L,F)
plt.xlabel("Fraction of Muscle Length", fontsize=12)
plt.ylabel("Force ($N/mm^2$)", fontsize=12)
plt.tick_params(labelsize=12)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_110_0.png)

图 6.6 使用 Python 生成的数据。时间对肌肉长度分数 (L)。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_110_1.png)

图 6.7 肌肉长度分数对力的图。解曲线显示出滞后现象。

图 6.6 显示，单纤维肌肉在 \(0 \le t \le 200\) 秒内被伸长（离心收缩），然后在 \(200 \le t \le 300\) 秒内保持（等长收缩），在 \(300 \le t \le 500\) 秒内缩短（向心收缩），然后在 \(500 \le t \le 600\) 秒内保持。该循环在 \(600 \le t \le 1200\) 秒内重复。

图 6.7 显示，单纤维肌肉在周期性伸长、保持和缩短过程中发生滞后。数学模型的结果与实验结果非常吻合。

## 练习

6.1 体内的血细胞不断产生和销毁。考虑由以下公式描述的血细胞种群模型：

\(c_{n+1} = (1-a)c_n + bc_ne^{-sc_n}\),

其中 \(c_n\) 是血细胞计数，\(0 < a \le 1\)，且 \(b, r, s > 0\)。假设 \(b = 1.1 \times 10^6\)，\(r = 8\) 和 \(s = 16\)，证明当 \(a = 0.2\) 时存在 (i) 三个固定点，其中两个稳定、一个不稳定；当 \(a = 0.3\) 时存在 (ii) 三个固定点，其中两个不稳定、一个稳定。有关临床示例，请阅读作者关于血细胞种群模型分析的论文 [2]。

6.2 捕食者-猎物系统使用以下微分方程建模：

\(\dot{x} = 4x - x^2 - xy, \quad \dot{y} = -y - y^2 + 3xy\),

其中 \(x(t)\) 是猎物种群，\(y(t)\) 是捕食者种群。确定临界点的数量和位置，并绘制带有若干条自选解曲线的相位肖像。你将如何用物理术语描述相位肖像？

6.3 曼彻斯特冠状病毒传播的简单 SLIAR 模型可以由图 6.8 所示的分室模型描述。对于该模型，\(\beta\) 是

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_112_0.png)

图 6.8 曼彻斯特冠状病毒传播的分室模型。在此情况下，\(\Phi = \beta(I_1 + I_2 + \xi(A_1 + A_2) + \eta L_2)\) 是感染力，\(S\) 是易感人群，\(L_1, L_2\) 是潜伏期传染性个体，\(I_1, I_2\) 是传染性个体，\(A_1, A_2\) 是无症状感染者，\(R\) 是移除人群。

传播系数，\(\eta\) 和 \(\xi\) 分别是潜伏期和无症状病例传播的衰减因子，\(\pi\) 表示传染性个体和无症状个体之间的划分，\(\epsilon\) 和 \(\gamma\) 分别描述潜伏期和传染性结束的速率。

- (a) 写出描述该模型的微分方程（参见 [1]）。

- (b) 使用 Python 绘制时间序列解曲线，给定 \(\beta = 10^{-4}\)，\(\eta = 0.2\)，\(\xi = 0.1\)，\(\pi = 0.1\)，\(\epsilon = 0.01\)，\(\gamma = 0.15\)，\(S(0) = 2,700,000\)，\(I_1(0) = 1\)，\(L_1(0) = L_2(0) = A_1(0) = A_2(0) = I_2(0) = R(0) = 0\) 且 \(0 \le t \le 1000\) 天。

- (c) 确定 \(I_1\) 和 \(A_1\) 的最大值。

6.4 修改程序 6f 和 6g，以显示如果单纤维肌肉仅被伸长和缩短而不保持时会发生什么。绘制肌肉长度分数对力的图。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

## 进一步阅读

- [1] Arino, J. 和 Portet, S. (2020). COVID-19 的简单模型. Infect. Dis. Model. 5, 309–315.

- [2] Lynch, S. (2005). 血细胞种群模型分析. Int. J. of Bifurcation and Chaos 15, 2311–2316.

- [3] May, R. (1976). 具有非常复杂动力学的简单数学模型. Nature 261(5560), 459–467.

- [4] Ramos, J., Lynch, S., Jones, D.A. 和 Degens, H. (2017). 肌肉中的滞后（专题文章）. Int. J. of Bifurcation and Chaos 27(5560) 1730003, 1–16.

- [5] Tanner, J.T. (1975). 猎物和捕食者种群的稳定性及内禀增长率. Ecology 56, 855–867.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_114_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 化学

化学是科学的一个分支，涉及元素和化合物的性质、组成和结构，它们如何变化，以及它们变化时释放或吸收的能量。第一个示例使用矩阵和零空间向量来确定平衡化学反应方程式的系数。第二和第三个示例取自化学动力学，使用微分方程来确定给定时间后反应物和生成物的量。最后一个示例涵盖了氯化钾溶液中氯化银的溶解度中的共同离子效应。

### 目标与宗旨：

- 使用 Python 研究化学示例。

本章结束时，读者应能够

- 平衡化学反应方程式；
- 使用数值方法求解化学动力学问题；
- 绘制常见离子的溶解度曲线；
- 用现实世界的术语解释解。

## 7.1 平衡化学反应方程式

2010 年，Thorne [8] 演示了一种使用矩阵零空间方法的创新方法，该方法适用于所有化学反应方程式。我们将使用 Thorne 使用的相同简单示例来说明该方法，然后展示如何借助 Python 解决该问题。考虑以下化学反应方程式：

$x_1 \text{KI} + x_2 \text{KClO}_3 + x_3 \text{HCl} \rightleftharpoons x_4 \text{I}_2 + x_5 \text{H}_2\text{O} + x_6 \text{KCl}, \quad (7.1)$

其中 \(x_1\) 到 \(x_6\) 是待求系数，元素组成为：K 是钾，I 是碘，O 是氧，H 是氢，Cl 是氯。

