

当我们运行此程序时，画布上绘制的正方形与之前相同：

![](img/d1536b76dc9068b304a24b0563beff53_182_0.png)

我们也看到与之前相同的控制台输出：

```
Side length: 150
Area of square: 22500.0
```

接下来，让我们修改此程序，使其随机选择一个边长。假设我们希望此边长从 50 像素开始，直到（但不包括）150 像素。我们可以先将赋值语句修改为如下内容：

```
size(200, 200);

int side;
side = random(50, 150);

rect(0, 0, side, side);
println("Side length of square: " + side);

float area;
area = pow(side, 2);
println("Area of square: " + area);
```

但是，一旦做出此更改，我们就会看到对 random() 函数的调用被加下划线，

```
side = random(50, 150);
```

并且在消息区域中看到以下错误消息：

```
Type mismatch, "float" does not match with "int"
```

Processing 提醒我们，random() 函数的返回类型为 float。换句话说，由对 random() 函数的调用生成并返回给我们的随机数始终是一个 float 值。但是，我们不能将 float 值赋给 int 变量 side。我们可以将此赋值操作中的类型不匹配可视化为

```
side = (int) random(50, 100);
```

我们可以通过将 side 的类型更改为 float 来解决此错误，因为 rect() 函数实际上期望的参数是 float 值。但是，Processing 将始终使用整数像素绘制矩形，基本上会忽略我们提供给 rect() 函数的任何 float 参数的小数位。因此，为我们的 int 变量 side 选择一个随机 int 值更有意义，尤其是当我们希望计算出的面积准确时。

如果我们使用上一节学到的技术，将对 random() 函数的调用嵌套在对 int() 函数的调用中，就可以获得一个随机 int 值：

```
size(200, 200);

int side;
side = int( random(50, 150) );
rect(0, 0, side, side);
println("Side length of square: " + side);

float area;
area = pow(side, 2);
println("Area of square: " + area);
```

现在，每次运行程序时，我们都会看到画布上绘制了一个随机选择边长的正方形：

![](img/d1536b76dc9068b304a24b0563beff53_183_0.png)

我们还看到，正方形的边长（以像素为单位）在控制台中显示为整数：

```
Side length: 105
Area of square: 11025.0
```

显示的面积始终是以 .0 结尾的 float 值，因为此面积现在是使用 side 的 int 值计算的。要使面积也显示为整数，我们可以简单地将 area 变量的类型更改为 int，并将对 pow() 函数的调用嵌套在对 int() 函数的调用中：

```
size(200, 200);

int side;
side = int( random(50, 150) );

rect(0, 0, side, side);
println("Side length of square: " + side);

int area;
area = int( pow(side, 2) );
println("Area of square: " + area);
```

现在，当我们运行程序时，画布上会绘制一个随机选择边长的正方形：

![](img/d1536b76dc9068b304a24b0563beff53_184_0.png)

边长和面积再次在控制台中显示，但面积现在也是整数：

```
Side length of square: 72
Area of square: 5184
```

保存 Square 程序并关闭它。

## 示例：为圆形随机选择像素位置

通过选择 文件 > 新建 开始一个新程序。将此程序保存为 Circle。

![](img/d1536b76dc9068b304a24b0563beff53_184_1.png)

让我们通过一个示例来学习，该示例涉及在画布上的随机位置绘制圆形。我们将从一个 150 像素乘 200 像素的画布开始：

```
size(150, 200);
```

运行程序时，此语句会生成以下画布：

![](img/d1536b76dc9068b304a24b0563beff53_185_0.png)

在此画布上，我们将绘制一个圆形，其中心位于画布上的随机选择的像素位置。让我们声明一个名为 `column` 的 `int` 变量来存储随机选择的像素列。

```
size(150, 200);

int column;
```

接下来，让我们为此 `column` 变量赋予一个从 0 到画布宽度的随机选择的像素列。为此，我们可以写

```
size(150, 200);

int column;
column = int( random(0, width) );
```

或者，更简单地，

```
size(150, 200);

int column;
column = int( random(width) );
```

让我们更仔细地看一下最后这个语句。函数调用

