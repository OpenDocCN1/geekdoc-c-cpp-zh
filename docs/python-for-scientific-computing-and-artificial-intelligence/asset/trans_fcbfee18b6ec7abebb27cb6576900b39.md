

其中，$S_0$ 是时间零时看涨期权的价值，$T$ 是距离期权到期的时间，$N(x)$ 是标准正态分布的累积分布函数。

与 Black-Scholes 解相关的是欧洲期权的希腊字母（Greeks），它们衡量期权价格对上述一些参数的敏感性。有关深入指南，请参见 [12]。它们定义为

```
\(\delta = \frac{\partial V}{\partial S}, \gamma = \frac{\partial^2 V}{\partial S^2}, \theta = \frac{\partial V}{\partial t}, \nu = \frac{\partial V}{\partial \sigma}.\)
```

对于看涨期权，德尔塔（$\delta$）是

```
\(\delta_C = N(d_1), \quad 0 \le \delta_C \le 1,\)
```

而看跌期权的 $\delta$ 是

```
\(\delta_P = N(d_1) - 1, \quad -1 \le \delta_P \le 0.\)
```

$\delta$ 衡量如果基础股票变动一个点，期权价格会变化多少。

对于看涨和看跌期权，我们有伽马（$\gamma$）：

```
\(\gamma = \frac{N'(d_1)}{S\sigma\sqrt{T}},\)
```

其中，$N'(x)$ 是概率分布函数。$\gamma$ 衡量股票变动一个点时 $S$ 会变化多少。

对于看涨和看跌期权，我们有维加（$\nu$）：

```
\(\nu = 0.01 S N'(d_1) \sqrt{T}.\)
```

$\nu$ 衡量如果隐含波动率增加一个百分点，期权价格会变化多少。

对于看涨期权，西塔（$\theta$）是

```
\(\theta_C = \frac{-S N'(d_1) \sigma}{365 \left( 2\sqrt{T} - r K e^{-rT} N(d_2) \right)},\)
```

而看跌期权的 $\theta$ 是

```
\(\theta_P = \frac{-S N'(d_1) \sigma}{365 \left( 2\sqrt{T} - r K e^{-rT} N(-d_2) \right)},\)
```

其中，$\theta$ 衡量一天过去后期权价格会变化多少。

## **示例 9.4.1.** 使用 Program_9d.py 计算看涨和看跌期权合约以及希腊字母（Greeks），当 $r = 0.01, S = 30, K = 40, T = 240/365$ 且 $\sigma = 0.3$ 时。

**解答。** Program_9d.py 给出的输出为：

r = 0.01 S= 30 K= 40 T= 0.6575342465753424 sigma= 0.3
看涨期权（CALL）价格为：0.51
看跌期权（PUT）价格为：10.25
看涨期权 delta 为：0.1506
看跌期权 delta 为：-0.8494
看涨/看跌期权 gamma 为：0.032
看涨/看跌期权 vega 为：0.0569
看涨期权 theta 为：-0.0037
看跌期权 theta 为：-0.0045

```
# Program_9d.py: Black-Scholes Option Prices for Call/Put.
# Computing the Black-Scholes Greeks.
import numpy as np
from scipy.stats import norm
# Parameters: r=interest rate,S=underlying price ($),Strike price ($),
#T=240/365 days, sigma=volatility, C=CALL, P=PUT.
r , S , K , T , sigma = 0.01 , 30 , 40 , 240/365 , 0.3
def Black_Scholes(r,S,K,T,sigma,type="C"):
    d1 = (np.log(S/K)+(r+sigma**2/2)*T)/(sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    try:
        if type=="C":
            price=S*norm.cdf(d1,0,1)-K*np.exp(-r*T)*norm.cdf(d2,0,1)
            delta_calc=norm.cdf(d1,0,1)
            gamma_calc=norm.pdf(d1,0,1)/(S*sigma*np.sqrt(T))
            vega_calc=S*norm.pdf(d1,0,1)*np.sqrt(T)*0.01
            theta_calc=(-S*norm.pdf(d1,0,1)*sigma/(2*np.sqrt(T))-\
            r*K*np.exp(-r*T)*norm.cdf(d2,0,1)) / 365
            rho_calc=K*T*np.exp(-r*T)*norm.cdf(d2,0,1)*0.01
        elif type=="P":
            price=K*np.exp(-r*T)*norm.cdf(-d2,0,1)-S*norm.cdf(-d1,0,1)
            delta_calc=-norm.cdf(-d1,0,1)
            gamma_calc=norm.pdf(d1,0,1)/(S*sigma*np.sqrt(T))
            vega_calc=S*norm.pdf(d1,0,1)*np.sqrt(T) * 0.01
            theta_calc=(-S*norm.pdf(d1,0,1)*sigma/(2*np.sqrt(T))-\
            r*K*np.exp(-r*T)*norm.cdf(-d2,0,1)) / 365
            rho_calc=-K*T*np.exp(-r*T)*norm.cdf(-d2,0,1) * 0.01
        return [price,delta_calc,gamma_calc,vega_calc,theta_calc,rho_calc]
    except:
        print("Please input correct parameters")
BS_Call=Black_Scholes(r,S,K,T,sigma,type="C")
BS_Put=Black_Scholes(r,S,K,T,sigma,type="P")
print("r=",r,"S=",S,"K=",K,"T=",T,"sigma=",sigma)
print("Option CALL price is: ", round(BS_Call[0],2))
print("Option PUT price is: ", round(BS_Put[0],2))
print("delta Call is ", round(BS_Call[1],4))
print("delta Put is: ", round(BS_Put[1],4))
print("gamma Call/Put is: ", round(BS_Call[2],4))
print("vega Call/Put is: ", round(BS_Call[3],4))
print("theta Call is: ", round(BS_Call[4],4))
print("theta Put is: ", round(BS_Put[4],4))
```

