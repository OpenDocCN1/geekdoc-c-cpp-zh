

idx += 1
plt.figure()
plt.scatter(x, y, s=0.01, color="g")
plt.axis("off")
plt.savefig("Fern.png", dpi=400)
plt.show()

## 11.2 对二进制图像进行盒计数

图像的分形维可以使用所谓的盒计数技术来计算。通过用不同大小的盒子覆盖对象，并计算包含该对象的盒子数量，可以计算出盒计数维数，它等同于分形维。获取二进制图像的方法将在下一章图像处理中介绍。

### 示例 11.2.1. 使用盒计数来计算图 11.4(a) 中显示的谢尔宾斯基三角形二进制图像的分形维。

解答。在 Program11d.py 中，二进制图像被加载为 numpy 数组，然后使用 np.pad 用零填充，得到一个 512 x 512 像素数组。计算盒计数数据点，然后使用 polyfit 函数确定最佳拟合直线。直线的斜率给出图像的盒计数维数，见图 11.4(b)。

```python
# Program 11d.py: Box Counting a Binary Image.
import numpy as np
import matplotlib.pyplot as plt
from skimage import io
import pylab as pl
Sierp_img = io.imread("Sierpinski.png")
plt.imshow(Sierp_img, cmap="gray", interpolation="nearest")
width, height, _ = Sierp_img.shape
binary = np.zeros((width, height))
for i, row in enumerate(Sierp_img):
    for j, pixel in enumerate(row):
        if pixel[0] < 220:
            binary[i, j] = 1
        else:
            binary[i, j] = 0
# Centre the image.
img = binary[70:410, 120:540]
width, height = img.shape
# Pad the image.
maxD = max(width, height)
Dim = int(2 * np.ceil(np.log2(maxD)))
PadRow = int((Dim - width))
PadCol = int(Dim - height)
image = np.pad(img, [(0, PadRow), (0, PadCol)], mode="constant")
fig = plt.figure()
plt.axis("off")
io.imshow(image)
pixels = []
for i in range(Dim):
    for j in range(Dim):
        if image[i, j] == 1:
            pixels.append((i, j))
pixels = np.array(pixels)
scales = np.logspace(1, 8, num=20, endpoint=False, base=2)
Ns = []
for scale in scales:
    H, edges = np.histogramdd(pixels, bins=(np.arange(0, Dim, scale),
        np.arange(0, Dim, scale)))
    Ns.append(np.sum(H > 0))
# Polyfit to a straight line.
coeffs = np.polyfit(np.log(scales), np.log(Ns), 1)
D = -coeffs[0]  # The fractal dimension.
fig = plt.figure()
plt.rcParams["font.size"] = "16"
print("The fractal dimension is ", D)
plt.plot(-np.log(scales), np.log(Ns), "o", mfc="none",
    label="Box count data")
plt.plot(-np.log(scales), np.polyval(coeffs, np.log(scales)),
    label="Line of best fit")
plt.xlabel("$-s \log \ell$")
plt.ylabel("$\log N$")
plt.legend()
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_178_0.png)

图 11.4 (a) 谢尔宾斯基三角形的填充二进制图像。(b) 数据点的最佳拟合直线。直线的斜率给出 (a) 中显示图形的分形维，\(D_f \approx 1.592278\)。

## 11.3 多重分形康托集

要获得多重分形康托集，只需如图 11.5(a) 所示为分形的左段和右段分配权重（概率）。第 $q$ 阶矩（或划分函数）$Z_q$ 定义为

$Z_q = \sum_{i=1}^N p_i^q(\ell), \quad (11.2)$

其中 $p_i$ 是权重（概率），其和为一，$\ell$ 是长度尺度。对于自相似多重分形集，标度函数 $\tau(q)$ 满足方程：

$\sum_{i=1}^N p_i^q r_i^{\tau(q)} = 1,$

其中 $r_i$ 是分割比。广义维数（记为 $D_q$）和标度函数 $\tau(q)$ 定义为

$\tau(q) = D_q(1-q) = \frac{\ln Z_q(\ell)}{-\ln \ell}, \quad (11.3)$

然后使用以下公式确定维数的 $f(\alpha)$ 谱：

$f(\alpha(q)) = q\alpha(q) + \tau(q), \quad \alpha = -\frac{\partial \tau}{\partial q}, \quad (11.4)$

### 示例 11.3.1. 绘制康托集的 $f(\alpha)$ 维数谱，已知 $p_1 = \frac{1}{9}$ 且 $p_2 = \frac{8}{9}$。

解答。使用方程 (11.2) 至 (11.4) 和 Program_11e.py，康托集的 $f(\alpha)$ 维数谱如图 11.5(b) 所示。

```python
# Program_11e.py: Cantor set multifractal.
from sympy import symbols, log, diff, plot
import matplotlib.pyplot as plt
from sympy.plotting import plot_parametric
plt.rcParams["font.size"] = "16"
p1, p2 = 1 / 9, 8 / 9
q, x = symbols("q x")
tau = log(p1**q + p2**q) / log(3)
alpha = -diff(tau, q)
f = alpha * q + tau
x = q
p1 = plot_parametric(alpha, f, (q, -10, 10), xlabel=r'$\alpha$',
                     ylabel=r'$f(\alpha)$', show=False)
