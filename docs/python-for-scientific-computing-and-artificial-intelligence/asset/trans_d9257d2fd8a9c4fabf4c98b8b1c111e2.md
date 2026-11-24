

```python
# Program_19a.py: The Hopfield network used as a memory.
from sympy import Matrix, eye
import random
# The fundamental memories:
x1,x2,x3 = [1, 1, 1, 1, 1] , [1, -1, -1, 1, -1] , [-1, 1, -1, 1, 1]
X = Matrix([x1, x2, x3])
W = X.T * X / 5 - 3*eye(5) / 5
print('W = ' , W)
# The hsign function.
def hsgn(v, x):
    if v > 0:
        return 1
    elif v == 0:
        return x
    else:
        return -1
# Choose the elements at random.
L = [0, 1, 2, 3, 4]
n = random.sample(L, len(L))
# Input vector.
xinput = [1, -1, -1, 1, 1]
xtest = xinput
for j in range(4):
    M = W.row(n[j]) * Matrix(xtest)
    xtest[n[j]] = hsgn(M[0], xtest[n[j]])
if xtest == x1:
    print('Net has converged to X1')
elif xtest == x2:
    print('Net has converged to X2')
elif xtest == x3:
    print('Net has converged to X3')
else:
    print('Iterate again: May have converged to spurious state')
```

## 19.2 连续霍普菲尔德 RNN

1984 年，霍普菲尔德引入了连续霍普菲尔德 RNN [7]，并证明了模拟电路可以表现为具有分级响应的小型神经元网络。霍普菲尔德推导了所谓的 Lyapunov 函数，用于检查稳定性，并将网络用作内容可寻址内存。有关 Lyapunov 函数和稳定性的更多信息，请参见 [13] 等。如今，这些 RNN 可用于解决一些分类和优化问题，其中动态系统的临界点即问题的解。例如，在 [8] 中，霍普菲尔德使用他的网络求解了旅行商问题，而在 2017 年，采用分治策略来改进模型 [4]。利用基尔霍夫电路定律，霍普菲尔德推导出了以下微分方程：

```
\frac{d}{dt}\mathbf{x}(t) = -\mathbf{x}(t) + W\mathbf{a}(t) + \mathbf{b}, \quad (19.2)
```

其中，\(\mathbf{x}(t)\) 是神经元激活水平的向量，\(W\) 是权重矩阵，表示突触连接，\(\mathbf{b}\) 是偏置，\(\mathbf{a}(t) = \phi(\mathbf{x}(t))\) 是非线性输入/输出激活水平，\(\phi\) 是激活函数。霍普菲尔德推导出了以下关于稳定性性质的定理。

### 定理 19.1. 由方程 (19.2) 定义的 \(n\) 神经元霍普菲尔德网络的 Lyapunov 函数由以下公式给出

```
\(V(\mathbf{a}) = -\frac{1}{2}\mathbf{a}^T W \mathbf{a} + \sum_{i=1}^n \left( \int_0^{a_i} \phi^{-1}(u) du \right) - \mathbf{b}^T \mathbf{a} \quad (19.3)\)
```

只要满足以下条件：

- 1. \(\phi^{-1}(a_i)\) 是递增函数，即，

```
\(\frac{d}{da_i}\phi^{-1}(a_i) > 0, \quad \text{and}\)
```

- 2. 权重矩阵 \(W\) 是对称的。

考虑以下两个神经元的示例。

### 示例 19.2.1. 两个神经元霍普菲尔德 RNN 的示意图如图 19.2 所示。假设

```
\(\frac{dx}{dt} = -x + 2\left(\frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi x}{2}\right)\right), \quad \frac{dy}{dt} = -y + 2\left(\frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi y}{2}\right)\right). \quad (19.4)\)
```

使用霍普菲尔德定理为系统 (19.4) 确定一个合适的 Lyapunov 函数，并在 \(\gamma = 0.7\) 时绘制该函数的曲面图和等高线图。有多少个稳态？

### 解答. 由方程 (19.4)，

```
\(W = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}, \mathbf{b} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}, a_1(t) = \frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi x}{2}\right), a_2(t) = \frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi y}{2}\right).\)
```

利用方程 (19.3) 推导出的 Lyapunov 函数由以下公式给出

