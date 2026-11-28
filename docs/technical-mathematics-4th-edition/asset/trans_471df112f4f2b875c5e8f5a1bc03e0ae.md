
## 第20章 测试

- 1. 求 \( a_n = \frac{5}{2n - 3} \) 的前六项。

- 2. 求 \( a_1 = -2, a_n = 3 + n a_{n - 1} \) 的前六项。

- 3. 判断给定数列是等差数列、等比数列还是两者都不是。若适用，求公差或公比以及指定项。

  - 15，12.5，10，...（第10项）

- 4. 对于等差数列，若 \( a_5 = 10 \) 且 \( a_6 = 14 \)，则 \( a_1 \) 是多少？

- 5. 求 \( \sum_{k=1}^{5} (2k - 1) \) 的值。

- 6. 判断该无穷等比级数收敛还是发散。若收敛，求其和。

  \( \frac{1}{5} - \frac{1}{10} + \frac{1}{20} + \cdots \)

- 7. 求与 0.435435... 相对应的有理数。

- 8. 求 \( (3x - 2y)^{12} \) 的前四项。

- 9. 一家计算机软件公司预测，新型软件在第一个月将售出 2,000 份，并且每个月的销量比前一个月多 1,500 份。它在第一年中预计能售出多少份？

- 10. 晶体管的漏电流每升高 1°C 增加 1%。如果某晶体管在 20°C 时的漏电流为 1.40 nA，那么它在 30°C 时是多少？（提示：增加 1% 意味着 \( r = 1.01 \)。）

## 21 三角公式、恒等式与方程

![](img/dc317dd5d49b1e251f8b6236a66beb18_995_0.png)

一位公路工程师正在设计两条公路相交成角度 \(\theta\) 的路口处的曲线。在第 21.3 节中，我们将学习如何利用三角学帮助设计这条曲线。

在前面的章节中，我们讨论了三角学的基本倒数恒等式和商恒等式。我们还学习了如何利用三角学求解直角三角形和斜三角形，以及如何绘制三角函数图像。在本章中，我们将回到三角学的研究，建立其余的标准三角恒等式。其中将包括关于角度的和、差与倍角的恒等式。你将在本章中学到的恒等式用于高等数学，尤其是微积分，以及工程、物理和技术领域，以化简复杂表达式并帮助求解涉及三角学的方程。

## 学习目标

### 完成本章后，你将能够：

- 使用八个基本恒等式验证恒等式。
- 使用和、差、倍角和半角公式化简表达式并验证恒等式。
- 使用三角恒等式求解三角方程。

### 21.1 基本恒等式

恒等式是对变量的所有取值都成立的方程。在第 5.2 节中，我们介绍了两组三角恒等式。一组称为倒数恒等式，包括

\(\csc \theta = \frac{1}{\sin \theta} \quad \sec \theta = \frac{1}{\cos \theta} \quad \cot \theta = \frac{1}{\tan \theta}\)

第二组是商恒等式。

\(\tan \theta = \frac{\sin \theta}{\cos \theta} \quad \cot \theta = \frac{\cos \theta}{\sin \theta}\)

![](img/dc317dd5d49b1e251f8b6236a66beb18_996_0.png)

### 毕达哥拉斯恒等式

现在，假设我们有一个如图 21.1 所示的单位圆。（记住，单位圆是半径为 1 的圆。）如果该圆以原点为中心，且 P(x, y) 是圆上位于标准位置角 \(\theta\) 终边上的任意一点，那么 \(x = \cos \theta\) 和 \(y = \sin \theta\)。根据勾股定理，\(x^2 + y^2 = r^2\)，且由于 \(r = 1\)，我们得到第一个毕达哥拉斯恒等式。

\(\sin^2 \theta + \cos^2 \theta = 1\)

