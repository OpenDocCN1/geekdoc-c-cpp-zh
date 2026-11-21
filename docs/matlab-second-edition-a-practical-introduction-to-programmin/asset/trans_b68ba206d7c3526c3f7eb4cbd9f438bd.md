
这表明 MATLAB 已确定最适合这些数据点的二次曲线为 -1.8571x^2 + 14.8571x + 41.6。因此，变量 coefs 现在存储了表示该多项式的系数向量。

然后可以使用函数 polyval 在指定值处计算多项式的值。例如，我们可以对 x 向量中的每个值进行求值：

```
>> curve = polyval(coefs,x)
curve =
63.8857 69.4571 71.3143 69.4571 63.8857
```

这会为 x 向量中的每个点生成值，并将它们存储在名为 curve 的向量中。将所有这些结合起来，下面名为 polytemp 的脚本会创建 x 和 y 向量，通过这些点拟合一个二阶多项式，并在同一图上绘制点和曲线。调用它会得到图 15.3 中所示的图。曲线在这张图上看起来不够平滑，但这是因为 x 向量中只有五个点。

```
% polytemp.m
% Fits a quadratic curve to temperature data
x = 2:6;
y = [65 67 72 71 63] ;
coefs = polyfit(x,y,2) ;
curve = polyval(coefs,x) ;
plot(x,y,'ro',x,curve)
xlabel( 'Time' )
ylabel( 'Temperatures' )
title( 'Temperatures one afternoon' )
axis( [1 7 60 75] )
```

## 练习 15.1

为了使曲线更平滑，请修改脚本 polytemp，创建一个包含更多点的新 x 向量用于绘制曲线。请注意，用于数据点的原始 x 向量必须保持不变：

要估计不同时间的温度，可以对离散的 x 点使用 polyval；不必对整个 x 向量使用它。例如，要在给定数据点之间进行插值并估计下午 2:30 的温度，可以使用 2.5。

```
>> polyval(coefs,2.5)
ans =
67.1357
```

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_479_0.png)

图 15.3 带有二次曲线的采样温度

此外，polyval 可用于超出给定数据点的外推。例如，要估计下午 1 点的温度：

```
>> polyval (coefs,1)
ans =
54.6000
```

曲线拟合越好，这些插值和外推值就越精确。

使用 subplot 函数，我们可以循环显示将 1、2 和 3 次曲线拟合到某些数据之间的差异。例如，下面的脚本将为温度数据完成此操作。（注意：变量 morex 存储 100 个点，因此图表会很平滑。）

```
polytempsubplot.m
% Fits curves of degrees 1-3 to temperature
% data and plots in a subplot
x = 2:6;
y = [65 67 72 71 63];
morex = linspace(min(x), max(x));
for pd = 1:3
    coefs = polyfit (x, y, pd);
    curve = polyval (coefs, morex);
    subplot (1, 3, pd)
    plot (x, y, 'o', morex, curve)
    xlabel ('Time')
    ylabel ('Temperatures')
    title (sprintf ('Degree %d', pd))
    axis([1 7 60 75])
end
```

执行脚本

```
>> polytempsubplot
```

会创建图 15.4 中所示的 Figure 窗口。

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_481_0.png)

**图 15.4** 使用 1、2 和 3 次曲线显示温度的子图

### 15.1.4 最小二乘法

polyfit 函数使用最小二乘回归方法。要使用最小二乘回归找到最佳拟合直线 y = mx + b 的方程，m 和 b 的方程为：

```
m = \frac{n\sum x_i y_i - \sum x_i \sum y_i}{n\sum x_i^2 - (\sum x_i)^2}
b = \bar{y} - m\bar{x}
```

其中 n 是 x 和 y 中的点数，所有求和均从 i = 1 到 n，ȳ 和 x̄ 分别表示向量 y 和 x 的均值。这里不推导这些方程；可以通过在 MATLAB 帮助浏览器中搜索“最小二乘法”来找到推导过程。

最小二乘回归在以下函数 mylinfit 中实现，该函数接收两个向量 x 和 y，并返回 m 和 b 的值。这是 polyfit 函数用于 1 次多项式所使用的相同算法，因此它返回相同的值。