```
\(V(\mathbf{a}) = -\frac{1}{2}(a_1 \ a_2) \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} \begin{pmatrix} a_1 \\ a_2 \end{pmatrix} + \int_0^{a_1} \phi^{-1}(u) du + \int_0^{a_2} \phi^{-1}(u) du - (0 \ 0) \begin{pmatrix} a_1 \\ a_2 \end{pmatrix}.\)
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_292_0.png)

图 19.2 两个神经元的霍普菲尔德网络，其中 $x$ 和 $y$ 表示神经元的激活水平。

因此，

$V(a_1, a_2) = - (a_1^2 + a_2^2) - \frac{4}{\gamma \pi^2} (\log(\cos(\pi a_1 / 2)) + \log(\cos(\pi a_2 / 2))). \quad (19.5)$

Program_19b.py 生成图 19.3(a) 中的等高线图和图 19.3(b) 中的曲面图。请注意，$V$ 范围为 $-0.2 \le V \le 0$，有一个局部最大值和四个局部最小值，表明霍普菲尔德 RNN 有四个稳定点。

```
# Program_19b.py: Contour and surface plots of the Hopfield Lyapunov
# function. Run in Spyder, in the Console window, type >>> matplotlib
# qt5. You can then rotate the 3D figures.
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits import mplot3d
gamma = 0.7
def flux_qubit_potential(x,y):
    return - (x*x+y*y*2) - (4/(gamma*np.pi*2)) * \\
    (np.log(np.cos(np.pi*x/2)) + np.log(np.cos(np.pi*y/2)))
y=np.linspace(-1,1,60)
x=np.linspace(-1,1,60)
X,Y=np.meshgrid(x,y)
Z=flux_qubit_potential(X,Y).T
fig=plt.figure(figsize = (10,10))
plt.subplot(1,2,1)
ax=fig.add_subplot(1,2,1,projection='3d')
p=ax.plot_wireframe(X, Y, Z, rstride=3, cstride=3)
ax.plot_surface(X,Y,Z,rstride=3,cstride=3,alpha=0.1)
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_293_0.png)

图 19.3 (a) Lyapunov 函数 (19.5) 的等高线图。(b) 对应的曲面图线框，具有一个局部最大值和四个局部最小值。使用线框是为了能够看到表面内部。读者可以在 Spyder 中旋转三维图像。

```
ax.set_xlim3d(-1, 1);
ax.set_ylim3d(-1, 1);
ax.set_zlim3d(-0.2, 0.0);
ax.set_xlabel("$a_1$", fontsize = 15)
ax.set_ylabel("$a_2$", fontsize = 15)
ax.set_zlabel("$V$", fontsize = 15)
plt.tick_params(labelsize = 15)
plt.show()
plt.subplot(1,2,2)
plt.contour(X,Y,Z,[-0.1,-0.06,-0.05,-0.04,-0.02,-0.01,0.05])
plt.xlabel(r"$a_1$",fontsize=15)
plt.ylabel(r"$a_2$",fontsize=15)
plt.tick_params(labelsize=15)
plt.show()
```

## 19.3 用于预测混沌时间序列的 LSTM RNN

1997 年，霍赫赖特和施米德胡伯发明了 LSTM 架构 [5]，部分解决了在 RNN 中使用反向传播时的梯度消失问题。图 19.4(a) 显示了一个单元 RNN，其中特定层的输出被反馈到输入以预测输出层。中间层可以由多个隐藏层组成，如图 19.4(b) 所示，该图显示了 LSTM 单元的配置。LSTM 单元中的数据可以通过开合的门进行存储、写入或读取。Sigmoid 函数将值保持在 0 和 1 之间，并帮助网络更新或遗忘数据。Tanh 函数调节流经网络的数据，并用于避免信息消失。有关更多详细信息，请参见 [5]。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_294_0.png)

图 19.4 (a) 单元 RNN，其中 \(x_t, h_t, y_t\) 分别是输入、隐藏和输出状态。(b) LSTM 循环单元，其中 \(c_t, h_t\) 分别是单元状态和隐藏状态。\(\sigma_1, \sigma_2, \sigma_3\) 神经元分别充当遗忘门、输入门和输出门。\(\sigma_1, \phi_2\) 神经元分别充当单元状态更新的候选项和更新后的单元状态，以帮助确定新的隐藏状态。注意，\(\sigma_{1,2,3}\) 是 Sigmoid 函数，\(\phi_{1,2}\) 是 Tanh 函数。

### 示例 19.3.1. 使用 Keras、TensorFlow 和 LSTM 单元预测由逻辑映射函数 \(f_\mu(x) = \mu x(1-x)\) 生成的混沌时间序列，当 \(\mu = 4\) 时。

### 解答. Program_19c.ipynb 列出了生成图 19.5 至 19.8 中图表的代码。图 19.5 显示了混沌时间序列，请回顾混沌被定义为随机、不可预测的行为。图 19.6 显示了 80% 训练数据（蓝色曲线）的损失曲线，以及 20% 测试数据（橙色曲线）的验证损失曲线。RNN 在大约 28 个 epoch 后表现非常好，且没有过拟合的证据。图 19.7 显示了混沌时间序列的历史值、真实值和预测值。最后，图 19.8 是图 19.7 的放大图。结果非常显著。那么显而易见的问题是：这可以应用于现实世界数据吗？下一节表明，确实可以！

```
# Program_19c.ipynb: Predicting chaotic time series using a LSTM
# RNN, Keras, and TensorFlow.
import tensorflow as tf
from tensorflow import keras
import pandas as pd
import numpy as np
import seaborn as sns
from pylab import rcParams
import matplotlib.pyplot as plt
```

