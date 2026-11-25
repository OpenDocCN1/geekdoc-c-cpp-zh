

标签和刻度对象被设为公有，以便用户可以操纵它们。例如，你可以给刻度设置与线条不同的颜色，并使用move()将标签移动到更方便的位置。Axis是一个由多个半独立对象组成的对象示例。

Axis构造函数放置线条，并在number_of_notches大于零时添加“刻度”：

```
Axis::Axis(Orientation d, Point xy, int length, int n, string lab)
    :label(Point(0,0), lab)
{
    if (length<0) error("bad axis length");
    switch (d)
    {
    case Axis::x:
    { Shape::add(xy); // axis line
    Shape::add(Point(xy.x+length,xy.y));

    if (0<n) { // add notches
        int dist = length/n;
        int x = xy.x+dist;
        for (int i = 0; i<n; ++i) {
            notches.add(Point(x,xy.y),Point(x,xy.y-5));
            x += dist;
        }
    }

    label.move(length/3,xy.y+20); // put the label under the line
    break;
    }
    case Axis::y:
    { Shape::add(xy); // a y axis goes up
    Shape::add(Point(xy.x,xy.y-length));

    if (0<n) { // add notches
        int dist = length/n;
        int y = xy.y-dist;
        for (int i = 0; i<n; ++i) {
            notches.add(Point(xy.x,y),Point(xy.x+5,y));
            y -= dist;
        }
    }

    label.move(xy.x-10, xy.y-length-10); // put the label at top
    break;
    }
    case Axis::z:
    error("z axis not implemented");
    }
}
```

与大量实际代码相比，这个构造函数非常简单，但请好好看一下，因为它并不完全平凡，并且说明了一些有用的技术。请注意，我们如何将线条存储在Axis的Shape部分中（使用Shape::add()），但刻度存储在一个单独的对象（notches）中。这样，我们就可以独立地操纵线条和刻度；例如，我们可以给每个对象设置自己的颜色。同样，标签相对于其轴放置在固定位置，但由于它是一个单独的对象，我们始终可以将其移动到更好的位置。我们使用枚举Orientation来为用户提供方便且不易出错的表示法。

由于Axis有三个部分，当我们想要将Axis作为一个整体进行操纵时，必须提供相应的函数。例如：

```
void Axis::draw_lines() const
{
    Shape::draw_lines();
    notches.draw(); // if the notches may have a different color from the line
    label.draw(); // if the label may have a different color from the line
}
```

我们对刻度和标签使用draw()而不是draw_lines()，以便能够使用它们中存储的颜色。线条存储在Axis本身中，并使用那里存储的颜色。

我们可以分别设置线条、刻度和标签的颜色，但从风格上讲，通常最好不这样做，因此我们提供一个函数将三者都设置为相同的颜色：

```
void Axis::set_color(Color c)
{
    Shape::set_color(c);
    notches.set_color(c);
    label.set_color(c);
}
```

同样，Axis::move()将Axis的所有部分一起移动：

```
void Axis::move(int dx, int dy)
{
    Shape::move(dx,dy);
    notches.move(dx,dy);
    label.move(dx,dy);
}
```

## 15.5 近似

这里我们给出另一个绘制函数的小示例：我们“动画化”指数函数的计算。目的是帮助你熟悉数学函数（如果你还不熟悉的话），展示图形如何用于说明计算，为你提供一些可供阅读的代码，最后警告计算中常见的问题。

计算指数函数的一种方法是计算级数

e^x = 1 + x + x^2/2! + x^3/3! + x^4/4! + ...

我们计算的这个序列的项越多，e^x的值就越精确；也就是说，计算的项越多，结果中数学上正确的位数就越多。我们将计算这个序列，并在每一项后绘制结果。这里的感叹号用于常见的数学含义：阶乘；也就是说，我们按顺序绘制这些函数：

```
exp0(x) = 0 // no terms
exp1(x) = 1 // one term
exp2(x) = 1+x // two terms: pow(x,1)/fac(1)==x
exp3(x) = 1+x+pow(x,2)/fac(2)
exp4(x) = 1+x+pow(x,2)/fac(2)+pow(x,3)/fac(3)
exp5(x) = 1+x+pow(x,2)/fac(2)+pow(x,3)/fac(3)+pow(x,4)/fac(4)
...
```

每个函数都比前一个函数对e^x的近似稍好一些。这里，pow(x,n)是返回x^n的标准库函数。标准库中没有阶乘函数，因此我们必须自己定义：

