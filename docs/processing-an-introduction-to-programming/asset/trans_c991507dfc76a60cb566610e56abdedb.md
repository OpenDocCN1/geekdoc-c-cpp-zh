

## 使用 if-else-if-else 语句：角度的类型

角度有时按以下五种类型分类：

![](img/d1536b76dc9068b304a24b0563beff53_249_0.png)

| 角度类型 | 描述 |
|---|---|
| 锐角 | 小于 90° |
| 直角 | 正好 90° |
| 钝角 | 大于 90° 但小于 180° |
| 平角 | 正好 180° |
| 优角 | 大于 180° |

让我们编写一个程序来绘制并将角度分类为这些类型之一。返回第 3 章中的 DrawAngle 程序。选择文件 > 另存为，并将此程序另存为 AngleTypes。

![](img/d1536b76dc9068b304a24b0563beff53_249_1.png)

我们当前版本的程序是

```
import static javax.swing.JOptionPane.*;
size(200, 200);
int degrees;
degrees = int( showInputDialog("Enter angle in degrees:" ) );
println("angle: " + degrees + char(176));
noFill();
strokeWeight(3);
arc(width / 2, height / 2, 150, 150, -radians(degrees), 0, PIE);
stroke(255, 255, 255);
arc(width / 2, height / 2, 150, 150, -radians(degrees), 0);
```

当我们运行此程序时，用户输入以度为单位的角度度量：

![](img/d1536b76dc9068b304a24b0563beff53_249_2.png)

此条目在控制台中显示回给用户，

角度: 60°

并且此角度的表示在画布上绘制：

![](img/d1536b76dc9068b304a24b0563beff53_250_0.png)

现在，让我们添加一个 if-else-if-else 语句来识别输入的角度类型：

```
import static javax.swing.JOptionPane.*;
size(200, 200);

int degrees;
degrees = int( showInputDialog("Enter angle in degrees:" ) );
println("angle: " + degrees + char(176));

noFill();
strokeWeight(3);
arc(width / 2, height / 2, 150, 150, -radians(degrees), 0, PIE);

stroke(255, 255, 255);
arc(width / 2, height / 2, 150, 150, -radians(degrees), 0);

if (degrees < 90)
{
    println("acute angle");
}

else if (degrees == 90)
{
    println("right angle");
}

else if (degrees < 180)
{
    println("obtuse angle");
}

else if (degrees == 180)
{
    println("straight angle");
}

else // greater than 180
{
    println("reflex angle");
}
```

我们可以将此 if-else-if-else 语句的逻辑可视化为以下流程图：

![](img/d1536b76dc9068b304a24b0563beff53_251_0.png)

当我们运行此程序时，用户输入一个角度：

![](img/d1536b76dc9068b304a24b0563beff53_251_1.png)

此角度的表示在画布上绘制：

![](img/d1536b76dc9068b304a24b0563beff53_251_2.png)

但是，现在，不仅角度的度量，而且其类型也在控制台中显示：

```
angle: 135°
obtuse angle
```

保存并关闭 AngleTypes 程序。

## 逻辑运算：AND (&&), OR (||)

回顾一下，条件是所谓布尔表达式的一个示例，因为它始终求值为真或假。

在 Processing 中，我们可以将布尔表达式组合在一起，形成所谓的复合布尔表达式。我们可以使用两个逻辑运算符来实现这一点：

- 1) && 逻辑 AND 运算符
- 2) || 逻辑 OR 运算符

## 使用逻辑 AND (&&)：掷两个骰子

给定两个条件，我们可以使用 && 运算符将它们连接起来，要求两者都为真，该运算符表示逻辑 AND 操作。作为逻辑 AND (&&) 操作的示例，让我们修改我们的 Roll 程序，以便我们可以掷一对骰子。返回到 Roll 程序。选择文件 > 另存为，并将此程序保存为 RollDouble。

![](img/d1536b76dc9068b304a24b0563beff53_252_0.png)

我们将首先将 roll 变量重命名为 roll1，并相应地更新控制台输出：

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

if ( roll1 == 6)
{
  println("You won!");
}
else
{
  println("Sorry, you lost.");
}
```

我们将使用复制和粘贴来复制前三行代码。接下来，我们将重复代码行中的 roll1 变量重命名为 roll2，并相应地更新控制台输出，以便我们的程序现在如下：

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

int roll2;
roll2 = int( random(1, 7) );
println("Roll 2: " + roll2);
if ( roll1 == 6)
{
println("You won!");
}
else
{
println("Sorry, you lost.");
}
```

现在，当我们运行此程序时，两个骰子的点数将输出到控制台：