> 注意：项 \(\sin^2 \theta\) 是 \((\sin \theta)^2\) 的缩写。类似地，\(\cos^2 \theta\) 是 \((\cos \theta)^2\) 的缩写，而 \(\tan^2 \theta\) 是 \((\tan \theta)^2\) 的缩写。虽然我们写作 \(\sin^2 \theta\)、\(\cos^2 \theta\) 或 \(\tan^2 \theta\)，但你在计算器中必须将它们输入为 \((\sin \theta)^2\)、\((\cos \theta)^2\) 或 \((\tan \theta)^2\)。

如果我们将该恒等式的两边同时除以 \(\cos^2 \theta\)，我们得到

\(\frac{\sin^2 \theta}{\cos^2 \theta} + \frac{\cos^2 \theta}{\cos^2 \theta} = \frac{1}{\cos^2 \theta}\)

或

\(\tan^2 \theta + 1 = \sec^2 \theta\)

这是第二个毕达哥拉斯恒等式。第三个也是最后一个毕达哥拉斯恒等式通过将 \(\sin^2 \theta + \cos^2 \theta = 1\) 除以 \(\sin^2 \theta\) 得到，结果为

\(1 + \cot^2 \theta = \csc^2 \theta\)

因此，有三个毕达哥拉斯恒等式。

### 毕达哥拉斯恒等式

\(\sin^2 \theta + \cos^2 \theta = 1\)

\(\tan^2 \theta + 1 = \sec^2 \theta\)

\(1 + \cot^2 \theta = \csc^2 \theta\)

### 证明恒等式

八个基本恒等式，即倒数恒等式、商恒等式和毕达哥拉斯恒等式，可用于推导和证明其他恒等式。你证明恒等式的能力在很大程度上取决于你对八个基本恒等式的熟悉程度。

要证明一个恒等式为真，你可以改变任意一边或两边，直到两边相同。每一边必须分别处理。由于你并不知道两边相等（这正是你要证明的），因此你不能将项从一边移到另一边。有些人会在两边之间画一条竖线，直到能够证明两边相等。这条竖线起到提醒作用，即应分别处理每一边。

### 例 21.1

证明恒等式 \(\csc \theta = \frac{\cot \theta}{\cos \theta}\)。

### 解

我们将改变恒等式的右边，直到它看起来像左边。

| | |
|---|---|
| \(\csc \theta\) | |
| \(\frac{\cot \theta}{\cos \theta}\) | 将 \(\cot \theta\) 改为 \(\frac{\cos \theta}{\sin \theta}\)。 |
| \(\frac{\cos \theta}{\sin \theta} \div \cos \theta\) | 将除法问题改为乘法问题。 |
| \(\frac{\cos \theta}{\sin \theta} \cdot \frac{1}{\cos \theta}\) | 相乘。 |
| \(\frac{1}{\sin \theta}\) | 倒数恒等式。 |
| \(\csc \theta\) | |

因此，\(\csc \theta = \frac{\cot \theta}{\cos \theta}\)。

### 例 21.2

证明恒等式：\(\lvert \sin x \rvert = \frac{\lvert \tan x \rvert}{\sqrt{1 + \tan^2 x}}\)。

### 解

右边比左边更复杂，因此我们将化简右边，直到它与左边匹配。

| | |
|---|---|
| \(\lvert \sin x \rvert\) | |
| \(\frac{\lvert \tan x \rvert}{\sqrt{1 + \tan^2 x}}\) | |
| \(\frac{\lvert \tan x \rvert}{\sqrt{\sec^2 x}}\) | 使用毕达哥拉斯恒等式将 \(1 + \tan^2 x\) 替换为 \(\sec^2 x\)。 |
| \(\frac{\lvert \tan x \rvert}{\lvert \sec x \rvert}\) | 取平方根。注意 \(\sqrt{\sec^2 x} = \lvert \sec x \rvert\)。 |
| \(\frac{\lvert \sin x \rvert}{\lvert \cos x \rvert} \cdot \frac{\lvert \cos x \rvert}{1}\) | 用 \(\sin x\) 和 \(\cos x\) 表示 \(\tan x\) 和 \(\sec x\)。 |
| \(\frac{\lvert \sin x \rvert \cdot \lvert \cos x \rvert}{\lvert \cos x \rvert \cdot 1}\) | 将除法问题改为乘法问题。 |
| \(\lvert \sin x \rvert\) | 相乘。 |

