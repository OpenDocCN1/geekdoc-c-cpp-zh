

```
float hyp(int legA, int legB)
{
  float result;
  result = sqrt((legA * legA) + (legB * legB));
}
```

我们还需要返回此计算结果：

```
float hyp(int legA, int legB)
{
  float result;
  result = sqrt((legA * legA) + (legB * legB));
  return result;
}
```

现在我们可以在 setup() 函数中使用新的 hyp() 函数，只需对赋值语句做如下更改：

```
hypotenuse = hyp(leg1, leg2);
```

因此，我们的完整程序现在是

```
void setup()
{
  size(300, 300);

  int leg1;
  leg1 = 150;

  int leg2;
  leg2 = 200;

  triangle(0, 0, leg1, 0, 0, leg2);

  float hypotenuse;
  hypotenuse = hyp(leg1, leg2);
  println("Hypotenuse: " + hypotenuse);
}

float hyp(int legA, int legB)
{
  float result;
  result = sqrt((legA * legA) + (legB * legB));
  return result;
}
```

当我们运行此程序时，绘制的三角形与之前相同。但是，int 变量 leg1 和 leg2 现在作为参数提供给 hyp() 函数的调用。

因此，当执行流程跳转到 hyp() 函数时，leg1 和 leg2 的 int 值分别成为 int 参数变量 legA 和 legB 的值。我们可以将其可视化为

```cpp
void setup()
{
  size(300, 300);

  int leg1;
  leg1 = 150;

  int leg2;
  leg2 = 200;

  triangle(0, 0, leg1, 0, 0, leg2);

  float hypotenuse;
  hypotenuse = hyp(leg1, leg2);
  println("Hypotenuse: " + hypotenuse);
}
```

![](img/d1536b76dc9068b304a24b0563beff53_463_0.png)

然后，hyp() 函数使用 legA 和 legB 变量的值来计算斜边的长度，并将此长度存储在 result 变量中。

```cpp
float hyp(int legA, int legB)
{
  float result;
  result = sqrt((legA * legA) + (legB * legB));
  return result;
}
```

因此，赋值运算符 (=) 右侧的表达式本质上变为

```
result = sqrt((150 * 150) + (200 * 200));
```

并且，当此表达式被求值时，此赋值语句本质上变为

```
result = 250.0;
```

执行此赋值语句后，会遇到 return 语句，并返回存储在 result 中的值。我们可以将此返回可视化为

```
void setup()
{
  size(300, 300);

  int leg1;
  leg1 = 150;

  int leg2;
  leg2 = 200;

  triangle(0, 0, leg1, 0, 0, leg2);

  float hypotenuse;
  hypotenuse = hyp(leg1, leg2);
  println("Hypotenuse: " + hypotenuse);
}
```

```
float hyp(int legA, int legB)
{
  float result;
  result = sqrt((legA * legA) + (legB * legB));
  return result;
}
```

因此，包含对 hyp() 函数调用的赋值语句现在本质上变为

```
hypotenuse = 250.0;
```

并且 hypotenuse 变量的值变为 250.0，我们可以将其可视化为

![](img/d1536b76dc9068b304a24b0563beff53_464_0.png)

因此，当执行下一条语句时，

```
println("Hypotenuse: " + hypotenuse);
```

我们看到控制台输出的斜边值与之前相同：

```
Hypotenuse: 250.0
```

`setup()` 函数的执行现已完成。因此，我们的程序执行现已完成。

现在让我们修改此程序，以便它以 *随机* 方式选择两条直角边的长度。我们可以通过对 `setup()` 函数做如下更改来实现：

```
void setup()
{
  size(300, 300);

  int leg1;
  leg1 = int( random(width) );
  println("leg1: " + leg1);

  int leg2;
  leg2 = int( random(height) );
  println("leg2: " + leg2);

  triangle(0, 0, leg1, 0, 0, leg2);

  float hypotenuse;
  hypotenuse = hyp(leg1, leg2);
  println("Hypotenuse: " + hypotenuse);
}
```

现在，当我们运行此程序时，画布上绘制的直角三角形具有随机长度的直角边：

![](img/d1536b76dc9068b304a24b0563beff53_465_0.png)

这些随机选择的直角边长度会在控制台中显示，以及计算出的斜边长度：

```
leg1: 294
leg2: 248
Hypotenuse: 384.6297
```

