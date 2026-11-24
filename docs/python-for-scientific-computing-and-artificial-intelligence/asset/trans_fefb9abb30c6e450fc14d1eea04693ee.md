

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_207_0.png)

图 13.5 初值问题 (P13.1) 的解析解，其中 \(x_0 = 0, y_0 = 1, h = 0.1\) 且 \(0 \le x \le 5\)。

### 13.2 使用书籍和互联网研究隐式 Adams-Bashforth 方法。两步 Adams-Bashforth 方法使用以下迭代公式：

\(x_{n+2} = x_{n+1} + \frac{h}{2} \left( 3f(t_{n+1}, x_{n+1}) - f(t_n, x_n) \right).\)

使用此迭代公式，并利用 RK4 方法计算初始步，绘制 IVP (13.10) 的解，其中 \(x_0 = 0, y_0 = 1, h = 0.1\) 且 \(0 \le x \le 5\)。

### 13.3 线性输移方程（双曲线偏微分方程）的最简单形式为

\(U_t + v U_x = 0, \quad \text{(P13.2)}\)

其中 \(v\) 为输移速度。该方程模拟一维通道中的纯输移，且精确解易于计算。在模拟更复杂的双曲线偏微分方程时，可检查数值格式的稳定性。一阶迎风格式可通过对时间和位移均使用 FDA (13.9) 得到。证明输移方程可写为

\(U_i^{n+1} = U_i^n - v \frac{\Delta t}{\Delta x} \left( U_i^n - U_{i-1}^n \right).\)

已知 \(U(x, 0) = \exp(-200(x - 0.25)^2)\)，且精确解为 \(\exp(-200(x - vt - 0.25)^2)\)，当通道长度为 \(x = 1\) 且 \(v = 0.5\) 时，使用 Python 生成精确解和数值解。使用 101 个节点，因此 \(\Delta x = 0.01\)，\(\Delta t = 0.01\)。取虚节点 \(U_{-1} = U_1\) 和 \(U_N = U_{N-2}\)，使数值格式可行。探究改进结果的方法。\(t = 0.25, 0.5, 0.75\) 和 \(t = 1\) 秒的数值解如图 13.6 所示。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_208_0.png)

图 13.6 输移方程 (P13.2) 的解。(a) t = 0.25s；(b) t = 0.5s；(c) t = 0.75s；(d) t = 1s。

### 13.4 二维热扩散方程由以下给出

\(U_t = \alpha \left( U_{xx} + U_{yy} \right),\)

使用时间上的前向差分和两个空间方向上的对称差分，证明

\( U_{i,j}^{n+1} = U_{i,j}^n + \frac{\alpha \Delta t}{\Delta x^2} (U_{i-1,j}^n - 2U_{i,j}^n + U_{i+1,j}^n) + \frac{\alpha \Delta t}{\Delta y^2} (U_{i,j-1}^n - 2U_{i,j}^n + U_{i,j+1}^n). \)

给定热扩散参数 \(\alpha = 0.01\)，\(\Delta x = \Delta y = 0.02\)，在 \(x\) 和 \(y\) 方向各取 50 个节点，并使用图 13.7(a) 所示的边界条件，对该问题进行数值求解。编写使用 for 循环进行迭代的程序，并编写向量化形式的程序。比较两个程序的运行时间。解如图 13.7(b) 所示，适用于 \(0 \le t \le 5\)。

习题解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_209_0.png)

图 13.7 (a) 金属板热扩散的边界条件。(b) 使用 Python 的数值解。

## 进一步阅读

- 1. DuChateau, P. 和 Zachmann, D. (2011)。*偏微分方程大纲*。McGraw Hill, New York.
- 2. Gottlieb, S. (2011)。*强稳定性保持 Runge-Kutta 和多步时间离散化*。World Scientific, Singapore.
- 3. Kong, Q. Siaw, T. 和 Bayen, A. (2020)。*Python 编程与数值方法：工程师和科学家指南*。Academic Press, Cambridge, MA.
- 4. Lambers, J.V., Sumner-Mooney, A.C. 和 Montiforte, V.A. (2020)。*数值分析探索：Python 版*。World Scientific, Singapore.
- 5. Linge, S. 和 Langtangen, H.P. (2018)。*面向计算的编程 - Python：Python 数值模拟温和入门*。Springer, New York.
- 6. Olver, P.J. (2016)。*偏微分方程导论*。Springer, New York.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_210_0.png)

Taylor & Francis Group

http://taylorandfrancis.com

## 物理学

