

- LaTeX 用于获取 $y = x^2$ 标题。LaTeX 将在下一章中讨论。
- 你可以使用 savefig 函数中的 dpi 来更改图形的分辨率（dpi=每英寸点数（像素））。参见示例 2.2.1.1。
- 始终使用 plt.show() 来显示你的图表。

### 示例 2.2.1.1. 绘制曲线 $y = x^2$。参见 plot1.py。

```python
# Save file as plot1.py.
import numpy as np
import matplotlib.pyplot as plt
x = np.linspace(-2, 2, 100)
y = x**2
plt.xlabel("x")
plt.title("y=x**2")
plt.savefig("Parabola.png", dpi = 400)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_46_0.png)

### 示例 2.2.1.2. 绘制由 $y(t) = 0.7\sin(t+1)\sin(5t)$ 和 $x(t) = 0.7\cos(t+1)\sin(5t)$ 给出的参数曲线。参见 plot2.py。

```python
# Save file as plot2.py.
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(0, 2*np.pi, 1000)
x = 0.7 * np.cos(t+1)*np.sin(5*t)
y = 0.7 * np.sin(t+1)*np.sin(5*t)
plt.xlabel("x(t)")
plt.title("Parametric Plot")
plt.plot(x, y, color = "red")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_46_1.png)

### 示例 2.2.1.3. 在同一网格图上绘制曲线 $c = 1+\cos(2\pi t)$ 和 $s = 1+\sin(2\pi t)$。注意 savefig 用于将图表保存到你的计算机上。文件将出现在与 plot3.py 相同的文件夹中。参见 plot3.py。

**子图。** 下一个示例说明如何获得子图。subplot 命令的语法是 subplot(m, n, i)，其中 m 是行数，n 是列数，i 是图号。在示例 2.2.1.4 中，子图中有两行一列。

```python
# Save as plot3.py.
# Voltage-Time Plot.
import numpy as np
import matplotlib.pyplot as plt
t = np.arange(0., 2., 0.01)
c = 1 + np.cos(2 * np.pi * t)
s = 1 + np.sin(2 * np.pi * t)
p = plt.plot(t, c, t, s, c, "b--")
p[0].set_label("Time (s)")
p[1].set_label("Voltage (mV)")
plt.title("Voltage-Time Plot")
plt.xlabel("Time (s)")
plt.ylabel("Voltage (mV)")
plt.savefig("Voltage-Time Plot.png")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_47_0.png)

### 示例 2.2.1.4. 使用 subplot 函数绘制阻尼和非阻尼摆的解。

```python
# Save as plot4.py.
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import pyplot as plt

def f(t):
    s1 = np.exp(-t) * np.cos(2 * np.pi * t)
    s2 = np.cos(2 * np.pi * t)
    return s1, s2

t1 = np.arange(0., 5, 0.1)
plt.figure(1)
plt.subplot(211) # subplot(num rows, num cols, fig num)
plt.plot(t1, f(t1), "bo", t1, f(t1), "k--", label="damping")
plt.legend()
plt.title("Time (s)")
plt.ylabel("Amplitude (cm)")
plt.subplot(212)
plt.plot(t1, f(t1)[1], "r-", label="undamped")
plt.legend()
plt.title("Damped Pendulum")
plt.ylabel("Amplitude (cm)")
plt.xlabel("Time (s)")
plt.subplots_adjust(hspace = 0.8)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_47_1.png)

### 示例 2.2.1.5. 从 Excel 电子表格加载数据。绘制电压对电流的图表，并确定数据的最佳拟合多项式（20 次）。参见 plot5.py。

Excel 电子表格 Kam_Data_nA.xlsx 必须与 Python 文件 plot5.py 在同一文件夹中。Pandas 是一个用于 Python 的快速、强大、灵活且易于使用的开源数据分析和处理工具。xs 值取自标题为 Volt 的列，ys 值取自标题为 nAJ 的列，均来自 Excel 电子表格。使用 numpy 库中的 polyfit 函数来寻找多项式（在此例中为 20 次）。运行程序时将打印最佳拟合多项式。鼓励读者将多项式和数据点绘制在同一图表上，以查看多项式拟合数据的程度。数据文件可以通过本书的 GitHub 仓库下载。

