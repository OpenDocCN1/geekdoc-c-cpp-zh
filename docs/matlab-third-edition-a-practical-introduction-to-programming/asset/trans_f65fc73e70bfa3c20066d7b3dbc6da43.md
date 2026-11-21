

函数 solve 求解方程，并将解作为符号表达式返回。解可以使用任何数值函数（如 `double`）转换为数字。

```
>> x = sym('x');
>> solve('2*x^2 + x = 6')
ans =
 - 2
 3/2
>> double(ans)
ans =
 -2.0000
 1.5000
```

如果将表达式而非方程传递给 solve 函数，则 solve 函数会将表达式设为 0 并求解得到的方程。例如，以下代码将求解 3x^2 + x = 0：

```
>> solve('3*x^2 + x')
ans =
 0
 -1/3
```

如果存在多个变量，MATLAB 会选择求解哪个变量。在以下示例中，求解方程 ax^2 + bx = 0。共有三个变量。从结果可以看出，结果以 a 和 b 表示，说明方程是关于 x 求解的。MATLAB 内置了规则，用于指定如何选择求解哪个变量。例如，如果方程或表达式中包含 x，则 x 始终是首选。

```
>> solve('a*x^2 + b*x')
ans =
 0
 -b/a
```

不过，也可以指定求解哪个变量：

```
>> solve('a*x^2 + b*x', 'b')
ans =
 -a*x^2
```

MATLAB 还可以求解方程组。在此示例中，x、y 和 z 的解作为包含 x、y 和 z 字段的结构体返回。各个解是存储在结构体字段中的符号表达式。

```
>> solve('4*x-2*y+z=7', '-x+y+5*z=10', '-2*x+3*y-z=2')
ans =
 x: [1x1 sym]
 y: [1x1 sym]
 z: [1x1 sym]
```

要引用结构体字段中的各个解，使用点运算符。

```
>> x = ans.x
x =
124/41
>> y = ans.y
y =
121/41
>> z = ans.z
z =
33/41
```

然后可以使用 `double` 函数将符号表达式转换为数字，并将三个未知数的结果存储在向量中。

```
>> double([x y z])
ans =
3.0244   2.9512   0.8049
```

## PRACTICE 14.7

对于以下每个表达式，显示 MATLAB 的结果。假设所有表达式都是按顺序输入的。

```
x = sym('x');
a = sym('x^3 - 2*x^2 + 1');
b = sym(x^3 + x^2);
res = a+b
p = sym2poly(res)
polyval(p,2)
sym(1/2 + 1/4)
solve('x^2 - 16')
```

### 14.5 微积分：积分与微分

MATLAB 拥有用于对数学函数 f(x) 执行常见微积分运算（如积分和微分）的函数。

#### 14.5.1 积分与梯形法则

函数 f(x) 在 x = a 到 x = b 之间的积分表示为

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_489_0.png)

其定义为从 a 到 b 曲线 f(x) 下方的面积，前提是函数位于 x 轴上方。数值积分技术涉及对其进行近似。

近似曲线下方面积的一种简单方法是从 f(a) 到 f(b) 画一条直线，并计算所得梯形的面积，公式为

(b – a)(f(a) + f(b)) / 2

在 MATLAB 中，这可以实现为一个函数。

#### 编程概念

以下是一个函数，将函数句柄和限值 a 和 b 传递给它：

```
trapint.m
function int = trapint(fnh, a, b)
% trapint approximates area under a curve f(x)
% from a to b using a trapezoid
% Format: trapint(handle of f, a, b)
int = (b-a) * (fnh(a) + fnh(b))/2;
end
```

例如，要调用它来处理函数 f(x) = 3x^2 – 1，需定义一个匿名函数并将其句柄传递给 trapint 函数。

```
>> f = @(x) 3 * x ^ 2 - 1;
approxint = trapint(f, 2, 4)
approxint =
   58
```

#### 高效方法

MATLAB 有一个内置函数 `trapz`，用于实现梯形法则。将包含 x 和 y = f(x) 值的向量传递给它。例如，使用先前定义的匿名函数：

```
>> x = (2 : 4);
>> y = f(x);
>> trapz(x,y)
ans =
   58
```

对此的改进是将 a 到 b 的范围划分为 n 个区间，对每个区间应用梯形法则，然后求和。例如，在前面的例子中，如果有两个区间，则会从 f(a) 到 f((a+b)/2) 画一条直线，然后从 f((a+b)/2) 到 f(b) 画一条直线。

