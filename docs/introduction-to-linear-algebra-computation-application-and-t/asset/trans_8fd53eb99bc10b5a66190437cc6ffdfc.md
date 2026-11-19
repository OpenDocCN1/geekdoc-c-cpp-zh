

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_338_0.png)

图 5.9 将函数拟合到一组点上。

这种使误差平方和最小的曲线称为最小二乘曲线。

我们现在用上一节所做的工作来表述这一讨论。设 \( Y = [y_1, y_2, \dots, y_n] \) 和 \( \hat{Y} = [f(x_1), f(x_2), \dots, f(x_n)] \)。我们寻求最小化 \( \|\hat{Y} - Y\|^2 \)，或等价地最小化 \( \|\hat{Y} - Y\| \)。让我们缩小范围，寻找一个最小化 \( \|\hat{Y} - Y\| \) 的最佳拟合多项式函数。设 \( f(x) = a_0 + a_1 x + \dots + a_m x^m \)。注意

\[
\hat{Y} = [a_0 + a_1 x_1 + \dots + a_m x_1^m, a_0 + a_1 x_2 + \dots + a_m x_2^m, \dots, a_0 + a_1 x_n + \dots + a_m x_n^m]
\]

\[
= \begin{bmatrix} a_0 + a_1 x_1 + \dots + a_m x_1^m \\ a_0 + a_1 x_2 + \dots + a_m x_2^m \\ \vdots \\ a_0 + a_1 x_n + \dots + a_m x_n^m \end{bmatrix} = \begin{bmatrix} 1 & x_1 & \dots & x_1^m \\ 1 & x_2 & \dots & x_2^m \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_n & \dots & x_n^m \end{bmatrix} \begin{bmatrix} a_0 \\ a_1 \\ \vdots \\ a_m \end{bmatrix}.
\]

现在我们设

\[
A = \begin{bmatrix} 1 & x_1 & \dots & x_1^m \\ 1 & x_2 & \dots & x_2^m \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_n & \dots & x_n^m \end{bmatrix} \text{ and } X_0 = \begin{bmatrix} a_0 \\ a_1 \\ \vdots \\ a_m \end{bmatrix}.
\]

因此，我们的目标是找到一个最小化 \( |AX_0 - Y| \) 的 \( X_0 \)。但这正是前一节应用中讨论的主题，在那里我们找到了超定方程组的最佳解。

**定理 5.15** 设 \( (x_1, y_1), \dots, (x_n, y_n) \) 是 \( \mathbb{R}^2 \) 中的一组点，且 \( m < n \) 为正整数。如果这些点中至少有 \( m + 1 \) 个 \( x \)-坐标互不相同，则存在一个唯一的 \( m \) 次多项式 \( a_0 + a_1 x + \cdots + a_m x^m \) 能最好地拟合这些点。该多项式的系数由下式给出

\[
\begin{bmatrix} a_0 \\ a_1 \\ \vdots \\ a_m \end{bmatrix} = (A^T A)^{-1} A^T Y,
\]

其中

\[
A = \begin{bmatrix} 1 & x_1 & \cdots & x_1^m \\ 1 & x_2 & \cdots & x_2^m \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_n & \cdots & x_n^m \end{bmatrix} \text{ and } Y = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{bmatrix}.
\]

**证明 5.23.** 定理 5.14 保证了这样的多项式存在，因此证明需要在至少 \( m + 1 \) 个 \( x \)-坐标互不相同的条件下，展示该多项式的唯一性。为证明唯一性，根据定理 5.7，只需证明 \( A \) 具有线性无关的列。设 \( A = [c_0 \ c_1 \ \cdots \ c_m] \) 为列向量。因此我们需要证明

**主张：** 如果这些点中至少有 \( m + 1 \) 个 \( x \)-坐标互不相同，则 \( c_0, c_1, \dots, c_m \) 线性无关。