保存 HypFunction 程序。我们将在下一节中继续使用它。

## 同一程序中的多个函数

有时，在同一程序中拥有多个函数定义是可取的。例如，给定三角形的底边长度 (b) 和其高度 (a)，

![](img/d1536b76dc9068b304a24b0563beff53_466_0.png)

三角形面积的公式是 A=1/2 ba。这不是一个复杂的公式。但是，为了了解单个程序如何包含多个函数定义，让我们向程序中添加一个计算三角形面积的函数。

返回到 HypFunction 程序。选择 File > Save，并将此程序另存为 TwoFunctions。

TwoFunctions
```
void setup()
{
}
```

我们可以通过创建另一个函数定义，在当前程序中简单地定义第二个函数。在此特定情况下，我们将在当前 hyp() 函数定义之后添加一个名为 triangleArea() 的新函数定义。

像往常一样，我们通过指定三个必需的信息项来开始函数定义的头部。

- 1) 返回值的类型。

即使三角形的底和高以 int 值给出，如果底和高的乘积是奇数，三角形面积公式也可能产生非零小数位 (.5)。因此，我们应该让此函数返回 float 类型的值。为此，我们需要用以下内容开始函数头部：

```
float
```

- 2) 函数名。

让我们使用 triangleArea() 作为函数名：

```
float triangleArea
```

- 3) 参数列表。

此函数需要我们向它传递两个参数，即三角形底边的长度和三角形的高度。因此，我们需要在头部中添加两个参数变量声明来存储这两个参数：

```
float triangleArea(int base, int altitude)
```

`triangleArea()` 函数的头部完成后，我们现在准备好开始此函数 *主体* 的定义：

```
float triangleArea(int base, int altitude)
{
}
```

像往常一样，我们将声明一个名为 `result` 的变量来存储函数将返回的结果值。对于 `triangleArea()` 函数，我们将返回的面积值类型为 `float`:

```
float triangleArea(int base, int altitude)
{
    float result;
}
```

现在我们可以使用三角形面积公式为 `result` 变量赋值。我们可能会想写下以下语句：

```
float triangleArea(int base, int altitude)
{
    float result;
    result = 1 / 2 * base * altitude;
}
```

但是，操作

```
1 / 2
```

是整数除法，求值为 0。因此，如果我们使用此语句，三角形的面积将始终为零。我们也可能会想写下以下语句：

```
float triangleArea(int base, int altitude)
{
    float result;
    result = base * altitude / 2;
}
```

但是，此语句中赋值运算符 (=) 右侧的表达式，

```
base * altitude / 2;
```

完全由 int 操作数组成。因此，base 和 altitude 的乘积是一个 int 值。这意味着，当此乘积除以 int 值 2 时，操作再次是整数除法。因此，如果 base 和 altitude 的乘积是奇数，整数除以 2 会产生错误结果。我们需要确保公式中不使用整数除法。在此特定情况下，避免此问题的最简单方法是乘以 float 值 0.5，而不是除以 int 值 2：

```
float triangleArea(int base, int altitude)
{
  float result;
  result = base * altitude * 0.5;
}
```

即使 base 和 altitude 的乘积是奇数，此语句也会计算正确的面积。既然我们有了正确计算要赋值给 result 的值的语句，我们只需返回此值：

```
float triangleArea(int base, int altitude)
{
  float result;
  result = base * altitude * 0.5;
  return result;
}
```

我们的 triangleArea() 函数现已完成。*

现在我们可以从 setup() 函数中调用新的 triangleArea() 函数。在函数调用中，我们需要提供两个 int 参数，它们将成为我们在 triangleArea() 函数头部中定义的 base 和 altitude 参数变量的值。对于直角三角形，两条直角边可以用来指定三角形的底和高。

* 在返回值的计算是一个可以用单条语句完成的简单过程的情况下，我们确实有选择不使用 result 这样的变量来计算并返回此结果值的选项。例如，我们可以将 triangleArea() 函数简化为以下内容：

```
void triangleArea(int base, int altitude)
{
  return base * height * 0.5;
}
```

但是，这种形式最好仅在计算返回值的公式足够简单，以便阅读代码的人能够轻松理解时使用。避免创建冗长、复杂、难以阅读的 return 语句。相反，每当使用局部变量能使函数定义更易于理解时，请像我们使用 result 变量那样使用局部变量。

