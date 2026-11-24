

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_170_0.png)

图 10.7 双摆。

使用 Python 绘制相位解，\(\theta_1\) 对 \(\theta_2\)，参数值如下：

- (i) \(g = 9.8, m_1 = m_2 = 1, L_1 = 1.5, L_2 = 1.5, \theta_1(0) = 0.5, \dot{\theta}_1 = 1.5, \theta_2 = 0, \dot{\theta}_2 = 0;\)
- (ii) \(g = 9.8, m_1 = m_2 = 1, L_1 = 6, L_2 = 1, \theta_1(0) = 0.5, \dot{\theta}_1 = 1.5, \theta_2 = 0, \dot{\theta}_2 = 0.\)

稍微改变 \(\dot{\theta}_1\) 的初始条件，重新运行部分 (a) 和 (b) 的模拟。对结果给出物理解释。

习题解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

## 进一步阅读

- [1] Ashby, D. (2011). 《电气工程101：你在学校应该学但可能没学的一切》. Newnes, 波士顿.
- [2] Borresen, J. 和 Lynch, S. (2002). Chua电路滞后的进一步研究. International Journal of Bifurcation and Chaos **12**(1), 129–134.
- [3] Bunnell, B. 和 Najia, S. (2020). 《制作者的机械工程：设计和制作实物的实践指南》. Make Community, LLC, 圣罗莎.
- [4] Chua, L. (1971). 存储器-缺失的电路元件. IEEE Transactions on Circuit Theory. CT18, 507-519.
- [5] Hambly, A. (2017). 《电气工程：原理与应用》. Pearson, 伦敦.
- [6] Huber, M. (2013). 《工程初学者指南：机械工程》. Create Space Independent Publishing Platform. Amazon.com.
- [7] Kovacic, I. 和 Brennan, M.J., 编. (2011). 《达芬宁方程：非线性振荡器及其行为》. Wiley, 纽约.
- [8] Madan, R.N. (1993). 《Chua电路：混沌的范式》. World Scientific, 新加坡.
- [9] Milhaleea, B. 和 Lynch, S. (2021) 3D四极离子阱动力学稳定性研究. Applied Sciences, 11, 2938.
- [10] Moon, F.C. 和 Holmes, P.J. (1979) 磁弹性奇异吸引子. Journal of Sound and Vibration, 65, 276-296.
- [11] Strukov, D.B., Snider, G.S., Stewart, D.R., 等. (2008). 找到了失踪的存储器. Nature. 453, 80-83.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_172_0.png)

泰勒和弗朗西斯

泰勒和弗朗西斯集团

http://taylorandfrancis.com

## 分形与多分形

分形在本书第 1.3 节中使用 turtle 库进行了介绍。在本章中，读者将学习如何使用 matplotlib 绘制分形。将定义并计算简单分形的分形维数。随后，读者将了解用于计算图像分形维数的盒计数技术。接下来介绍多分形，计算其多分形维数谱，并探讨现实世界中的应用。本章以绘制曼德尔布罗特集的 Python 程序结束，它是最著名的多分形。

Ken Falconer 撰写了一本关于分形快速入门的书 [3]，他还撰写了一本被许多人视为分形几何奠基性文本的书 [4]。读者可能还对 Mandelbrot 的书 [8] 以及混沌边缘的分形 [6] 感兴趣。分形是混沌的图形表现，它们出现在本书的其他章节中。多分形的理论和应用在 [5] 中有所介绍。

### 目标与宗旨：

- 介绍分形和分形维数。
- 通过示例介绍多分形。

本章结束时，读者应能够

- 使用 matplotlib 绘制简单分形；
- 计算二值图像的盒计数维数；
- 绘制多分形谱曲线；
- 绘制曼德尔布罗特集；
- 理解现实世界中的应用。

### 11.1 使用 Matplotlib 绘制分形

我们从一些简单的定义开始：

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_174_0.png)

图 11.1 使用 matplotlib 绘制的科赫雪花。

**定义 11.1.1.** 分形是在放大时表现出自相似性，并可使用简单图案构建的对象。

**定义 11.1.2.** 分形维数，记作 \(D_f\)，由以下公式给出：

\(D_f = \frac{\ln N(\ell)}{-\ln \ell},\) (11.1)

其中 \(N\) 是长度为 \(\ell\) 的线段数量。

**定义 11.1.3.** 分形是具有非整数分形维数的对象。

**示例 11.1.1.** 使用 matplotlib 绘制科赫雪花并确定分形对象的维度。

**解答.** Program_11a.py 用于绘制科赫雪花，见图 11.1。请注意，它具有自然界中雪花的粗略结构。科赫雪花的分形维数为

\(D_{\text{Koch}} = \frac{\ln 4}{-\ln \frac{1}{3}} = 1.2619.\)

