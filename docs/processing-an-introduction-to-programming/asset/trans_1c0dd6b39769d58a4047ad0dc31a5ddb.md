

值。像往常一样，我们将通过将返回值赋给一个变量来实现这一点。在这种情况下，我们将返回结果赋给 die 变量，替换对 int() 和 random() 函数的嵌套调用：

```
void setup()
{
  int die;
  die = roll();
  println(die);
}
```

如我们所学，将此返回结果存储在 die 变量中使我们能够进一步使用返回值——例如，在随后对 println() 函数的调用中：

```
void setup()
{
  int die;
  die = roll();
  println(die);
}
```

我们的完整程序现在是

```
void setup()
{
  int die;
  die = roll();
  println(die);
}

int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

当我们运行此程序时，我们看到一个 1 到 6 的值被输出到控制台：

让我们仔细跟踪当前程序中的执行流程。当我们运行程序时，setup() 函数会自动被调用，该函数体中的语句会被执行。我们 setup() 函数的第一条语句声明了我们的 die 变量：

```
void setup()
{
  int die;
  die = roll();
  println(die);
}
```

![](img/d1536b76dc9068b304a24b0563beff53_448_0.png)

setup() 函数中的第二条语句是一条赋值语句：

```
void setup()
{
  int die;
  die = roll();
  println(die);
}
```

请记住，在赋值语句中，赋值运算符（=）的右侧始终首先被求值。

`die = roll();`

在这个特定的赋值语句中，右侧包含对 roll() 函数的调用。因此，为了求值右侧，执行流程跳转到 roll() 函数。

```
void setup()
{
  int die;
  die = roll();
  println(die);
}
↳ int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

现在按顺序执行 roll() 函数体中的语句。在这个函数体的第一条语句中，声明了 int 变量 result：

```
int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

在这个函数体的第二条语句中，result 变量被赋予一个 1 到 6 的 int 值：

```
int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

roll() 函数的第三条也是最后一条语句是一条 return 语句：

```
int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

这条 return 语句导致执行流程立即返回到 setup() 函数中调用 roll() 函数的位置，并携带 result 变量中存储的值的副本（例如，5）。

```
void setup()
{
  int die;
  die = roll();
  println(die);
}
```

![](img/d1536b76dc9068b304a24b0563beff53_449_0.png)

```
int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

有了这个返回值，右侧的求值现在已完成。我们可以将此求值的结果可视化为

`die = 5;`

右侧求值完成后，现在可以执行赋值操作。我们可以将此赋值操作的结果可视化为

![](img/d1536b76dc9068b304a24b0563beff53_450_0.png)

接下来，setup() 函数中语句的执行现在继续进行下一条语句：

```
void setup()
{
  int die;
  die = roll();
  println(die);
}
```

作为这条语句的结果，存储在 die 变量中的值被输出到控制台：

5

已到达 setup() 函数体的末尾。因此，此程序的执行现已完成。

保存 RollingFunction 程序。我们将在下一节中继续使用它。

## 多个函数调用

返回到 RollingFunction 程序。选择 文件 > 另存为，并将此程序重新保存为 MoreRolling。

![](img/d1536b76dc9068b304a24b0563beff53_450_1.png)

假设我们想模拟掷两个骰子的动作。为此，我们可以在 setup() 函数中使用两个变量来存储每个骰子的值：

```
int die1;
int die2;
```

然后我们可以使用 roll() 函数为这两个变量中的每一个赋值：

```
die1 = roll();
die2 = roll();
```

之后，我们可以通过对 println() 函数的调用做出以下更改，在控制台中显示这两个变量的值：

```
println(die1 + " " + die2);
```

在对 setup() 函数做出这些更改后，我们的程序包含以下内容：

```
void setup()
{
  int die1;
  int die2;

  die1 = roll();
  die2 = roll();

  println(die1 + " " + die2);
}

int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

现在，每次运行程序时，roll() 函数被调用两次，每个骰子一次，两个骰子的值在控制台中显示：

2 6

假设我们想创建一个游戏，在其中反复掷这两个骰子直到骰子匹配。换句话说，我们希望只要两个骰子不匹配就继续掷骰子。为了实现这种重复，我们可以插入以下 do-while 语句：

```
void setup()
{
  int die1;
  int die2;

  do
  {
      die1 = roll();
      die2 = roll();
      println(die1 + " " + die2);
  }
  while (die1 != die2);
}

int roll()
{
    int result;
    result = int( random(1, 7) );
    return result;
}
```

现在，当我们运行此程序时，对 roll() 函数的两次调用会重复，直到返回的两个值相互匹配。结果，我们看到类似于以下的控制台输出：

```
1 3
6 2
2 6
3 5
2 1
4 4
```

保存并关闭此 MoreRolling 程序。

## 为返回值的函数添加参数

我们在第 7 章中学习了如何为 void 函数定义参数变量。我们可以遵循相同的步骤为返回值的函数定义参数变量。

例如，让我们回到我们模拟掷单个骰子的 RollingFunction 程序：

```
void setup()
{
    int die;
    die = roll();
    println(die);
}
```

```
int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

选择 文件 > 另存为，并将此程序重新保存为 ParameterRolling。

![](img/d1536b76dc9068b304a24b0563beff53_453_0.png)

像大富翁这样的游戏涉及掷多个骰子并仅使用骰子值的总和。让我们修改我们的 roll() 函数，以便它可以模拟这种多个骰子的掷骰，而无需多次调用此函数。为此，我们需要向 roll() 函数添加一个参数变量，以便在调用此函数时可以将骰子数量作为参数传递：

```
int roll(int numberOfDice)
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

为了使我们的 roll() 函数能够模拟掷指定数量的骰子，我们将让该函数模拟反复掷单个骰子该指定次数，并计算这些多次掷骰的总和。例如，要模拟掷三个不同的骰子，我们的 roll() 函数将改为模拟掷单个骰子三次，然后返回这三次掷骰的总和。

![](img/d1536b76dc9068b304a24b0563beff53_453_1.png)

为了使用 result 变量计算重复掷骰的运行总和，我们需要每次调用 roll() 函数时都将此变量初始化为零。我们可以在单独的语句中完成此操作：

```
int roll(int numberOfDice)
{
  int result;
  result = 0;
  result = int( random(1, 7) );
  return result;
}
```

然而，为了使代码更简洁，让我们在单个语句中声明并初始化 `result` 变量：

```
int roll(int numberOfDice)
{
    int result = 0;
    result = int( random(1, 7) );
    return result;
}
```

接下来，我们将插入一个 `for` 循环，以便我们模拟掷单个骰子的操作重复由 `numberOfDice` 参数变量指定的次数：

```
int roll(int numberOfDice)
{
    int result = 0;

    for (int count = 1; count <= numberOfDice; count = count + 1)
    {
        result = int( random(1, 7) );
    }

    return result;
}
```

在以前计算过运行总和的示例中，我们专门为此目的声明了一个变量。这样的总计变量必须在循环重复期间的值循环之前声明并初始化。每次执行循环体时，我们向此总计变量添加一个新金额，然后将此和作为总计变量的新值进行赋值。为了实现这一点，我们在循环体中插入具有以下形式的语句：

`total = total + amount;`

通过插入这种形式的语句，我们确保当循环停止重复时，总计变量确实包含正确的总和。

在这种情况下，我们将使用 `result` 变量来进行总计。每次 `for` 循环重复时我们要添加到运行总和的金额是生成的随机骰子值。因此，我们需要保持重复骰子掷骰运行总和的语句是

`result = result + int( random(1, 7) );`

