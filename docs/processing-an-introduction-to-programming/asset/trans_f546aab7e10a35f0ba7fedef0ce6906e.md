

size(200, 200);
int diameter;
diameter = int( random(5, width) );
println("Diameter: " + diameter);
if (diameter > (width / 2) )
{
fill(255, 0, 0); // fill red
}
ellipse(width / 2, height / 2, diameter, diameter);

现在，当我们运行程序时，如果选择的直径为，例如，

**直径：137**

那么所选直径 *大于* 画布宽度的一半（即，大于 100 像素），并且我们的 if 语句中的条件为真。因此，我们对 fill() 函数的调用被执行，将绘制的圆的填充颜色设置为红色：

![](img/d1536b76dc9068b304a24b0563beff53_227_0.png)

另一方面，如果所选直径为，例如，

**直径：15**

那么所选直径 *不大于* 画布宽度的一半（即，小于或等于 100 像素），并且我们的 if 语句中的条件为假。因此，我们对 fill() 函数的调用 *不* 被执行，所以绘制的圆具有默认填充颜色，白色：

![](img/d1536b76dc9068b304a24b0563beff53_227_1.png)

我们可以使用以下流程图来可视化此 if 语句的逻辑：

![](img/d1536b76dc9068b304a24b0563beff53_228_0.png)

保存此 RandomDiameter 程序。我们将在本章后面返回到它。

## if-else 语句

我们已经看到，if 语句允许我们指定一个条件，并且仅在该条件为真时执行某些单独的操作。if-else 语句还允许我们指定在替代场景下我们希望执行的操作：即当我们的条件不为真而是为假时。

if-else 语句的基本结构通常是

```
if (condition)
{
    Statement(s) to perform if the condition is true
}
else
{
    Statement(s) to perform if the condition is false
}
```

这是一个单个的 Processing 语句，现在有两个子句：一个 if 子句和一个 else 子句。

让我们回到我们在模拟掷骰子示例中使用的 if 语句，我们创建了 Roll 程序。该程序目前包含以下内容：

```
int roll;
roll = int( random(1, 7) );
println("Roll: " + roll);

if (roll == 6)
{
    println("You won!");
}
```

当 roll 的值等于 6 时，此 if 语句的条件为真。否则，roll 的值等于 1、2、3、4 或 5，条件为假。

| 条件 | 结果 |
|------|------|
| roll == 6 | 真 |
| roll ≠ 6 | 假 |

目前，当我们运行程序时，仅当掷出 6 时才会显示宣布玩家获胜的消息：

```
Roll: 6
You won!
```

否则，掷出的是 1、2、3、4 或 5，玩家输了。但是，在这种情况下，掷出后不会显示任何消息：

```
Roll: 2
```

当玩家输掉时，我们也应该在掷出后显示一条消息。为此，我们将添加一个 else 子句：

```
int roll;
roll = int( random(1, 7) );
println("Roll: " + roll);

if (roll == 6)
{
    println("You won!");
}
else
{
}
```

else 子句指定在条件为假时将执行的替代操作。在我们当前的程序中，我们希望显示一条指示玩家输了的消息。因此，我们的 else 子句可以是

```
else
{
  println("Sorry, you lost.");
}
```

现在，当我们运行程序时，掷出 6 时程序显示与之前相同的消息：

```
Roll: 6
You won!
```

但是，由于我们添加了 else 子句，当掷出的不是 6 时，也会显示一条指示玩家输了的消息。例如，

```
Roll: 1
Sorry, you lost.
```

总结一下，if 子句指定在条件为真时要执行的语句

```
if (roll == 6)
{
  println("You won!");
}
else
{
  println("Sorry, you lost.");
}
```

而 else 子句指定在条件为假时要执行的语句：

```
if (roll == 6)
{
  println("You won!");
}
else
{
  println("Sorry, you lost.");
}
```

我们可以使用以下流程图来可视化此 if-else 语句的逻辑：

![](img/d1536b76dc9068b304a24b0563beff53_230_0.png)

在使用 if-else 语句时，您可能会发现将 else 理解为“否则”很有用：“如果条件为真，则执行这些操作；否则，执行这些其他操作。”

保存 Roll 程序。我们将在本章后面返回到它。