```
# Program_11a.py: The Koch Snowflake.
import numpy as np
import matplotlib.pyplot as plt
from math import floor
def Koch_Curve(k , angtri , xstart , ystart):
n_lines , h = 4**k , 3**(-k)
x, y, x[0],y[0] = [0]*(n_lines+1),[0]*(n_lines+1) , xstart , ystart
segment=[0] * n_lines
angle=[0, np.pi/3, -np.pi/3, 0]
for i in range(n_lines):
    m , ang = i , angtri
    for j in range(k):
        segment[j] = np.mod(m, 4)
        m = floor(m / 4)
    ang = ang + angle[segment[j]]
    x[i+1] = x[i]+h*np.cos(ang)
    y[i+1] = y[i]+h*np.sin(ang)
plt.axis("equal")
plt.plot(x,y)
k = 6 # Plot the three sides.
Koch_Curve(k , np.pi/3,0,0)
Koch_Curve(k , -np.pi/3 , 0.5 , 0.866)
Koch_Curve(k , np.pi , 1 , 0)
```

**示例 11.1.2.** 使用混沌游戏和 matplotlib 绘制谢宾斯基三角形并确定分形对象的维度。

**解答.** 混沌游戏的规则非常简单。考虑一个顶点为 A、B 和 C 的等边三角形，如图 11.2(a) 所示。从三角形内部某处的初始点 x0 开始。

- 步骤 1. 掷一个普通的六面骰子。
- 步骤 2. 如果点数是 1 或 2，则向点 A 移动一半距离并绘制一个点。
- 步骤 3. 否则，如果点数是 3 或 4，则向点 B 移动一半距离并绘制一个点。
- 步骤 4. 否则，如果点数是 5 或 6，则向点 C 移动一半距离并绘制一个点。
- 步骤 5. 从步骤 2 生成的新点开始，返回步骤 1。

骰子被一遍又一遍地掷出，以生成点序列 {x0, x1, x2, x3...}。与这里考虑的其他分形一样，数学分形将由无限多个点组成。这样一来，就形成了一个混沌吸引子，如图 11.2(b) 所示。

Program_11b.py 用于绘制谢宾斯基三角形，见图 11.2。谢宾斯基三角形的分形维数为

\(D_{\text{Sierp}} = \frac{\ln 3}{-\ln \frac{1}{2}} = 1.5850.\)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_176_0.png)

图 11.2 (a) 混沌游戏中使用的三角形。(b) 使用混沌游戏绘制的谢宾斯基三角形。

```
# Program_11b.py: The Sierpinski triangle and the chaos game.
import matplotlib.pyplot as plt
from random import random, randint
import numpy as np

def midpoint(P, Q):
    return (0.5*(P[0] + Q[0]), 0.5*(P[1] + Q[1]))

# The three vertices A,B,C.
vertices = [(0, 0), (2, 2*np.sqrt(3)), (4, 0)]
iterates = 100000
x, y = [0]*iterates, [0]*iterates
x[0], y[0] = random(), random()
for i in range(1, iterates):
    k = randint(0, 2)
    x[i], y[i] = midpoint(vertices[k], (x[i-1], y[i-1]))

#fig, ax = plt.subplots(figsize=(6, 6))
#ax.scatter(x, y, color='k', s=0.1)
#ax.axis('off')
fig=plt.figure()
plt.scatter(x , y , s = 0.001 , c = "r")
plt.axis("off")
plt.axis("equal")
plt.savefig("Sierpinski.png" , dpi = 400)
plt.show()
```

**示例 11.1.3.** 使用 matplotlib 绘制 Barnsley 蕨类植物分形。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_177_0.png)

图 11.3 Barnsley 蕨类植物分形。该分形类似于自然界中的蕨类植物。

**解答.** Program_11c.py 用于绘制 Barnsley 蕨类植物分形，见图 11.3。请注意，它具有自然界中蕨类植物的粗略结构。有关获得分形所需变换的详细信息，读者可参阅 Barnsley 的优秀著作《无处不在的分形》[1]。

```
# Program_11c.py: The Barnsley fern fractal.
import matplotlib.pyplot as plt
import random
x , y , N_Iterations = [0], [0], 80000
idx = 0
for i in range(1, N_Iterations):
    r = random.randint(1, 100)
    # Four transformations.
    if r==1:
        x.append(0)
        y.append(0.2 * y[idx]-0.12)
    if r >= 2 and r < 84:
        x.append(0.845 * x[idx] + 0.035 * y[idx])
        y.append(-0.035 * x[idx] + 0.82 * y[idx] +1.6)
    if r>= 85 and r< 93:
        x.append(0.2 * x[idx] - 0.31 * y[idx])
        y.append(0.255 * x[idx] + 0.245*(y[idx])+0.29)
    if r > 93:
        x.append(-0.15 * x[idx] + 0.24 * y[idx])
        y.append(0.25 * x[idx] + 0.2 * y[idx] + 0.68)
```