#### 编程概念

以下是对前一个函数的修改，将函数句柄、限值和区间数量传递给它：

```
trapintn.m
function intsum = trapintn(fnh, lowrange, highrange, n)
% trapintn approximates area under a curve f(x) from
% a to b using trapezoids with n intervals
% Format: trapintn(handle of f, a, b, n)
intsum = 0;
increm = (highrange - lowrange)/n;
for a = lowrange: increm : highrange
    b = a + increm;
    intsum = intsum + (b-a) * (fnh(a) + fnh(b))/2;
end
end
```

例如，这使用两个区间近似了前一个函数 f 的积分：

```
>> trapintn(f,2,4,2)
ans =
55
```

#### 高效方法

要使用内置函数 `trapz` 完成相同的操作，x 向量的值为 2、3 和 4：

```
>> x = 2:4;
>> y = f(x)
>> trapz(x,y)
ans =
55
```

在这些示例中，使用了直线（即一阶多项式）。其他方法涉及高阶多项式。内置函数 `quad` 使用辛普森方法。通常向其传递三个参数：函数句柄以及限值 a 和 b。例如，对于前一个函数：

```
>> quad(f,2,4)
ans =
   54
```

MATLAB 有一个函数 `polyint`，用于求多项式的积分。例如，对于多项式 3x^2 + 4x - 4（由向量 [3 4 -4] 表示），其积分可通过以下方式求得：

```
>> origp = [3 4 -4];
>> intp = polyint(origp)
intp =
   1   2   -4   0
```

这表明积分是多项式 x^3 + 2x^2 - 4x。

#### 14.5.2 微分

函数 y = f(x) 的导数写作 dy/dx 或 f'(x)，定义为因变量 y 相对于 x 的变化率。导数是函数在给定点处切线的斜率。

MATLAB 有一个函数 `polyder`，用于求多项式的导数。例如，对于多项式 x^3 + 2x^2 - 4x + 3（由向量 [1 2 -4 3] 表示），其导数可通过以下方式求得：

```
>> origp = [1 2 -4 3];
>> diffp = polyder(origp)
diffp =
   3   4   -4
```

这表明导数是多项式 3x^2 + 4x - 4。

然后可以使用函数 `polyval` 求 x 的特定值（如 x = 1、2 和 3）处的导数：

```
>> polyval(diffp, 1:3)
ans =
   3  16  35
```

导数可以写成极限形式

\( f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} \)

并可通过差分方程进行近似。

请回顾，MATLAB 有一个内置函数 `diff`，用于返回向量中相邻元素之间的差值。对于函数 y = f(x)（其中 x 为向量），f'(x) 的值可近似为 `diff(y) ./ diff(x)`。例如，方程 x^3 + 2x^2 - 4x + 3 可以写成匿名函数。可以看出，近似导数与使用 `polyder` 和 `polyval` 得到的值很接近。

```
>> f = @(x) x .^ 3 + 2 * x .^ 2 - 4 * x + 3;
>> x = 0.5 : 3.5
x =
 0.5000    1.5000    2.5000    3.5000
>> y = f(x)
y =
-1.6250    4.8750   21.1250   56.3750
>> diff(y)
ans =
 3.2500   16.2500   35.2500
>> diff(x)
ans =
 1     1     1
>> diff(y) ./ diff(x)
ans =
 3.2500   16.2500   35.2500
```

#### 14.5.3 Symbolic Math Toolbox 中的微积分

Symbolic Math Toolbox™ 中有几个函数可用于符号微积分运算（例如，`diff` 用于求导，`int` 用于求积分）。例如，要了解 `int` 函数，可在命令行窗口中：

```
>> help sym/int
For instance, to find the indefinite integral of the function f(x) = 3x^2 - 1:
>> syms x
>> int(3*x^2 - 1)
ans =
x^3-x
```

要改为求该函数从 x = 2 到 x = 4 的定积分：

```
>> int(3*x^2 - 1, 2, 4)
ans =
54
```

可以使用 `limit` 函数求极限。例如，对于先前描述的差分方程：

```
>> syms x h
>> f
f =
@(x) x.^3 + 2 * x.^2 - 4 * x + 3
>> limit((f(x+h)-f(x))/h,h,0)
ans =
3*x^2-4+4*x
```

