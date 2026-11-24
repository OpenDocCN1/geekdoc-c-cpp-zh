

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_160_0.png)

图 10.1 (a) 简单串联电阻-电感-电容（RLC）电路。(b) 方程 (10.1) 在 i(0) = di/dt(0) = 0, R = 5 (Ω), L = 1 H, C = 1/6 F 且施加电压为 dE/dt = 10 cos(t) 伏特时电路中的电流。

具有调谐、滤波（低通、高通、带通、带阻）等应用，例如，还可充当振荡器、电压倍增器和脉冲放电电路。用于建模图 10.1(a) 所示简单串联 RLC 电路的微分方程由

L d²i/dt² + R di/dt + i/C = dE/dt, (10.1)

给出，其中 i(t) 为电流，RLC 分别表示电阻、电感和电容，E 为电动势（电压源）。

### 示例 10.1.1. 已知 R = 5 欧姆 (Ω), L = 1 亨利 (H), C = 1/6 法拉 (F), 施加的电动势 (EMF) 为 dE/dt = 10 cos(t) 伏特，且 i(0) = di/dt(0) = 0，在方程 (10.1) 中，使用 Python 求解 ODE 并绘制电路中电流的解曲线。

**解答。** Program_10a.py 用于求解 ODE (10.1)，并绘制如图 10.1(b) 所示的解曲线。注意使用 ggplot 绘制网格图，使其看起来像示波器上的输出。

```
# Program_10a.py: Current in a Resistor-Inductor-Capacitor circuit.
from sympy import symbols , diff , Eq , Function , dsolve , cos , plot
from matplotlib.pyplot import style
t=symbols("t")
i=symbols("i",cls=Function)
deqn1=Eq(i(t).diff(t,t) + 5*i(t).diff(t) + 6*i(t), 10*cos(t))
odesol1=dsolve(deqn1, i(t),ics={i(0): 0, diff(i(t), t).subs(t,0): 0})
print("i(t)=",odesol1.rhs)
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_161_0.png)

图 10.2. (a) 电压 \(v\)、磁通 \(\phi\)、电流 \(i\) 和电荷 \(q\) 之间的关系。(b) 当 \(\omega_0 = 0.6\) 时的钳形滞后曲线。

```
style.use("ggplot")
plot(odesol1.rhs , (t , 0 , 20),xlabel = "Time", ylabel = "Current")
```

几十年来，电气工程师一直认为电路理论中只有三种基本元件（RLC）。1970 年，非线性电路理论之父 Leon Chua 证明了第四种元件 [4] 的存在，他将其命名为忆阻器，该元件关联电荷和磁通，见图 10.2(a)。忆阻器的符号如图 10.2(a) 所示，它表现为一种具有记忆的非线性电阻。2008 年，HP 实验室制造了二氧化钛忆阻器 [11]，其建模使用如下 ODE：

\[\frac{dw}{dt} = \frac{\eta f(w(t),p)v_0 \sin(\frac{2\pi t}{T})}{w R_{\text{ON}} + (1-w) R_{\text{OFF}}},\] (10.2)

其中 \(\eta\) 是忆阻器的极性（如果 \(\eta = +1\)，则 \(w\) 随正电压增加），\(v_0\) 是电压幅值，函数 \(f(w(t), p) = 1 - (2w(t) - 1)^{2p}\) 是非线性掺杂漂移的窗函数。该微分方程的初始条件为 \(w_0 = w(0)\)。可使用 Python 求解微分方程 (10.2) 并绘制电压对电流的钳形滞后回线，见图 10.2(b)。

### 示例 10.1.2. 使用方程 (10.2) 绘制 HP 实验室二氧化钛忆阻器的钳形滞后曲线，条件为 \(\eta = 1\)、\(L = 1\)、\(R_{\text{OFF}} = 70\)、\(R_{\text{ON}} = 1\)、\(p = 10\)、\(T = 20\) 和 \(\omega_0 = 0.6\)。

**解答。** Program_10b.py 用于绘制 HP 实验室忆阻器的钳形滞后曲线。

```
# Program_10b.py: Pinched hysteresis in the memristor.
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint
from matplotlib.pyplot import style
eta, L, Roff, Ron, p, T, w0 = 1.0, 1.0, 70.0, 1.0, 10.0, 20.0, 0.6
t=np.arange(0.0, 40.0, 0.01)
def memristor(X, t):
    w = X
    dwdt = ((eta * (1 - (2*w - 1) ** (2*p)) * np.sin(2*np.pi * t/T))
            / (Roff - (Roff - Ron) * w))
    return dwdt
X = odeint(memristor, [w0], t, rtol=1e-12)
w = X[:, 0]
style.use('ggplot')
plt.plot(np.sin(2*np.pi * t/T), np.sin(2*np.pi * t/T)
         / (Roff - (Roff - Ron) * X[:, 0]), "g")