物理学是研究物质和能量的性质及特性的科学分支。它包括天体物理学、电磁学、广义和特殊相对论、热学、力学、光学、信号处理和量子力学等学科，例如。它是与数学最接近的学科。第一节介绍快速傅里叶变换（fft）。在本书中，它用于信号处理和作为混沌探测器，但在现实世界中有更广泛的应用，并被许多人视为整个数学中最强大的工具。第二节源自非线性光学，给出了一个简单示例，说明复杂迭代映射如何用于建模光波通过非线性光纤的传播。接下来，描述了建模约瑟夫森结（一种超导非线性阈值振荡器）的方程。最后，使用一组常微分方程描述了三维空间中三个天体的运动，该方程组可使用欧拉方法进行数值求解。

### 目标与目的：

- 介绍快速傅里叶变换（fft）。
- 建模光通过非线性光纤的传播。
- 调查约瑟夫森结。
- 建模天体运动。

本章结束时，读者应能够

- 在信号处理和作为混沌探测器中使用 fft；
- 使用复杂迭代映射来建模简单光纤环谐振器中光的传播；
- 解释约瑟夫森结的动力学；
- 建模天体运动。

## 14.1 快速傅里叶变换

傅里叶变换是一种在科学（尤其是物理学）中有许多应用的数学变换。

定义 14.1.1. 连续傅里叶变换定义为

\( F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-2\pi i \omega t} dt, \)

它将时间上的数学函数 \( f(t) \) 转换为频率上的函数 \( F(\omega) \)。新函数是函数 \( f \) 的傅里叶变换或傅里叶谱。

定义 14.1.2. 逆傅里叶变换定义为

\( f(t) = \int_{-\infty}^{\infty} F(\omega)e^{2\pi i \omega t} d\omega. \)

连续傅里叶变换将无限长的时域信号转换为无数正弦曲线的连续频谱。在许多物理应用中，科学家处理离散采样信号，通常以恒定间隔采样。对于此类数据，离散傅里叶变换是合适的。

定义 14.1.3. 长度为 \( N \) 的向量的离散傅里叶变换及其逆变换定义为

\( X_k = \sum_{n=1}^{N} x_n \omega_N^{(n-1)(k-1)}, \)

和

\( x_n = \frac{1}{N} \sum_{k=1}^{N} X_k \omega_N^{-(n-1)(k-1)}, \)

其中

\( \omega_N = e^{(-2\pi i)/N}, \)

且每个 \( X_k \) 是一个复数，它对函数 \( x_n \) 的正弦分量的幅度和相位进行编码。

快速傅里叶变换，或 fft，是计算离散傅里叶变换的一种算法。fft 最早由高斯于 1805 年发现，但现代形式归功于 Cooley 和 Tukey [4] 在 1965 年的工作。使用离散傅里叶变换计算一组 \( N \) 个数据点需要 \( \mathcal{O}(N^2) \) 次算术运算，而 fft 只需 \( \mathcal{O}(N \log N) \) 次运算即可计算相同的离散傅里叶变换。Python 中有一个 fft 函数用于计算 fft。

fft 是一种强大的信号分析工具，适用于声学、应用力学、通信、数字滤波、仪器、医学成像、模态分析、数值分析、地震测量和频谱分析等多种领域，例如。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_213_0.png)

图 14.1 (a) 带噪声信号，NS(t) = noise + 0.5sin(2π(60t)) + 1sin(2π(120t)) + 2sin(2π(30t))。(b) 幅度谱 |NS(f)|。你可以读取幅度和频率。在程序中增加采样点数 Ns 以提高精度。

示例 14.1.1. 傅里叶变换的常见用途是查找埋没在噪声时域信号中的信号频率分量。考虑以 800Hz 采样的数据。取一个包含幅度为 0.5 的 60Hz 正弦波、幅度为 1 的 120Hz 正弦波和幅度为 2 的 30Hz 正弦波的信号。用一些零均值随机噪声损坏它。使用 Python 绘制信号图，并编写一个程序来绘制信号的幅度谱。

解。图 14.1(a) 显示了三个正弦波之和被零均值随机噪声损坏（记为 NS(t)），图 14.1(b) 显示了 NS(t) 的幅度谱。绘制图形的程序列于 Program.14a.py 中。

```
# Program_14a.py: Fast Fourier transform of a noisy signal.
import numpy as np
import matplotlib.pyplot as plt
from scipy.fftpack import fft
Ns = 1000    # Number of sampling points
Fs = 800     # Sampling frequency
T = 1/Fs     # Sampling time
t = np.linspace(0, Ns*T, Ns)
amp1, amp2, amp3 = 0.5 , 1 , 2
freq1, freq2 , freq3 = 60 , 120 , 30
# Sum a 30Hz, 60Hz and 120 Hz sinusoid
x = amp1 * np.sin(2*np.pi * freq1*t) + amp2*np.sin(2*np.pi * freq2*t) \
    +amp3 * np.sin(2*np.pi * freq3*t)
NS = x + 0.5*np.random.randn(Ns)    # Add noise.
fig1 = plt.figure()
plt.plot(t, NS)
plt.xlabel("Time (ms)", fontsize=15)
plt.ylabel("NS(t)", fontsize=15)
```

