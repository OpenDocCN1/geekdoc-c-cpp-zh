

因为对 balloon() 函数的调用是 setup() 函数中的最后一条语句，所以该程序的执行现已完成。

保存此 BalloonDraw 程序。我们将在本章后面再次使用它。

## 重用函数

现在，如果我们希望在画布上绘制多个气球，该怎么办？这是函数的一大好处：它是可重用的。

返回 BalloonDraw 程序。选择 File > Save As，并将此程序另存为 Balloons。

![](img/d1536b76dc9068b304a24b0563beff53_406_0.png)

因为我们已将绘制气球的语句放在 balloon() 函数内，所以只需再次调用此函数，即可重复执行这些语句。我们为希望在画布上绘制的每个气球，编写一次对 balloon() 函数的显式调用。例如，如果我们希望绘制三个气球，可以编写

```
void setup()
{
  size(200, 200);

  balloon();

  balloon();

  balloon();
}

void balloon()
{
  int lineLength = 50;
  int diameter = 20;
  int column = int( random(width) );
  int row = int( random(height) );

  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

当我们运行此程序时，可以看到 balloon() 函数被调用三次，每次都会：

- 1) 执行流程跳转到 balloon() 函数。
- 2) 执行 balloon() 函数体中的绘制气球语句。
- 3) 执行流程返回 balloon() 函数被调用的位置。

第一次调用 balloon() 函数会产生第一个气球：

```
void setup()
{
  size(200, 200);
  balloon(); <---
  balloon();
  balloon();
}
<---
void balloon()
{
  int lineLength = 50;
  int diameter = 20;
  int column = int(random(width));
  int row = int(random(height));
  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

![](img/d1536b76dc9068b304a24b0563beff53_407_0.png)

第二次调用 balloon() 函数会产生第二个气球：

```
void setup()
{
  size(200, 200);

  balloon();

  balloon(); <----
  balloon();
}
<----
void balloon()
{
  int lineLength = 50;
  int diameter = 20;

  int column = int( random(width) );
  int row = int( random(height) );

  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

![](img/d1536b76dc9068b304a24b0563beff53_408_0.png)

第三次调用 balloon() 函数会产生第三个气球：

```
void setup()
{
  size(200, 200);

  balloon();
  balloon();

  balloon(); <--
}
         |
         v
void balloon()
{
  int lineLength = 50;
  int diameter = 20;

  int column = int( random(width) );
  int row = int( random(height) );

  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

![](img/d1536b76dc9068b304a24b0563beff53_409_0.png)

可以看到，因为 `setup()` 函数包含对 `balloon()` 函数的三次调用，所以每次运行此程序时，画布上都会绘制三个随机位置的气球。

生成多个气球的另一种方法是将对 `balloon()` 函数的单次调用包含在 `for` 语句中。然后，我们只需设置 `for` 语句标题中的循环条件，即可选择将绘制的气球数量（例如，五个）：

```
void setup()
{
  size(200, 200);
  for (int count = 1; count <= 5; count = count + 1)
  {
    balloon();
  }
}
```

```
void balloon()
{
  int lineLength = 50;
  int diameter = 20;
  int column = int( random(width) );
  int row = int( random(height) );
  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

现在，当我们运行程序时，每次执行 for 循环体（在此例中为五次），执行流程都会跳转到 balloon() 函数并从中返回，画布上每次都会绘制一个随机位置的气球。

![](img/d1536b76dc9068b304a24b0563beff53_410_0.png)

保存并关闭 Balloons 程序。

## 函数参数和实参

在本章迄今为止，我们定义的每个函数，其函数定义标题中都有一对空括号

```
void balloon()
```

以及在任何函数调用中

```
balloon();
```

但是，函数也可以定义为每次调用该函数时都需要传递一个或多个信息项。正如我们所学，此类必需的信息项称为 **参数**，而我们在调用此类函数时为满足这些要求所提供的信息项称为 **实参**。

### 示例：向函数添加参数

让我们回到 BalloonDraw 程序。目前，气球的直径是在 balloon() 函数内部使用赋值语句和局部变量指定的：

```
void setup()
{
  size(200, 200);

  balloon();
}

void balloon()
{
  int lineLength = 50;
  int diameter = 20;

  int column = int( random(width) );
  int row = int( random(height) );

  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

与其让圆的直径固定为 20 像素，不如修改我们的 balloon() 函数，使其绘制我们指定的任意直径的气球。为此，我们需要为 balloon() 函数定义一个参数变量，以便在每次调用此函数时，可以将所需的直径作为实参传递给 balloon() 函数。

众所周知，用一对括号括起来的参数列表，是我们在函数标题中指定的信息项之一。目前，balloon() 函数的标题中未声明任何参数：

```
void balloon()
```

声明参数变量与定义任何其他变量类似：首先指定变量的类型，然后指定其名称。但是，在声明参数变量时，我们将此声明放在函数标题内。

因此，要向 balloon() 函数的标题添加直径参数，我们编写

```
void balloon(int diameter)
```

现在我们有一个名为 diameter 的参数变量，它将用于存储每次调用 balloon() 函数时需要传递给该函数的直径实参值的副本。

参数变量是一个局部变量。因此，参数变量的作用域是只能在函数内部使用。这意味着，我们只能在 balloon() 函数内部使用此参数变量 diameter。请注意，在我们声明并初始化 diameter 变量的语句中，现在出现了下划线：

```
int diameter = 20;
```

并且在消息区域中出现了一条错误消息：

Duplicate local variable diameter

正如这条错误消息所指示的，我们现在在同一个函数内声明了两个名为 diameter 的局部变量：

```
void balloon(int diameter)
{
    int lineLength = 50;
    int diameter = 20;

    int column = int( random(width) );
    int row = int( random(height) );

    line(column, row, column, row + lineLength);
    fill(255, 0, 0);
    ellipse(column, row, diameter, diameter);
}
```

我们可以删除 balloon() 函数体中声明并初始化 diameter 变量的语句：

```
int diameter = 20;
```

我们不再需要此语句，因为我们不再每次都将直径变量赋予相同的特定值 20，而是每次调用 balloon() 函数时都将为直径变量提供一个作为实参的值。因此，我们的程序现在是

```
void balloon(int diameter)
{
    int lineLength = 50;

    int column = int( random(width) );
    int row = int( random(height) );

    line( column, row, column, row + lineLength );
    fill( 255, 0, 0 );
    ellipse( column, row, diameter, diameter );
}
```

保存 BalloonDraw 程序。我们将在下一节中继续使用它。

### 向函数提供实参

返回 BalloonDraw 程序。如您可能已注意到，setup() 函数中对 balloon() 函数的调用现在出现了下划线：

```
void setup()
{
    size(200, 200);

    balloon();
}
```

并且消息区域中显示的相应错误消息为：

The function balloon() expects parameters like "balloon(int)"

我们现在看到这条错误消息，是因为我们向 balloon() 函数添加了一个名为 diameter 的参数变量。这意味着，从现在起，每次调用 balloon() 函数时，都必须提供一个要赋给该参数变量的实参值。在函数调用中提供的实参列表，必须始终以三种方式与函数定义中的参数列表匹配：

- 1) 实参的数量必须与参数的数量相同。
- 2) 实参的顺序必须与参数的顺序匹配。
- 3) 每个实参的类型必须与相应参数的类型匹配。