## 练习

- 9.1 修改 Program_9a.py，为 C3：20L+750K = 30000 添加等成本线 C3 和等产量线 Q3 曲线，绘制至图 9.1 上。确定扩张路径线的斜率。

- 9.2 考虑与方程 (9.2) 相同参数的 Solow-Swan 模型：

\frac{dk(t)}{dt} = s(t)k(t)^\alpha - (n + \delta + g)k(t),

其中 s(t) 现在随时间变化。使用 Python 在以下情况绘制交互式图表：(i) s(t) = 0.3 + 0.2 (1 - e^{-0.1t})，以及 (ii) s(t) = 0.3 + 0.2 sin(t)。描述物理上发生了什么。

- 9.3 修改 Program_9c.py 以绘制图 9.3 中显示的有效前沿曲线。

- 9.4 在互联网上查找关于向量化 py_vollib 包的信息，这是一个用于对数千份期权合约进行定价并计算 Greeks 的简便直观接口。使用 Google Colab，pip 安装此包并检查 Program_9d.py 提供的结果。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

## 延伸阅读

- [1] Barrau, T. 和 Douady, R. (2022). 金融市场人工智能：多项式方法. Springer, 纽约.

- [2] Black, F. 和 Scholes, M. (1973). 期权与公司负债定价. 政治经济学杂志 81(3), 637–654.

- [3] Bukhari, A.H., Raja, M.A.Z. Sulaiman, M. 等 (2020). 用于金融市场预测的分数神经序列 ARFIMA-LSTM. IEEE Access 8(3), 71326–71338.

- [4] Cayssials, G. 和 Picasso, S. (2020). 具有内生人口增长的 Solow-Swan 模型. 动态与博弈杂志 7(3), 197–208.

- [5] Cobb, C.W. 和 Douglas, P.H. (1928). 生产理论. *美国经济评论* **18**(3), 139-165.

- [6] Drozdz, S., Kowalski, R. Oswiecima P. 等 (2018). 金融多重分形中形状的动态多样性. *复杂性* 70157271, 637-654.

- [7] Elton, E.J., Gruber, M.J., Brown, S.J. 和 Goetzmann, W.N. (2014). 现代组合理论与投资，第 9 版. Wiley, 纽约.

- [8] Lasdon, L.S. (2000). 大型系统优化理论. Dover Publications, 纽约.

- [9] Markowitz, H.M. (1952). 投资组合选择. *金融杂志* **7**(1), 77–91.

- [10] Solow, R.M. (1956). 对经济增长理论的贡献. *经济学季刊* **70**(1), 65–94.

- [11] Swan, T.W. (1956). 经济增长与资本积累. *经济纪事* **32**(2), 334–361.

- [12] Ursonew, P. (2015). 如何计算期权价格及其希腊字母：从 Delta 到 Vega 探索 Black-Scholes 模型. Wiley, 纽约.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_158_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 工程

工程是应用数学和科学来建造结构和机器。它包括建筑、化工、土木、计算机、电气和机械等子类别，例如。本章将仅专注于电气工程和机械工程。电气工程涉及使用电力、电子学和电磁学的设备和系统——有兴趣的读者请参阅 [1] 和 [5]。机械工程是研究运动中的物体和系统——如需更详细的信息，读者请参阅 [3] 和 [6]。第一部分是关于由电阻器、电感器、电容器和电压源组成的线性电气电路，并介绍了一种称为忆阻器的第四种基本元件，该元件于 1970 年被发现，2008 年首次制造。第二部分向读者介绍了 Chua 的非线性电气电路，并列出了一个用于生成动画的程序。第三部分和第四部分分别通过耦合振荡器和周期强制机械系统的简单示例介绍机械工程。

### 目标：

- 提供电气工程示例。

- 调查机械工程示例。

本章结束时，读者应能够：

- 求解简单线性电气电路的常微分方程并绘制解曲线；

- 理解非线性电气电路的输出；

- 建模耦合振荡器和周期强制机械系统。

#### 10.1 线性电气电路与忆阻器

线性电气电路包含其值不随电路中的电压或电流水平变化的元件。它们在实际应用中很重要，因为它们可以在不失真的情况下放大和处理电子信号。电阻-电感-电容（RLC）电路可以以多种不同的配置组合，以及