## 使用 if-else 语句：分类年龄

选择 文件 > 新建 以启动新程序。将此程序保存为 Ages。

![](img/d1536b76dc9068b304a24b0563beff53_231_0.png)

将以下语句输入此程序：

```
int age;
age = int( random(1, 30) );
println("Age: " + age);
```

当我们运行此程序时，我们看到控制台中显示了一个从 1 到 29 的随机选择的整数年龄：

年龄：23

现在，假设我们希望根据所选年龄是成年人的年龄还是未成年人的年龄来对其进行分类。本质上，我们在问这个问题：

> “年龄是 18 岁或以上吗？”

如果答案是肯定的，则该年龄被归类为成年人的年龄。否则，答案是否定的，该年龄被归类为未成年人的年龄。我们可以在程序中使用以下 if-else 语句来创建提出此问题的逻辑：

```
int age;
age = int( random(1, 30) );
println("Age: " + age);

if ( age >= 18)
{
    println("Adult");
}
else
{
    println("Minor");
}
```

我们可以使用以下流程图来可视化此 if-else 语句的逻辑：

![](img/d1536b76dc9068b304a24b0563beff53_232_0.png)

当我们运行此程序时，我们从控制台输出中看到，所选年龄现在被正确归类为成年人的年龄，

```
Age: 27
Adult
```

或未成年人的年龄，

```
Age: 2
Minor
```

保存 Ages 程序。我们将在本章后面返回到它。

## 使用 if-else 语句：图形示例

让我们回到 RandomDiameter 程序。目前，此程序中的 if 语句仅在随机选择的直径大于画布宽度的一半时才将填充颜色设置为红色：

```
size(200, 200);

int diameter;
diameter = int( random(5, width) );
println("Diameter: " + diameter);

if (diameter > (width / 2) )
{
fill(255, 0, 0);
}

ellipse(width / 2, height / 2, diameter, diameter);
```

否则，如果所选直径不大于画布宽度的一半（即，不大于 100 像素），

```
Diameter: 67
```

那么绘制的圆的填充颜色是白色，即 Processing 的默认填充颜色：

![](img/d1536b76dc9068b304a24b0563beff53_233_0.png)

让我们添加一个 `else` 子句，以便每当随机选择的直径不大于画布宽度的一半时，填充颜色设置为蓝色而不是默认填充颜色白色。再次，我们可以将此条件逻辑可视化为流程图：

![](img/d1536b76dc9068b304a24b0563beff53_233_1.png)

我们将把程序更改为

```
size(200, 200);

int diameter;
diameter = int( random(5, width) );
println("Diameter: " + diameter);

if (diameter > (width / 2) )
{
  fill(255, 0, 0);
}
else
{
  fill(0, 0, 255);
}

ellipse(width / 2, height / 2, diameter, diameter);
```

当我们运行此修改后的程序，如果所选直径 *大于* 画布宽度的一半（即，大于 100 像素），

直径：177

那么，与之前一样，绘制的圆的填充颜色是红色：

![](img/d1536b76dc9068b304a24b0563beff53_233_2.png)

但是，如果所选直径不大于画布宽度的一半（即，不大于 100 像素），

```
Diameter: 66
```

那么，改为执行 else 子句，将绘制的圆的填充颜色设置为蓝色：

![](img/d1536b76dc9068b304a24b0563beff53_234_0.png)

在我们当前的程序中，让我们也使用行尾注释来澄清所选的填充颜色。

```
if (diameter > (width / 2) )
{
  fill(255, 0, 0);   // red
}
else
{
  fill(0, 0, 255);   // blue
}
```

请记住，我们可以添加这样的注释，因为从两个斜杠（//）到行尾的任何内容在运行程序时都会被 Processing 忽略。

```
fill (255, 0, 0); // red ← ignored by Processing
```

保存并关闭 RandomDiameter 程序。

## if-else-if-else 语句

有时，我们可能希望使用 if 语句提供的另一个选项：else if 子句。if-else-if-else 语句允许我们测试多个互斥条件。换句话说，在任何给定时间，只有一个条件会为真。if-else-if-else 语句的最简单形式是

```
if (condition-1)
{
  Statement(s) to perform if condition-1 is true
}
```