p2 = plot(x, q, (x, 0, 0.7), line_color="r", show=False)
p1.append(p2[0])
p1.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_181_0.png)

图 11.5. (a) 多重分形康托集。(b) 当 \( p_1 = \frac{1}{9} \) 且 \( p_2 = \frac{8}{9} \) 时的 \( f(\alpha) \) 多重分形谱。红线为 \( f(\alpha) = \alpha \)。

### 示例 11.3.2. 绘制使用图 11.6(a) 中所示图案生成的多重分形的 \( f(\alpha) \) 维数谱，已知 \( p_1 = 0.1 \)、\( p_2 = 0.15 \)、\( p_3 = 0.2 \) 和 \( p_4 = 0.55 \)。

解答。使用方程 (11.2) 至 (11.4) 和 Program_11f.py，多重分形的 \( f(\alpha) \) 维数谱如图 11.6(b) 所示。

```python
# Program_11f.py: Multifractal f(alpha) spectrum.
from sympy import symbols, log, diff, plot
import matplotlib.pyplot as plt
from sympy.plotting import plot_parametric
plt.rcParams["font.size"] = "16"
p1, p2, p3, p4 = 0.1, 0.15, 0.2, 0.55
q, x = symbols("q x")
tau = log(p1**q + p2**q + p3**q + p4**q) / log(2)
alpha = -diff(tau, q)
f = alpha * q + tau
x = q
p1 = plot_parametric(alpha, f, (q, -15, 10), xlabel=r'$\alpha$',
                     ylabel=r"$f(\alpha)$", show=False)
p2 = plot(x, q, (x, 0, 2.2), line_color="r", show=False)
p1.append(p2[0])
p1.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_182_0.png)

图 11.6 (a) 多重分形集平面图案。(b) 当 $p_1 = 0.1$、$p_2 = 0.15$、$p_3 = 0.2$ 和 $p_4 = 0.55$ 时的 $f(\alpha)$ 多重分形谱。红线为 $f(\alpha) = \alpha$。

多重分形在测量表面上物体的密度、分散和聚集方面非常有用。应用范围广泛，例如，参见 [9] 用于材料科学中阻燃填料/聚合物复合材料的预测，[10] 用于石墨烯宏观电极制造中电化学沉积的研究，[11] 用于识别表面粗糙度如何影响真菌孢子结合，以及 [2] 和 [12] 用于量化不同化学性质和地形表面上微生物细胞分散的模式。

## 11.4 曼德尔布罗特集

曼德尔布罗特集是复数（记为 $c$）的集合，这些复数在从 $z_0 = 0$ 开始迭代函数 $f_c(z_n) = z_{n+1} = z_n^2 + c$ 时保持有界。像素根据迭代越过某个边界的速度着色。有关更多详情，感兴趣的读者请参阅 [7]。

### 示例 11.4.1. 使用 Python 绘制曼德尔布罗特集。

解答。Program_11g.py 列出了绘制图 11.7 中显示的曼德尔布罗特集的代码。鼓励读者在网上查找曼德尔布罗特集缩放的视频。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_183_0.png)

图 11.7 曼德尔布罗特集。该对象是一个数学常数，类似于数字 $\pi$，并且包含无限多的细节。

```python
# Program_11g.py: The Mandelbrot Set.
import matplotlib.pyplot as plt
import numpy as np
import matplotlib.cm as cm
xmin, xmax, ymin, ymax = -2.5, 1, -1.5, 1.5
xrange = xmax - xmin
yrange = ymax - ymin
def get_iter(c: complex, thresh: int = 4, max_steps: int = 25) -> int:
    z, i = c, 1
    while i < max_steps and (z * z.conjugate()).real < thresh:
        z = z * z + c
        i += 1
    return i
def plotter(n, thresh, max_steps = 25):
    mapper = lambda x, y: (4 * (x - n / 2) / n, 4 * (y - n / 2) / n)
    img = np.full((n, n), 255)