```
random(width)
```

返回一个从 0.0 到（但不包括）150.0 的随机 `float` 值。然后，此返回值通过对 `int()` 函数的调用转换为 `int` 值：

```
int( random(width) )
```

因此，结果是一个从 0 到 149 的 `int` 值。这与我们的画布很好地匹配。画布宽 150 像素。

![](img/d1536b76dc9068b304a24b0563beff53_186_0.png)

并且，因为画布的第一个像素列是列 0，这意味着画布的最后一个像素列是列 149。

![](img/d1536b76dc9068b304a24b0563beff53_186_1.png)

然后，此随机选择的 int 值被赋给 column 变量：

```
column = int( random(width) );
```

我们的程序现在是

```
size(150, 200);

int column;
column = int( random(width) );
```

接下来，让我们声明一个名为 row 的 int 变量来存储随机选择的像素行，并为此变量赋予一个从 0 到画布高度的随机选择的像素行：

```
size(150, 200);

int column;
column = int( random(width) );

int row;
row = int( random(height) );
```

我们的画布高 200 像素。

![](img/d1536b76dc9068b304a24b0563beff53_187_0.png)

因此，最后这个语句，

```
row = int( random(height) );
```

其效果是将一个 0 到 199 之间的随机 int 值赋给 row 变量。再次，这与我们的画布很好地匹配，因为它由编号从 0 到 199 的 200 行像素组成：

![](img/d1536b76dc9068b304a24b0563beff53_187_1.png)

让我们也将 column 和 row 的选定值显示到控制台：

```
println(column + ", " + row);
```

我们现在可以使用这两个变量在画布上的随机选择位置绘制一个直径为 20 像素的圆形：

```
ellipse(column, row, 20, 20);
```

我们的程序现在是

```
size(150, 200);

int column;
column = int( random(width) );

int row;
row = int( random(height) );
println(column + ", " + row);
ellipse(column, row, 20, 20);
```

当我们运行此程序时，我们会在控制台中看到随机选择的像素列和像素行位置，

```
71, 106
```

以及在画布上的相同像素列和像素行处绘制的圆形：

![](img/d1536b76dc9068b304a24b0563beff53_188_0.png)

保存 Circle 程序。我们将在下一节中继续使用它。

## 随机颜色

返回 Circle 程序。如果我们还希望圆形的填充颜色随机选择，也可以为此使用 random() 函数。

fill() 函数期望我们提供三个参数：

```
fill(red, green, blue);
```

通常，我们为这三个参数使用 int 值。但是，正如我们所学，Processing 的大多数绘图函数实际上期望 float 参数，这也包括 fill() 函数。因此，诸如

```
fill(255, 255, 255);
```

将基本上被 Processing 转换为

```
fill(255.0, 255.0, 255.0);
```

同样，与其他绘图函数一样，fill() 函数 float 参数中的任何小数位基本上都会被 Processing 忽略。因此，诸如

```
fill(255.123, 255.456, 255.789);
```

将基本上被 Processing 视为

```
fill(255.0, 255.0, 255.0);
```

要为 fill() 函数随机选择一个合适的参数，我们可以写

```
random(256)
```

此函数调用将返回一个从 0.0 到（但不包括）256.0 的 float 值，这与 fill() 函数为每个参数期望的 0 到 255 的值范围完美匹配。因此，要随机选择一种颜色，我们可以嵌套三次对 random() 函数的此类调用，以指定 fill() 函数的三个 RGB 参数：

```
fill(random(256), random(256), random(256));
```

如果我们将此语句添加到程序中，

```
size(150, 200);

int column;

column = int( random(width) );

int row;
row = int( random(height) );
println(column + ", " + row);

fill(random(256), random(256), random(256));
ellipse(column, row, 20, 20);
```

那么，当我们运行程序时，我们仍然会看到为圆形选择的随机像素位置并在控制台中显示：

```
45 , 147
```

但是现在，圆形的填充颜色是随机选择的：

![](img/d1536b76dc9068b304a24b0563beff53_189_0.png)

保存此 Circle 程序。我们将在后续章节中再次使用它。