我们将证明其逆否命题，即如果 \( c_0, c_1, \dots, c_m \) 线性相关，则这些点中最多有 \( m \) 个 \( x \)-坐标互不相同。假设 \( c_0, c_1, \dots, c_m \) 线性相关。则存在不全为零的 \( b_0, b_1, \dots, b_m \in \mathbb{R} \)，使得 \( b_0 c_0 + b_1 c_1 + \cdots + b_m c_m = 0 \)。用展开形式表示，我们有

\[
\begin{bmatrix} b_0 + b_1 x_1 + \cdots + b_m x_1^m \\ b_0 + b_1 x_2 + \cdots + b_m x_2^m \\ \vdots \\ b_0 + b_1 x_n + \cdots + b_m x_n^m \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ \vdots \\ 0 \end{bmatrix}.
\]

对各分量相等可得

\[
b_0 + b_1 x_1 + \cdots + b_m x_1^m = 0
\]
\[
b_0 + b_1 x_2 + \cdots + b_m x_2^m = 0
\]
\[
\vdots
\]
\[
b_0 + b_1 x_n + \cdots + b_m x_n^m = 0
\]

这意味着 \( x_1, x_2, \dots, x_n \) 是多项式 \( g(x) = b_0 + b_1 x + \cdots + b_m x^m \) 的根。由于 \( g \) 的次数至多为 \( m \)，根据多项式的基本性质，\( g \) 最多有 \( m \) 个不同的根。因此，这些点中最多有 \( m \) 个 \( x \)-坐标互不相同。

**例 5.33** 我们先考虑最简单的情况，用直线最佳拟合三个点。注意定理要求这些点不在同一条垂直线上（即至少有两个 \( x \)-坐标互不相同）。考虑点 \( (0,2) \)、\( (1,0) \) 和 \( (2,3) \)。则

\[
A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix} \text{ and }
\]

\[
\begin{bmatrix} a_0 \\ a_1 \end{bmatrix} = \left( \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix}^T \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix} \right)^{-1} \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix}^T \begin{bmatrix} 2 \\ 0 \\ 3 \end{bmatrix} = \begin{bmatrix} 3 & 3 \\ 3 & 5 \end{bmatrix}^{-1} \begin{bmatrix} 5 \\ 6 \end{bmatrix} = \begin{bmatrix} 5/6 & -1/2 \\ -1/2 & 1/2 \end{bmatrix} \begin{bmatrix} 5 \\ 6 \end{bmatrix} = \begin{bmatrix} 7/6 \\ 1/2 \end{bmatrix}.
\]

因此，最佳拟合直线为 \( y = \frac{7}{6} + \frac{1}{2}x \)（见图 5.10）。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_340_0.png)

图 5.10 将直线拟合到一组点上。

**例 5.34** 现在我们用抛物线拟合五个点。考虑五个点 \( (-1, -1) \)、\( (-1, 0) \)、\( (0, -1) \)、\( (1, 0) \) 和 \( (2, 1) \)。注意五个 \( x \)-坐标中有四个互不相同，而应用定理至少需要三个互不相同。

\[
A = \begin{bmatrix} 1 & -1 & 1 \\ 1 & -1 & 1 \\ 1 & 0 & 0 \\ 1 & 1 & 1 \\ 1 & 2 & 4 \end{bmatrix} \text{ and }
\]

\[
\begin{bmatrix} a_0 \\ a_1 \\ a_2 \end{bmatrix} = \left( \begin{bmatrix} 1 & -1 & 1 \\ 1 & -1 & 1 \\ 1 & 0 & 0 \\ 1 & 1 & 1 \\ 1 & 2 & 4 \end{bmatrix}^T \begin{bmatrix} 1 & -1 & 1 \\ 1 & -1 & 1 \\ 1 & 0 & 0 \\ 1 & 1 & 1 \\ 1 & 2 & 4 \end{bmatrix} \right)^{-1} \begin{bmatrix} 1 & -1 & 1 \\ 1 & -1 & 1 \\ 1 & 0 & 0 \\ 1 & 1 & 1 \\ 1 & 2 & 4 \end{bmatrix}^T \begin{bmatrix} -1 \\ 0 \\ -1 \\ 0 \\ 1 \end{bmatrix}
\]