```
mylinfit.m

function [m,b] = mylinfit(x,y)
% mylinfit implements a least squares regression for a
% straight line of the form y = mx+b
% Format: mylinfit (x,y)

n = length(x); % Assume y has same length
numerator = n * sum(x .* y) - sum(x) * sum(y);
denom = n * sum(x .^ 2) - (sum(x)) ^ 2;
m = numerator/denom;

b = mean(y) - m*mean(x);
end
```

```
>> x = [-1 1 2];
>> y = [-1 0 3];
>> [m,b] = mylinfit(x,y)
m =
   1.2143
b =
  -0.1429
>> polyfit(x,y,1)
ans =
   1.2143   -0.1429
```

![](img/ba0edf71dd2fc2d81a95c4b6a9b8f092_482_0.png)

最小二乘拟合最小化实际数据与直线预测数据之间差值的平方和。在这种情况下，被识别为“最佳”直线的是 y = 1.2143x – 0.1429。

如果不知道那是最佳直线，我们可能会猜测最适合数据的直线是 y = x。该图如图 15.5 所示。

这条直线经过其中一个点，但“分隔”了另外两个点，即一个点在直线下方一个单位，另一个点在直线上方。因此，它似乎拟合数据良好。然而，我们将把它与 polyfit 和函数 mylinfit 找到的直线进行比较。

表 15.1 显示了原始点的 x 坐标、y 坐标、直线 y = x 预测的 y 坐标以及差值（数据 – 预测）。

差值平方和为 0 + 1 + 1，即 2。然而，根据最小二乘算法，使用直线 y = 1.2143x – 0.1429 的值如表 15.2 所示。这些差值的平方和为 1.7857，这比上面直线得到的差值平方和更好（即更小的数）。事实上，polyfit 最小化了平方和。

MATLAB 还有另一个相关函数 interp1，它通过表查找来进行插值或外推。调用此函数有几种方法（使用 help 说明）。使用的默认方法是 ‘linear’，它提供线性插值。

表 15.1 直线 y = x 预测的 y 坐标

| x | 数据 y | 预测 y | 差值 |
|---|---|---|---|
| -1 | -1 | -1 | 0 |
| 1 | 0 | 1 | -1 |
| 2 | 3 | 2 | 1 |

表 15.2 最小二乘回归预测的 y 坐标

| x | 数据 y | 预测 y | 差值 |
|---|---|---|---|
| -1 | -1 | -1.3571 | 0.3571 |
| 1 | 0 | 1.0714 | -1.0714 |
| 2 | 3 | 2.2857 | 0.7143 |

例如，对于前面的时间和温度向量：

```
>> x = 2:6;
x =
  2  3  4  5  6
>> y = [65 67 72 71 63 ];
```

可以使用 interp1 函数在点之间进行插值，例如，

```
>> interp1(x,y,3.5)
ans =
  69.5000

>> interp1(x,y,2.5)
ans =
  66
```

要使用线性插值方法（即默认方法）进行外推，还需传递字符串 'linear' 和 'extrap'。

```
>> interp1(x,y,1,'linear','extrap')
ans =
  63

>> interp1(x,y,7,'linear','extrap')
ans =
  55
```

## 15.2 复数

复数通常写成如下形式
z = a + bi

其中 a 称为复数 z 的实部，b 是 z 的虚部，i 是 \(\sqrt{-1}\)。

我们已经看到，在 MATLAB 中，i 和 j 都是返回 \(\sqrt{-1}\) 的内置函数（因此，可以将它们视为内置常数）。可以使用 i 或 j 创建复数，例如 "5 + 2i" 或 "3 - 4j"。虚部值与常数 i 或 j 之间不需要乘法运算符。

> **注意**
> 这是数学家通常书写复数的方式；在工程中，它通常写作 a + bj，其中 j = \(\sqrt{-1}\)。如果复数的形式为 a = bi（换句话说，a 为 0），则它是纯虚数。

## 快速问题！

表达式 "3i" 的值是否与 "3 * i" 相同？

答：这取决于 i 是否已用作变量名。如果 i 已用作变量（例如，for 循环中的迭代变量），则表达式 "3 * i" 将使用该变量的定义值，结果不会是复数。因此，在处理复数时，最好使用 ii 或 jj 而不是仅使用 i 或 j。无论 i 和 j 是否已用作变量，表达式 ii 和 jj 始终会产生复数。

```
>> i = 5;
>> i
i =
  5
>> 1i
ans =
  0 + 1.0000i
```
