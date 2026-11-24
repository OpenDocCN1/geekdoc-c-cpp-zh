

- 3. 设置 epoch 数量和学习率。

- 4. 计算输出 \( y_k \)、误差 \( t_k - y_k \)、梯度 \( g_k = \frac{\partial Err}{\partial w_k} \)，并执行梯度下降以评估每个权重，\( w_k(n+1) = w_k(n) - \eta g_k \)。

- 5. 绘制权重与迭代次数的关系图。

这是一个监督学习的示例，其中输入和目标输出值是已知的。大多数机器学习应用都使用监督学习。另一方面，当没有目标数据时，使用无监督学习。

### 示例 17.3.1. 编写一个 Python 程序，为波士顿房屋数据创建一个人工神经网络（ANN），使用三个属性：第六列（平均房间数）、第九列（通往放射状高速公路的可达性指数）和第 13 列（人口较低地位的百分比），使用第 14 列（自有住房中位数价值，单位为千美元）中呈现的目标数据。使用激活函数 \( \phi(v) \)、异步更新，并展示随着迭代次数增加，权重是如何调整的。

解答。通过实验发现，在 100 个 epoch、50600 次迭代以及学习率 \( \eta = 0.0005 \) 后，权重收敛，这对该问题来说已足够。Program17d.py 给出了图 17.6，展示了权重如何收敛。

```
# Program_17d.py: Boston Housing Data.
import matplotlib.pyplot as plt
import numpy as np
data = np.loadtxt("housing.txt")
rows, columns = data.shape
columns = 4 # Using 4 columns from the dataset in this case.
X, t = data[:, [5, 8, 12]], data[:, 13]
ws1, ws2, ws3, ws4 = [], [], [], []
# Normalize the data.
xmean, xstd = X.mean(axis=0), X.std(axis=0)
ones = np.array(np.ones(rows))
X = (X - xmean * ones.T) / (xstd * ones.T)
X = np.c_[np.ones(rows), X]
tmean, tstd = (max(t) + min(t)) / 2, (max(t) - min(t)) / 2
t = (t - tmean) / tstd
# Set random weights.
w = 0.1 * np.random.random(columns)
y1 = np.tanh(X.dot(w))
e1 = t - y1
mse = np.var(e1)
num_epochs, eta = 100, 0.0005
k = 1
for m in range(num_epochs):
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_269_0.png)

图 17.6 关于 ANN 请参见图 17.1。权重与迭代次数关系图。在此例中，使用了 100 个 epoch（50600 次迭代），学习率设置为 \(\eta = 0.0005\)。可以看到明显的收敛。

```
for n in range(rows):
    yk = np.tanh(X[n, :].dot(w))
    err = yk - t[n]
    g = X[n, :].T * ((1 - yk**2) * err) # Gradient vector.
    w = w - eta*g # Update weights.
    k += 1
    ws1.append([k, np.array(w[0]).tolist()])
    ws2.append([k, np.array(w[1]).tolist()])
    ws3.append([k, np.array(w[2]).tolist()])
    ws4.append([k, np.array(w[3]).tolist()])
ws1,ws2,ws3,ws4=np.array(ws1),np.array(ws2),np.array(ws3),np.array(ws4)
plt.plot(ws1[:, 0], ws1[:, 1],"k",markersize=0.1,label="b")
plt.plot(ws2[:, 0], ws2[:, 1],"g",markersize=0.1,label="w1")
plt.plot(ws3[:, 0], ws3[:, 1],"b",markersize=0.1,label="w2")
plt.plot(ws4[:, 0], ws4[:, 1],"r",markersize=0.1,label="w3")
plt.xlabel("Number of iterations", fontsize=15)
plt.ylabel("Weights", fontsize=15)
plt.tick_params(labelsize=15)
plt.legend()
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_270_0.png)

图 17.7 (a) 两神经元模块。(b) 在 $(b_1, w_{12})$ 平面上的稳定性图，当 $b_2 = -1, w_{11} = 1.5, w_{21} = 5, \alpha = 1$ 且 $\beta = 0.1$ 时。$B^{+1}$ 是双稳态边界曲线，系统在其中表现出滞后现象，$B^{-1}$ 是不稳定边界曲线，系统在其中不处于稳态，$B^{NS}$ 是 Neimark-Sacker 边界曲线，系统在其中可以表现出准周期性行为。

## 17.4 神经动力学

本节通过一个简单示例，向读者介绍神经动力学以及通过动力系统确定稳定性区域的方法。图 17.7(a) 和 17.7(b) 分别展示了两神经元模块及其对应的稳定性图。模拟两神经元模块的离散动力系统如下：

```
$x_{n+1} = b_1 + w_{11}\phi_1(x_n) + w_{12}\phi_2(y_n), \quad y_{n+1} = b_2 + w_{21}\phi_1(x_n) + w_{22}\phi_2(y_n), \quad (17.4)$
```

其中，$b_1, b_2$ 为偏置，$w_{ij}$ 为权重，$x_n, y_n$ 为激活电位，传递函数为 $\phi_1(x) = \tanh(\alpha x), \phi_2(y) = \tanh(\beta y)$。

**示例 17.4.1.** 为简化分析，假设方程 (17.4) 中 $w_{22} = 0$。取 $b_2 = -1, w_{11} = 1.5, w_{21} = 5, \alpha = 1$ 且 $\beta = 0.1$。使用动力系统理论中的稳定性分析，确定系统稳定、不稳定和准周期的参数值。使用 Python 获得图 17.7(b)。

**解答。** 一期不动点（或稳态）满足方程 $x_{n+1} = x_n = x$（姑且如此）和 $y_{n+1} = y_n = y$（姑且如此）。因此，