```python
# Save as plot5.py
# The data file Kam_Data_nA.xlsx must be in the same directory.
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
df = pd.read_excel("Kam_Data_nA.xlsx", sheet_name="Sheet1")
x = df.values
y = df["nAJ"]
xp = np.polyfit(x, y, 20)
# Fit a polynomial of degree 20.
yp = np.polyval(xp, x)
print("polynomial = ", xp)
print("RMS error = %10.6e" % np.sqrt(3001))
plt.xlabel("Voltage V", fontsize = 15)
plt.ylabel("Current mA", fontsize = 15)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_48_0.png)

## 2.3 SymPy 教程简介

SymPy 是一个计算机代数系统，也是一个完全用 Python 编写的用于符号数学的 Python 库。有关更多信息，请参见 [3] 和 sympy 帮助页面：

https://docs.sympy.org/latest/index.html。

### 2.3.1 教程三：SymPy 简介（30 分钟）

读者应复制控制台窗口中提示符 In [n]: 后面的命令（参见图 2.2）。无需复制注释；它们旨在帮助你。

| Python 命令行 | 注释 |
|---|---|
| In[1]: from sympy import * | # 导入所有函数。 |
| In[2]: n , x , y = symbols("n x y") | # 声明 n, x, y 为符号。 |
| In[3]: factor(x**2 - y**2) | # 因式分解。 |
| In[4]: solve(x**2 - 4 * x - 3 , x) | # 求解代数方程。 |
| In[5]: apart(1 / ((x+2) * (x+1))) | # 部分分式分解。 |
| In[6]: trigsimp(cos(x) - cos(x)**3) | # 简化三角表达式。 |
| In[7]: limit(x / sin(x) , x , 0) | # 极限。 |
| In[8]: diff(x**2 - 7 * x + 8 , x) | # 微分。 |
| In[9]: diff(5 * x**7 , x , 3) | # 第三阶导数。 |
| In[10]: diff(3*x**x+4*y**7,x,2,y,1) | # 偏微分。 |
| In[11]: (exp(x)*cos(x)).series(x,0,10) | # 泰勒级数展开。 |
| In[12]: integrate(x**4 , x) | # 不定积分。 |
| In[13]: integrate(x**4 , (x,1,3)) | # 定积分。 |
| In[14]: integrate(1 / x**2, (x,1,oo)) | # 广义积分。 |
| In[15]: summation(1/n**2,(n,1,oo)) | # 无穷求和。 |
| In[16]: solve([x-y,2*t+5],[x,y]) | # 线性联立方程。 |
| In[17]: solve([x-y,x**2+y**2-1],[x,y]) | # 非线性联立方程。 |
| In[18]: N(pi , 500) | # pi 的 500 位小数。 |
| In[19]: A = Matrix([[-1,-1],[2,3]]) | # 一个 2x2 矩阵。 |
| In[20]: B = Matrix([(0,2),(3,3)]) | # 一个矩阵。 |
| In[21]: 2 * A + 3 * B | # 矩阵代数。 |
| In[22]: A * B | # 矩阵乘法。 |
| In[23]: A.row(0) | # 访问 A 的第 1 行。 |
| In[24]: A.col(1) | # 访问 A 的第 2 列。 |
| In[25]: A[0 , 1] | # 第 1 行第 2 列的元素。 |
| In[26]: A.T | # 转置矩阵。 |
| In[27]: A.inv() | # 逆矩阵（如果存在）。 |
| In[28]: A.det() | # 行列式。 |
| In[29]: zeros(5,5) | # 一个 5x5 的零矩阵。 |
| In[30]: ones(1 , 5) | # 一个 1x5 的全一矩阵。 |
| In[31]: eye(10) | # 10x10 单位矩阵。 |
| In[32]: M = Matrix([[-1,-1],[2,4]]) | # 一个 2x2 矩阵。 |
| In[33]: M.eigenvals() | # M 的特征值为 {2: 1, 3: 1}。 |
| In[34]: z1 , z2 = 3 + 1j , 5 - 4j | # 复数。参见下方注释。 |
| In[35]: 2 * z1 + z1 * z2 | # 复数代数。 |
| In[36]: abs(z1) | # 模。 |
| In[37]: re(z1) , im(z1) | # 实部和虚部。 |
| In[38]: arg(z1) | # 辐角。 |
| In[39]: exp(1j*z1).expand(complex=True) | # 表示为 x+yj 形式。 |
| In[40]: quit | # 重启内核。 |

### 重要说明：

- 使用 sympy 时，惯例是加载所有函数。
- 有关微积分（微分和积分）以及线性代数和矩阵的更多信息，读者可参见本章末尾的书籍，分别参见 [2] 和 [4]。
- 矩阵 M 的特征值形式为 {2: 1, 3: 1}，这意味着特征值 2 的重数为 1，特征值 3 的重数为 1。特征值可用于确定固定点（离散系统）和临界点（连续系统）的稳定性。