因此，我们证明了 \(\lvert \sin x \rvert = \frac{\lvert \tan x \rvert}{\sqrt{1 + \tan^2 x}}\)。

注意，我们必须使用绝对值的性质来证明这个恒等式。

### 例 21.3

证明恒等式 \(\sec \theta - \sec \theta \sin^2 \theta = \cos \theta\)。

### 解

在这个例子中，我们从较复杂的左边开始，并化简它，直到它与右边匹配。

| | |
|---|---|
| \(\sec \theta - \sec \theta \sin^2 \theta\) | \(\cos \theta\) |
| \(\sec \theta (1 - \sin^2 \theta)\) | 因式分解。 |
| \(\sec \theta (\cos^2 \theta)\) | 毕达哥拉斯恒等式。 |
| \(\frac{1}{\cos \theta}(\cos^2 \theta)\) | 倒数恒等式。 |
| \(\cos \theta\) | 相乘。 |

因此，\(\sec \theta - \sec \theta \sin^2 \theta = \cos \theta\)。

在这个例子中，我们使用了毕达哥拉斯恒等式的一个不同版本。我们使用了恒等式 \(\sin^2 \theta + \cos^2 \theta = 1\)。你还应该认识该恒等式的两种变形：\(\sin^2 \theta = 1 - \cos^2 \theta\) 和 \(\cos^2 \theta = 1 - \sin^2 \theta\)。其他每个毕达哥拉斯恒等式也各有两个变形。

### 例 21.4

证明恒等式 \(\sec^2 \theta \csc^2 \theta = \sec^2 \theta + \csc^2 \theta\)。

### 解

这里我们化简右边，直到它与左边匹配。

| 表达式 | 理由 |
| :--- | :--- |
| \(\sec^2 \theta + \csc^2 \theta = \frac{1}{\cos^2 \theta} + \frac{1}{\sin^2 \theta}\) | 倒数恒等式。 |
| \(= \frac{\sin^2 \theta}{\cos^2 \theta \sin^2 \theta} + \frac{\cos^2 \theta}{\cos^2 \theta \sin^2 \theta}\) | 通分。 |
| \(= \frac{\sin^2 \theta + \cos^2 \theta}{\cos^2 \theta \sin^2 \theta}\) | 相加。 |
| \(= \frac{1}{\cos^2 \theta \sin^2 \theta}\) | 毕达哥拉斯恒等式。 |
| \(= \frac{1}{\cos^2 \theta} \cdot \frac{1}{\sin^2 \theta}\) | 因式分解。 |
| \(= \sec^2 \theta \csc^2 \theta\) | 倒数恒等式。 |

因此，\(\sec^2 \theta \csc^2 \theta = \sec^2 \theta + \csc^2 \theta\)。

## 应用：通用技术

### 例 21.5

马吕斯定律涉及入射到偏振板上的光，并描述透射光的量 \(I\) 与入射角 \(\theta\) 以及透射光的最大强度 \(M\) 之间的关系。马吕斯定律可以写成

\(I = M - M \tan^2 \theta \cos^2 \theta\)

将该方程的右边用 \(\cos \theta\) 表示。

### 解

我们有

\(I = M - M \tan^2 \theta \cos^2 \theta\)

\(= M - M \left(\frac{\sin^2 \theta}{\cos^2 \theta}\right) \cos^2 \theta\)

\(= M - M \sin^2 \theta\)

\(= M(1 - \sin^2 \theta)\)

\(= M \cos^2 \theta\)

因此，马吕斯定律可以更简单地表示为

\(I = M \cos^2 \theta\)

