

接下来，我们将添加语句，随机选取一个像素列号和一个像素行号，并将它们分配给相应的变量：

```
size(200, 200);
rect(0, 0, 180, 180);

int column;
int row;

column = 0;
row = 0;

column = int( random(width) );
row = int( random(height) );
```

我们还将添加一条语句来显示所选的像素行和像素列：

```
size(200, 200);
rect(0, 0, 180, 180);

int column;
int row;

column = 0;
row = 0;

column = int( random(width) );
row = int( random(height) );
println("Column: " + column + " Row: " + row);
```

我们还将添加两条语句，将填充颜色设置为黑色，并在选定的像素位置绘制一个小圆：

```
size(200, 200);
rect(0, 0, 180, 180);

int column;
int row;

column = 0;
row = 0;

column = int( random(width) );
row = int( random(height) );
println("Column: " + column + " Row: " + row);
```

```
fill(0, 0, 0);
ellipse(column, row, 10, 10);
```

当我们运行此程序时，一个圆会在画布上的随机位置绘制，

![](img/d1536b76dc9068b304a24b0563beff53_298_0.png)

其像素列和像素行会在控制台中显示：

```
Column: 96 Row: 53
```

现在，让我们使用while循环，以便在画布上反复绘制圆，直到圆的像素位置超出正方形目标。为此，我们需要将while语句包围在选取随机像素位置并绘制圆的四条语句周围：

```
size(200, 200);
rect(0, 0, 180, 180);

int column;
int row;

column = 0;
row = 0;

while ( )
{
    column = int( random(width) );
    row = int( random(height) );
    println("Column: " + column + " Row: " + row );

    fill(0, 0, 0);
    ellipse(column, row, 10, 10);
}
```

我们应该在while语句中使用什么作为循环条件？因为正方形的边长为180，球的半径为5，且180 + 5等于185，只要球的像素列位置小于185，我们就认为球正在接触目标，

![](img/d1536b76dc9068b304a24b0563beff53_299_0.png)

且球的像素行位置也小于185：

![](img/d1536b76dc9068b304a24b0563beff53_299_1.png)

因此，我们的循环条件可以是

```
(column < 185) && (row < 185)
```

添加此循环条件后，我们的程序现在如下

```
size(200, 200);
rect(0, 0, 180, 180);

int column;
int row;

column = 0;
row = 0;

while ( (column < 185) && (row < 185) )
{
    column = int( random(width) );
    row = int( random(height) );
    println("Column: " + column + " Row: " + row );
    fill(0, 0, 0);
    ellipse(column, row, 10, 10);
}
```

当我们运行此程序时，只要球至少部分接触目标，就会反复抛出球。但是，一旦某个球完全未击中目标，游戏就结束：

![](img/d1536b76dc9068b304a24b0563beff53_300_0.png)

我们的while循环条件包含一个AND操作（&&），它指定像素列和像素行都必须小于185，循环才会重复。因此，当像素列或像素行大于或等于185时，循环将停止重复。在我们程序的当前示例运行中，控制台输出显示，最后一个圆的像素行不小于185，这导致循环停止：

```
Column: 108 Row: 111
Column: 27 Row: 105
Column: 19 Row: 120
Column: 8 Row: 191
```

也可能是像素列不小于185。这也会导致循环停止，如下面的示例运行所示：

![](img/d1536b76dc9068b304a24b0563beff53_300_1.png)

```
Column: 25 Row: 97
Column: 142 Row: 136
Column: 189 Row: 105
```

也可能是最后绘制的圆的像素列和像素行 _都_ 大于或等于185，如我们程序的这个示例运行所示：

![](img/d1536b76dc9068b304a24b0563beff53_301_0.png)

```
Column: 61 Row: 16
Column: 18 Row: 89
Column: 16 Row: 172
Column: 188 Row: 190
```

在这种情况下，我们条件中由逻辑AND（`&&`）操作连接的 _两个_ 条件都为假。