\[
= \begin{bmatrix} 5 & 1 & 7 \\ 1 & 7 & 7 \\ 7 & 7 & 19 \end{bmatrix}^{-1} \begin{bmatrix} -1 \\ 3 \\ 3 \end{bmatrix} = \begin{bmatrix} 7/13 & 5/26 & -7/26 \\ 5/26 & 23/78 & -7/39 \\ -7/26 & -7/39 & 17/78 \end{bmatrix} \begin{bmatrix} -1 \\ 3 \\ 3 \end{bmatrix} = \begin{bmatrix} -10/13 \\ 2/13 \\ 5/13 \end{bmatrix}.
\]

因此，我们要找的抛物线为 \( y = -\frac{10}{13} + \frac{2}{13}x + \frac{5}{13}x^2 \)（见图 5.11）。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_341_0.png)

图 5.11 将抛物线拟合到一组点上。

**例 5.35** 此例说明定理 5.15 可用于找到一组点的精确拟合（当存在时），从而提供了第 2 章中使用的高斯消元法的一种替代方法。

我们要找一条经过点 \( (0, -1) \)、\( (1, 2) \) 和 \( (-1, 0) \) 的抛物线。在此情况下，

\[
A = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 1 \\ 1 & -1 & 1 \end{bmatrix} \text{ and }
\]

\[
\begin{bmatrix} a_0 \\ a_1 \\ a_2 \end{bmatrix} = \left( \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 1 \\ 1 & -1 & 1 \end{bmatrix}^T \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 1 \\ 1 & -1 & 1 \end{bmatrix} \right)^{-1} \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 1 \\ 1 & -1 & 1 \end{bmatrix}^T \begin{bmatrix} -1 \\ 2 \\ 0 \end{bmatrix} =
\]

\[
\begin{bmatrix} 3 & 0 & 2 \\ 0 & 2 & 0 \\ 2 & 0 & 2 \end{bmatrix}^{-1} \begin{bmatrix} 1 \\ 2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1/2 & 0 \\ -1 & 0 & 3/2 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \\ 2 \end{bmatrix} = \begin{bmatrix} -1 \\ 1 \\ 2 \end{bmatrix}
\]

因此，我们要找的抛物线为 \( y = -1 + x + 2x^2 \)（见图 5.12）。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_342_0.png)

图 5.12 将抛物线精确拟合到一组点上。

## 5.9.3 线性回归

在本小节中，我们的目标是获得 \(\mathbb{R}^n\) 中一组数据点到超平面的“最佳拟合”。首先，让我们建立记号。我们的数据形式为 \((x_1^{(i)}, x_2^{(i)}, \dots, x_{d-1}^{(i)}, y_i)\)，其中 \(i = 1, 2, \dots, n\)，而我们的超平面为 \(y = f(x_1, x_2, \dots, x_{d-1})\)。由于 \(f\) 表示一个超平面，我们可以更具体地表示，即

\(y = a_0 + a_1 x_1 + a_2 x_2 + \cdots + a_{d-1} x_{d-1}.\)

如前所述，对于每个数据点 \((x_1^{(i)}, x_2^{(i)}, \dots, x_{d-1}^{(i)}, y_i)\)，定义误差

\(e_i = f(x_1^{(i)}, x_2^{(i)}, \dots, x_{d-1}^{(i)}) - y_i.\)

为了找到最佳拟合，我们希望最小化这些误差的平方和，即

\(\sum_{i=1}^n e_i^2 = \sum_{i=1}^n [f(x_1^{(i)}, x_2^{(i)}, \dots, x_{d-1}^{(i)}) - y_i]^2 = \sum_{i=1}^n [a_0 + a_1 x_1^{(i)} + a_2 x_2^{(i)} + \cdots + a_{d-1} x_{d-1}^{(i)} - y_i]^2.\)

换句话说，与之前一样，我们希望最小化 \(|\hat{Y} - Y|^2\) 或等价地 \(|\hat{Y} - Y|\)，其中

