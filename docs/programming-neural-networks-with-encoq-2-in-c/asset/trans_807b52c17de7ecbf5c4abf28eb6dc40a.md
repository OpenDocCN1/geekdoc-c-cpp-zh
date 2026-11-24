

public const int WIDTH = 10;

private IExampleInterface app;

public String[][] PATTERN = {
new String[WIDTH] {
" O O O O O ",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O " },

new String[WIDTH] {
" O O O O O ",
" O O O O O",
" O O O O ",
" O O O O ",
" O O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O " },

new String[WIDTH] {
"#####",
"#####",
"#####",
"#####",
"#####",
"#####",
" OOOO",
" OOOO",
" OOOO",
" OOOO",
" OOOO " },

new String[WIDTH] {
" O O O O ",
" O O O O ",
" O O O O ",
" O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
},
};

public String[][] PATTERN2 = {
new String[WIDTH] {
"",
"",
"",
"",
"",
"",
"",
"",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
},
new String[WIDTH] {
"OOO O O",
" O O O O",
" O O O O",
" OOO O ",
"OO O OOO",
"O O OOO O",
"O O O O O",
"O O O O O",
"O O O O O",
" O O O O ",
" O O OOO ",
},
new String[WIDTH] {
"OOOOO ",
"O   O OOO   ",
"O   O O O   ",
"O   O O O   ",
"OOOOO   O   ",
"   O   OOOOO",
"   OOO   O   ",
"   O   O   O",
"   O   O   O",
"   OOO   OOO"
},
new String[WIDTH] {
"O   OOO   O",
"OO   OOO   ",
"OOO   OOOO ",
"OOOO   OOOO",
"   OOOO   O",
"   OOO   OO",
"   O   OOO ",
"   O   OOO ",
"   OOO   O ",
"   OOO   OOO"
},
new String[WIDTH] {
"OOOOOOOOOOO",
"O   O   O   ",
"O   O   O   ",
"O   O   O   ",
"O   O   O   ",
"O   OO   O   ",
"O   O   O   ",
"O   O   O   ",
"O   O   O   ",
"OOOOOOOOOOO"
} };

public BiPolarNeuralData ConvertPattern(
String[][] data, int index)
{
int resultIndex = 0;
BiPolarNeuralData result =
new BiPolarNeuralData(WIDTH * HEIGHT);
for (int row = 0; row < HEIGHT; row++)
{
for (int col = 0; col < WIDTH; col++)
{
char ch = data[index][row][col];
result.SetBoolean(resultIndex++, ch == 'O');
}
}
return result;
}

public void Display(
    BiPolarNeuralData pattern1, BiPolarNeuralData pattern2)
{
    int index1 = 0;
    int index2 = 0;

    for (int row = 0; row < HEIGHT; row++)
    {
        StringBuilder line = new StringBuilder();

        for (int col = 0; col < WIDTH; col++)
        {
            if (pattern1.GetBoolean(index1++))
                line.Append('O');
            else
                line.Append(' ');
        }

        line.Append(" -> ");

        for (int col = 0; col < WIDTH; col++)
        {
            if (pattern2.GetBoolean(index2++))
                line.Append('O');
            else
                line.Append(' ');
        }

        Console.WriteLine(line.ToString());
    }
}

public void Evaluate(BasicNetwork hopfield,
    String[][] pattern)
{
    HopfieldLogic hopfieldLogic =
        (HopfieldLogic)hopfield.Logic;

    for (int i = 0; i < pattern.Length; i++)
    {
        BiPolarNeuralData pattern1 = ConvertPattern(pattern, i);
        hopfieldLogic.CurrentState = pattern1;
        int cycles = hopfieldLogic.RunUntilStable(100);
        BiPolarNeuralData pattern2 =
        (BiPolarNeuralData)hopfieldLogic.CurrentState;
        Console.WriteLine("Cycles until stable(max 100): "
        + cycles + ", result=");
        Display(pattern1, pattern2);
        Console.WriteLine("-----------------------------------");
    }
}

public void Execute(IExampleInterface app)
{
this.app = app;
HopfieldPattern pattern = new HopfieldPattern();
pattern.InputNeurons = WIDTH * HEIGHT;
BasicNetwork hopfield = pattern.Generate();
HopfieldLogic hopfieldLogic =
(HopfieldLogic)hopfield.Logic;
for (int i = 0; i < PATTERN.Length; i++)
{
hopfieldLogic.AddPattern(ConvertPattern(PATTERN, i));
}
Evaluate(hopfield, PATTERN);
Evaluate(hopfield, PATTERN2);
}

Hopfield示例首先通过创建一个**霍普菲尔德模式**类。模式类允许自动构建常见类型的神经网络。您只需提供希望创建的神经网络类型的参数，模式将负责设置层、突触、参数和标签。

```
HopfieldPattern pattern = new HopfieldPattern();
```

这个Hopfield神经网络将用于识别图形模式。这些图形模式映射到网格上。输入神经元的数量将是网格中的单元格总数。即宽度乘以高度。

```
pattern.InputNeurons = WIDTH * HEIGHT;
```

Hopfield模式所需的输入非常少，仅需输入神经元的数量。其他模式将需要更多参数。既然**霍普菲尔德模式**已获得所需的一切，即可调用**生成**方法来创建神经网络。

```
BasicNetwork hopfield = pattern.Generate();
```

获取Hopfield网络的逻辑对象。

```
HopfieldLogic hopfieldLogic = (HopfieldLogic)hopfield.Logic;
```

逻辑类用于添加神经网络将要训练的模式。这与上一节中看到的训练类似，只不过对于简单的Hopfield神经网络来说，速度快得多。

```
for (int i = 0; i < PATTERN.Length; i++) {
    hopfieldLogic.AddPattern(ConvertPattern(PATTERN, i));
}
```

既然网络已被"训练"，我们将对其进行测试。就像上一节一样，我们将使用与训练时相同的数据来评估神经网络。

```
Evaluate(hopfield, PATTERN);
```

然而，除了网络已接触过的数据外，我们还将展示新数据。这些新数据是网络训练数据的失真图像。即使模式发生了失真，网络也应能够识别它们。

```
Evaluate(hopfield, PATTERN2);
```

以下显示了Hopfield神经网络的输出。如您所见，Hopfield神经网络首先接收其训练过的模式。Hopfield网络只是回显这些模式。接下来，Hopfield神经网络接收其训练过的模式的失真版本。如下面的代码片段所示，Hopfield神经网络仍能识别这些值。

```
Cycles until stable(max 100): 1, result=
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
```

```
Cycles until stable(max 100): 1, result=
OO OO OO -> OO OO OO
OO OO OO -> OO OO OO
  OO OO   ->   OO OO
OO OO OO -> OO OO OO
OO OO OO -> OO OO OO
  OO OO   ->   OO OO
OO OO OO -> OO OO OO
OO OO OO -> OO OO OO
```

```
Cycles until stable(max 100): 1, result=
OOOOOO -> OOOOOO
OOOOOO -> OOOOOO
OOOOOO -> OOOOOO
OOOOOO -> OOOOOO
OOOOOO -> OOOOOO
  OOOOOO   ->   OOOOOO
  OOOOOO   ->   OOOOOO
  OOOOOO   ->   OOOOOO
  OOOOOO   ->   OOOOOO
  OOOOOO   ->   OOOOOO
```

```
Cycles until stable(max 100): 1, result=
O O O O O -> O O O O O
O   O   O -> O   O   O
O O O O O -> O O O O O
O   O   O -> O   O   O
O   O   O -> O   O   O
O O O O O -> O O O O O
O   O   O -> O   O   O
O O O O O -> O O O O O
O   O   O ->   O   O
```

```
Cycles until stable(max 100): 1, result=
OOOOOOOOOO -> OOOOOOOOOO
```

```
Cycles until stable(max 100): 1, result=
O O O O O O -> O O O O O
O O O O O O O -> O O O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O O O -> O O O O O O O
O O O O O O O -> O O O O O O O
O O O O O O -> O O O O O O
OOOOOOOOOO -> OOOOOOOOOO
-> OOOOOOOOOO
```

```
Cycles until stable(max 100): 2, result=
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
```

-----------------------------------

```
Cycles until stable(max 100): 2, result=
OOO O O O O -> OO OO OO
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
OOOOOO -> OOOOOO
-> OOOOOO
-> OOOOOO
-> OOOOOO
-> OOOOOO
-> OOOOOO
```

-----------------------------------

```
Cycles until stable(max 100): 2, result=
OOOOO O O O -> OOOOO O O O
O O O O O O -> OOOOOO
O O O O O O -> OOOOOO
O O O O O O -> OOOOOO
O O O O O O -> OOOOOO
OOOOOO -> OOOOOO
-> OOOOOO
OOO O O O -> OOOOOO
OOO O O O -> OOOOOO
OOO O O O -> OOOOOO
OOO O O O -> OOOOOO
OOOOOO -> OOOOOO
```