```
while ( (column < 185) && (row < 185) )
```

但是，请记住，当两个条件由逻辑AND（`&&`）操作连接时，_两个_ 条件都必须求值为 `true`，`&&` 操作的结果才为 `true`。因此，一旦第一个条件被证明为假，`&&` 操作的结果就不可能再为 `true`。事实上，Processing 不会费心去求值第二个条件。

```
while ( (column < 185) && (row < 185) )
```

这是Processing对多个条件进行 **短路求值** 的另一个示例。

让我们添加一个变量来跟踪抛出的球的数量，直到有一个球未击中目标。

```
int score;
```

我们还将此变量初始化为零：

```
score = 0;
```

我们还将在while语句后添加对println()函数的调用，以显示最终得分，显示抛出的球的数量。

```
println("Score: " + score);
```

每次抛出球时，我们如何增加score变量？为此，我们在while语句的主体中添加以下语句：

```
score = score + 1;
```

我们的程序现在如下

```
size(200, 200);
rect(0, 0, 180, 180);

int column;
int row;
int score;

column = 0;
row = 0;
score = 0;

while ( (column < 185) && (row < 185) )
{
    column = int( random(height) );
    row = int( random(width) );
    println("Column: " + column + " Row: " + row);

    fill(0, 0, 0);
    ellipse(row, column, 10, 10);

    score = score + 1;
}

println("Score: " + score);
```

我们在while语句主体中添加的赋值语句有些不同寻常，因为它在赋值运算符（=）的两边都有相同的变量名。

![](img/d1536b76dc9068b304a24b0563beff53_302_0.png)

因此，让我们仔细看看这个赋值语句。请记住，每当我们在赋值运算符（=）的右侧有一个表达式时，右侧的这个表达式总是首先被求值。

```
score = [score + 1];
```

出于这个原因，如果您觉得这样会使这个赋值语句更容易理解，您可能希望在赋值运算符右侧的表达式周围加上一对括号：

```
score = (score + 1);
```

在这种情况下，右侧表达式的求值从检索当前存储在 `score` 变量中的值的副本开始。最初，存储在 `score` 中的值为零，因此我们可以将其可视化为

![](img/d1536b76dc9068b304a24b0563beff53_303_0.png)

然后可以将此检索到的值用于加法操作。我们可以将此操作可视化为

![](img/d1536b76dc9068b304a24b0563beff53_303_1.png)

执行此加法操作后，结果为1。我们可以将此加法的结果可视化为

![](img/d1536b76dc9068b304a24b0563beff53_303_2.png)

一如既往，当赋值语句右侧的求值完成后，结果会存储在赋值运算符左侧的变量中。因此，在这种情况下，现在存储在 `score` 变量中的新值为1。我们可以将此赋值操作可视化为

![](img/d1536b76dc9068b304a24b0563beff53_303_3.png)

因此，`score` 变量中的值已增加1。每次执行 `while` 语句主体中的语句时，都会重复将 `score` 变量的值增加1的操作。例如，如果 `while` 语句的主体被执行第二次，我们可以可视化赋值语句右侧表达式求值的步骤为

```
score = score + 1;
```

```
score = score + 1;
```

```
score = score + 1;
```

每次，当赋值运算符右侧表达式的求值完成后，结果会存储在左侧的变量中。我们可以将此赋值操作可视化为

```
score = score + 1;
```

因此，每次while循环重复时，`score` 的值都会增加1。结果，我们能够 `count` 抛出的球的数量。

与之前一样，当我们运行此程序时，球会被抛出，直到有一个球完全未击中目标：

![](img/d1536b76dc9068b304a24b0563beff53_304_0.png)

每个球的像素列和像素行仍在控制台中显示。此外，显示抛出球总数的得分现在也在控制台中显示：

```
Column: 107 Row: 76
Column: 12 Row: 155
Column: 102 Row: 192
Score: 3
```

保存并关闭此 BallTarget 程序。*