plt.xlabel("Voltage", fontsize=15)
plt.ylabel("Current", fontsize=15)
plt.tick_params(labelsize=15)
plt.grid(True)
plt.show()
```

## 10.2 Chua 的非线性电路

Chua 的非线性电路如图 10.3(a) 所示，由线性 RLC 元件和一个标记为 $N_R$ 的非线性电阻组成。Chua 电路表现出许多有趣的现象，包括周期倍增、间歇性和准周期通向混沌的路径 [8]。在实验室中搭建简单，将电路连接到示波器会产生非常有趣的结果，如图 10.3 所示。建模该电路的微分方程以无量纲形式写为：

$\dot{x} = a(y - g(x)), \quad \dot{y} = x - y + z, \quad \dot{z} = -by, \quad (10.3)$

其中 $a$ 和 $b$ 是无量纲参数。函数 $N_R(x)$ 具有非线性形式：

$N_R(x) = m_1 x + \frac{1}{2}(m_0 - m_1) (|x+1| - |x-1|),$

其中 $a, b, m_0$ 和 $m_1$ 是常数。参数 $x, y, z$ 分别对应电压 $v_1, v_2$ 和电流 $i$。

### 示例 10.2.1. 使用 Python 为 Chua 电路制作动画，已知 $b = 15, m_0 = -\frac{8}{7}, m_1 = \frac{2}{7}$ 且 $x_0 = 1.96, y_0 = -0.0519, z_0 = -3.077$，当参数 $a$ 从 $a = 8$ 增加到 $a = 11$ 时。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_163_0.png)

图 10.3 Chua 电路及动画静帧。(a) 带有非线性电阻元件 \(N_R\) 的 RLC 电路。(b) 周期一行为。(c) 单卷曲混沌吸引子。(d) 双卷曲混沌吸引子。

**解答。** Program_10c.py 求解这组三个 ODE 并绘制 _x_ 对 _y_ 的动画，当参数 _a_ 从 _a_ = 8 增加到 _a_ = 11 时。观看动画，读者将看到单个周期解、周期倍增至单卷曲混沌吸引子，然后是双卷曲混沌吸引子。本示例生动地说明了数学与电气工程之间的紧密联系。鼓励读者在 YouTube 上搜索视频，以了解该模型多好地模拟现实世界。2002 年，我的一名毕业设计学生 Jon Borresen 第一次发现了 Chua 电路中的滞后现象 [2]。

```
# Program_10c.py: An animation of Chua's circuit in Google Colab.
from matplotlib import pyplot as plt
from matplotlib import animation
from matplotlib import style
import numpy as np
from scipy.integrate import odeint
fig=plt.figure()
myimages=[]
```

```
m0 , m1 , Tmax = -1/7 , 2/7 , 50
def Chua(x, t):
    return [x*(x[1]-(m1*x[0]+(m0-m1)/2*(np.abs(x[0]+1)-\
    np.abs(x[0]-1)))),x[0]-x[1]+x[2] ,-15*x[1]]
style.use('ggplot')
time = np.arange(0, Tmax, 0.1)
x0=[1.96,-0.0519,-3.077]
for a in np.arange(6, 11, 0.1):
    xs = odeint(Chua, x0, time)
    imgplot = plt.plot(xs[:,0], xs[:,1], "g-")
    myimages.append(imgplot)
anim=animation.ArtistAnimation(fig,myimages,interval=500,\
blit=False,repeat_delay=500)
plt.close()
from IPython.display import HTML
HTML(anim.to_jshtml())
```

## 10.3 耦合振荡器：质量-弹簧机械系统

耦合振荡器在机械工程中很重要，事实上，所有固体都可以用耦合振荡来描述。

### 示例 10.3.1. 考虑图 10.4(a) 所示的两质量三弹簧系统。使用牛顿第二定律 $F = ma$，两个质量的运动方程为

$m_1 \frac{d^2 x_1}{dt^2} = -k_1 x_1 - k_2 (x_1 - x_2), \quad m_2 \frac{d^2 x_2}{dt^2} = -k_2 (x_2 - x_1) - k_3 x_2, \quad (10.4)$

其中 $m_1, m_2$ 为质量，$k_1, k_2, k_3$ 称为弹簧常数，$x_1(t), x_2(t)$ 为相对于平衡位置的位移。通过设定速度 $\dot{x}_1 = y_1$ 和 $\dot{x}_2 = y_2$，两个二阶 ODE 系统 (10.4) 可以改写为四个一阶 ODE 系统

$\dot{x}_1 = y_1,$

$\dot{y}_1 = -\frac{1}{m_1} (k_1 x_1 + k_2 (x_1 - x_2)),$

$\dot{x}_2 = y_2,$

$\dot{y}_2 = \frac{1}{m_2} (k_2 (x_2 - x_1) + k_3 x_2), \quad (10.5)$

其中 $\dot{y}_1 = \ddot{x}_1$ 且 $\dot{y}_2 = \ddot{x}_2$。已知 $m_1 = 1\text{kg}, m_2 = 2\text{kg}, k_1 = 1\text{N/m}, k_2 = 2\text{N/m}, k_3 = 3\text{N/m}, x_1(0) = 0\text{m}, x_2(0) = 1\text{m}, y_1(0) = 0\text{m/s}$ 和 $y_2(0) = 0\text{m/s}$，在系统 (10.5) 中，使用 Python 绘制 $x_1(t)$ 和 $x_2(t)$ 的解曲线。