```
$b_1 = x - w_{11}\tanh(\alpha x) - w_{12}\tanh(\beta y), \quad y = b_2 + w_{21}\tanh(\alpha x). \quad (17.5)$
```

使用雅各比矩阵来确定稳定性条件。在方程 (17.4) 中取 $x_{n+1} = P$ 和 $y_{n+1} = Q$，则

```
$J = \begin{pmatrix} \frac{\partial P}{\partial x} & \frac{\partial P}{\partial y} \\ \frac{\partial Q}{\partial x} & \frac{\partial Q}{\partial y} \end{pmatrix} = \begin{pmatrix} \alpha w_{11} \text{sech}^2(\alpha x) & \beta w_{12} \text{sech}^2(\beta y) \\ \alpha w_{21} \text{sech}^2(\alpha x) & 0 \end{pmatrix}.$
```

不动点的稳定性条件由雅各比矩阵的特征值、迹和行列式决定。特征方程由 det(J - \(\lambda I\)) = 0 给出，即：

```
\(\lambda^2 - \alpha w_{11} \text{sech}^2(\alpha x) \lambda - \alpha \beta w_{12} w_{21} \text{sech}^2(\alpha x) \text{sech}^2(\beta y) = 0. \quad (17.6)\)
```

当 \(\lambda = +1\) 时，不动点发生折叠分叉（表明双稳态）。边界曲线在图 17.7(b) 中标记为 \(B^{+1}\)。在此情况下，方程 (17.6) 给出

```
\(w_{12} = \frac{1 - \alpha w_{11} \text{sech}^2(\alpha x)}{\alpha \beta w_{12} w_{21} \text{sech}^2(\alpha x) \text{sech}^2(\beta y)}. \quad (17.7)\)
```

当 \(\lambda = -1\) 时，不动点发生翻转分叉（表明不稳定）。边界曲线在图 17.7(b) 中标记为 \(B^{-1}\)。在此情况下，方程 (17.6) 给出

```
\(w_{12} = \frac{1 + \alpha w_{11} \text{sech}^2(\alpha x)}{\alpha \beta w_{12} w_{21} \text{sech}^2(\alpha x) \text{sech}^2(\beta y)}. \quad (17.8)\)
```

当 det(J) = 1 且 |trace(J)| < 2 时，不动点发生所谓的 Neimark-Sacker 分叉（表明准周期性）。边界曲线在图 17.7(b) 中标记为 \(B^{NS}\)。方程 (17.6) 给出

```
\(w_{12} = - \frac{1}{\alpha \beta w_{12} w_{21} \text{sech}^2(\alpha x) \text{sech}^2(\beta y)}. \quad (17.9)\)
```

```
# Program_17e.py: Stability Diagram of a Neuromodule.
import numpy as np
import matplotlib.pyplot as plt
# Set parameters.
b2, w11, w21, alpha, beta = -1, 1.5, 5, 1, 0.1
xmin=5
x=np.linspace(-xmin,xmin,1000)
y=b2 + w21 * np.tanh(x)
def sech(x):
    return 1 / np.cosh(x)
w12=(1-alpha*w11*(sech(alpha*x))**2) * \\
    (alpha*beta*w21*(sech(alpha*x))**2*(sech(beta*y))**2)
b1=x-w11*np.tanh(alpha*x)-w12*np.tanh(beta*y)
plt.plot(b1, w12, "b") # Bistable boundary.
w12=(-1+alpha*w11*(sech(alpha*x))**2) * \\
    (alpha*beta*w21*(sech(alpha*x))**2*(sech(beta*y))**2)
b1=x-w11*np.tanh(alpha*x)-w12*np.tanh(beta,y)
plt.plot(b1, w12, "r") # Unstable boundary.
w12=(-1) / \\
    (alpha*beta*w21*(sech(alpha*x))**2*(sech(beta*y))**2)
b1=x-w11*np.tanh(alpha*x)-w12*np.tanh(beta,y)
plt.plot(b1, w12, "k") # Neimark-Sacker boundary.
plt.rcParams["font.size"] = "20"
plt.xlim(-10,10)
plt.ylim(-10,10)
plt.xlabel("$b_1$")
plt.ylabel("$w_{12}$")
plt.show()
```

绘制图 17.7(b) 需要方程 (17.5) 至 (17.9)。为了理解稳定性图，鼓励读者尝试练习中的问题 17.4。

## 练习

- 17.1 证明图 17.4(a) 中所示的 ANN 对 XOR 门是一个良好的近似，已知 \(w_{11} = 60, w_{12} = 80, w_{21} = 60, w_{22} = 80, w_{13} = -60, w_{23} = 60, b_1 = -90, b_2 = -40\) 和 \(b_3 = -30\)。在程序中使用 Sigmoid 传递函数。

- 17.2 修改 Program_17c.py 以更新权重 \(w_{11}, w_{12}, w_{21}\) 和 \(w_{22}\)，用于示例 17.2.1。

- 17.3 使用 Python 研究一个具有一个隐藏层的波士顿房屋数据 ANN。隐藏层需要多少个神经元才能最小化误差？

- 17.4 已知 \(b_2 = -1, w_{11} = 1.5, w_{21} = 5, \alpha = 1\) 且 \(\beta = 0.1$，为系统 (17.4) 绘制带反馈的分叉图，当：

  - (i) \(w_{12} = 3\)，且 \(-5 \le b_1 \le 5\)；
  - (ii) \(w_{12} = -5\)，且 \(-5 \le b_1 \le 5\)；
  - (iii) \(w_{12} = 8\)，且 \(-5 \le b_1 \le 5\)。
  - (iv) \(b_1 = 1\)，且 \(-10 \le w_{12} \le 10\)。

结果与图 17.7(b) 中所示的稳定性图相比如何？

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html.