```
Roll 1: 5
Roll 2: 4
```

接下来，假设我们希望当两个骰子的点数都是 6 时玩家获胜。为此，我们可以使用由逻辑 AND 操作连接的两个条件：

```
(roll1 == 6) && (roll2 == 6)
```

![](img/d1536b76dc9068b304a24b0563beff53_253_0.png)

因此，我们的程序可以修改为

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

int roll2;
roll2 = int( random(1, 7) );
println("Roll 2: " + roll2);

if ( (roll1 == 6) && (roll2 == 6) )
{
println("You won!");
}
else
{
println("Sorry, you lost.");
}
```

当我们运行程序且两个骰子都不是 6 时，玩家输。例如：

![](img/d1536b76dc9068b304a24b0563beff53_254_0.png)

```
Roll 1: 5
Roll 2: 4
Sorry, you lost.
```

当我们运行程序且只有一个骰子是 6 时，玩家输。示例

![](img/d1536b76dc9068b304a24b0563beff53_254_1.png)

```
Roll 1: 2
Roll 2: 6
Sorry, you lost.
```

![](img/d1536b76dc9068b304a24b0563beff53_254_2.png)

```
Roll 1: 6
Roll 2: 3
Sorry, you lost.
```

但是，当两个骰子都是 6 时，玩家赢：

![](img/d1536b76dc9068b304a24b0563beff53_254_3.png)

```
Roll 1: 6
Roll 2: 6
You won!
```

在逻辑 AND (&&) 操作中，两个条件都必须为真，整个复合布尔表达式才为真。

保存 RollDouble 程序。我们将在本章后面返回到它。

## 使用逻辑 OR (||)：掷一个骰子

我们还可以通过使用 "||" 运算符表示的逻辑 OR 操作将两个条件连接起来来创建复合布尔表达式。这样做时，我们要求两个条件中至少有一个为真。让我们通过一个逻辑 OR 操作的示例来学习。返回到 Roll 程序。选择文件 > 另存为，并将此程序保存为 RollOneOrSix。

![](img/d1536b76dc9068b304a24b0563beff53_254_4.png)

此程序模拟掷一个骰子。目前，只有掷出 6 时玩家才获胜。但是，如果我们希望掷出 1 或 6 时玩家获胜，该怎么办？

![](img/d1536b76dc9068b304a24b0563beff53_254_5.png)

为此，我们可以编写以下内容：

```
int roll;
roll = int( random(1, 7) );
println("Roll: " + roll);

if ( (roll == 1) || (roll == 6) )
{
  println("You won!");
}
else
{
  println("Sorry, you lost.");
}
```

现在，如果掷出 1，玩家获胜：

![](img/d1536b76dc9068b304a24b0563beff53_255_0.png)

掷出: 1
你赢了！

但是，如果掷出 6，玩家也获胜：

![](img/d1536b76dc9068b304a24b0563beff53_255_1.png)

掷出: 6
你赢了！

否则，玩家输，例如，

![](img/d1536b76dc9068b304a24b0563beff53_255_2.png)

掷出: 5
抱歉，你输了。

保存并关闭此 RollOneOrSix 程序。我们将在本章后面返回到它。

## 逻辑 OR (||) 示例：掷两个骰子

这是使用逻辑 OR 操作的另一个示例。返回到 RollDouble 程序。选择文件 > 另存为，并将此程序保存为 Roll1Six。

![](img/d1536b76dc9068b304a24b0563beff53_255_3.png)

在此程序的当前版本中，只有当两个骰子的点数都是 6 时，玩家才获胜：

![](img/d1536b76dc9068b304a24b0563beff53_255_4.png)

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

int roll2;
roll2 = int( random(1, 7) );
println("Roll 2: " + roll2);
if ( (roll1 == 6) && (roll2 == 6) )
  println("You won!");
else
{
  println("Sorry, you lost.");
}
```

假设我们希望只要两个骰子中有一个掷出 6，玩家就获胜。

![](img/d1536b76dc9068b304a24b0563beff53_256_0.png)

为此，我们可以用逻辑 OR (||) 连接两个条件：

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

int roll2;
roll2 = int( random(1, 7) );
println("Roll 2: " + roll2);
if ( (roll1 == 6) || (roll2 == 6) )
  println("You won!");
else
{
  println("Sorry, you lost.");
}
```

现在，当我们运行程序且两个骰子都不是 6 时，玩家输。例如：

![](img/d1536b76dc9068b304a24b0563beff53_256_1.png)

```
Roll 1: 5
Roll 2: 4
Sorry, you lost.
```