```
int fac(int n) // factorial(n): n!
{
    int r = 1;
    while (n>1) {
        r*=n;
        --n;
    }
    return r;
}
```

有关fac()的替代实现，请参见练习1。有了fac()，我们可以这样计算级数的第n项：

```
double term(double x, int n) { return pow(x,n)/fac(n); } // nth term of series
```

有了term()，计算n项精度的指数现在很容易：

```
double expc(double x, int n) // sum of n terms for x
{
    double sum = 0;
    for (int i=0; i<n; ++i) sum+=term(x,i);
    return sum;
}
```

让我们使用它来生成一些图形。首先，我们将提供一些坐标轴和“真实”的指数函数，即标准库exp()，以便我们可以看到使用expc()的近似有多接近：

```
Function real_exp (exp,r_min,r_max,orig,200,x_scale,y_scale);
real_exp.set_color(Color::blue);
```

但是我们如何使用expc()呢？从编程角度来看，困难在于我们的绘图类function接受一个参数的函数，而expc()需要两个参数。就迄今为止我们所看到的C++而言，这个问题没有真正优雅的解决方案。然而，lambda表达式提供了一种方法（§15.3.3）。请考虑：

```
for (int n=0; n<50; ++n) {
    ostringstream ss;
    ss << "exp approximation; n==" << n ;
    win.set_label(ss.str());
    // get next approximation:
    Function e ([n](double x) { return expc(x,n); },
    r_min,r_max,orig,200,x_scale,y_scale);
    win.attach(e);
    win.wait_for_button();
    win.detach(e);
}
```

在[n]中引入的lambda表示lambda表达式可以访问局部变量n。这样，exp(x,n)的调用在创建其Function对象时获得其n，并从Function内部的每次调用中获得其x。

请注意循环中最后的detach(e)。Function对象e的作用域是for语句的块。每次进入该块时，我们都会得到一个名为e的新Function，每次退出该块时，该e就会消失，并被下一个替换。窗口必须记住旧的e，因为它将被销毁。因此，detach(e)确保窗口不会尝试绘制已销毁的对象。

这首先会给出一个仅包含坐标轴和以蓝色呈现的“真实”指数函数的窗口：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_567_0.png)

我们看到exp(0)是1，因此我们的蓝色“真实”指数函数在(0,1)处与y轴相交。

如果你仔细看，你会发现我们实际上将零项近似（exp(x)==1）绘制为一条正好位于x轴上的黑色线。点击“Next”，我们将获得仅使用一项的近似。请注意，我们在窗口标签中显示近似中使用的项数：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_568_0.png)

这就是函数exp(x)==1，即使用序列中仅一项的近似。它在(0,1)处与指数函数完美匹配，但我们可以做得更好：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_568_1.png)

使用两项（1+x），我们得到一条在(0,1)处与y轴相交的对角线。使用三项（1+x+pow(x,2)/fac(2)），我们可以看到收敛的开始：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_569_0.png)

使用十项时，我们效果相当不错，特别是对于大于-3的值：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_569_1.png)

如果我们不太深入思考，可能会认为只需使用越来越多的项就能获得越来越好的近似。然而，存在限制，在13项之后，奇怪的事情开始发生。首先，近似开始变得稍微差一些，而在18项时会出现垂直线：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_570_0.png)

请记住，计算机的算术并非纯粹的数学。浮点数只是我们用固定位数能得到的对实数的最佳近似。如果尝试将过大的整数放入其中，int会溢出，而double存储的是近似值。当我看到较大项数时的奇怪输出，我最初怀疑我们的计算开始产生无法表示为double的值，因此我们的结果开始偏离数学上正确的答案。后来，我意识到fac()产生了无法存储在int中的值。将fac()修改为产生double解决了该问题。有关更多信息，请参见第5章的练习11和§24.2。

这张最后的图片也很好地说明了“看起来没问题”并不等同于“经过测试”的原则。在将程序交给他人使用之前，请先超出最初看似合理的范围进行测试。除非你更清楚，否则稍微运行程序更长时间或使用略有不同的数据可能会导致一团糟——就像本例中一样。

## 15.6 绘制数据

显示数据是一项技术含量高且备受重视的技艺。当做得好时，它结合了技术和艺术方面，并能显著增进我们对复杂现象的理解。然而，这也使得绘图成为一个庞大的领域

