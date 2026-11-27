

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_405_0.png)

图 12.40. 带有对象名称标注的空气密度用户窗体。

接下来是创建用户窗体及其相应的事件处理程序。我们将从空气密度用户窗体开始。如图 12.40 所示。在为对象创建特定名称的情况下，这些名称已在图形边缘标注。

要计算湿空气的密度，我们以如下方式使用理想气体定律：

$$
\frac{n}{V} = \frac{m}{MW \cdot V} = \frac{\rho}{MW} = \frac{P}{RT} \Rightarrow \rho = \frac{P \cdot MW}{RT}
$$ (12.7)

该公式适用于单一组分（或成分恒定且平均分子量固定的干空气）。当考虑水蒸气时，公式修改为

$$
\rho = \frac{P_a \cdot MW_a}{RT} + \frac{P_w \cdot MW_w}{RT}
$$ (12.8)

其中
\(P_a\) = 干空气的分压
\(P_w\) = 水蒸气的分压

水蒸气的分压为

$P_v = Rh \cdot P_v^*$ (12.9)

其中

- Rh: 相对湿度，0 → 1
- Pv*: 温度 T 下水的蒸汽压

给定温度 T 下水的蒸汽压可根据第 8 章公式 8.35 中的 Antoine 方程计算：

$\log_{10}(P_v^*) = A - \frac{B}{C+T} \quad or \quad P_v^* = 10^{A - \frac{B}{C+T}}$ (12.10)

对于 T 以 °C 为单位、P 以 kPa 为单位，系数确定为

$A = 7.568, B = 1950.4, C = 250.98$ (12.11)

尚需确定的量是 $P_v^*$，它是 P 与 $P_v$ 之间的差值。

我们可以使用下面所示的计算密度事件处理程序中的这些关系。所有局部变量均在 Dim 语句中声明。只有一个结果变量，即密度 rho，它将在随后计算解的事件处理程序中需要。出于此原因，rho 将声明为 Public，并且是在模块中完成，而不是在事件处理程序中。

```vb
Option Explicit
Private Sub CompDens_Click()
Dim Press As Double
Dim P, T, Tabs, Rh, Pv, Pw, Pa, Mwa, Mww
Dim A, B, C, Rgas
A = 7.568: B = 1950.4: C = 250.98
Rgas = 8.3145 ' kPa*m^3/(K*kmol)
Mwa = 28.96: Mww = 18.02 ' kg/kmol
Press = Val(PressStr)
If kPa Then
P = Press
ElseIf atm Then
P = Press * 101.325
ElseIf mmHg Then
P = Press / 760 * 101.325
End If
Tmp = Val(TempStr)
If degC Then
T = Tmp
ElseIf degF Then
T = (Tmp - 32) / 1.8
End If
Tabs = T + 273.15
Rh = Val(HumStr) / 100
Pv = 10 ^ (A - B / (T + C))
Pw = Rh * Pv
Pa = P - Pw
rho = (Pa * Mwa + Pw * Mww) / Rgas / Tabs
dens = FormatNumber(rho, 2)
End Sub
```

为各常量变量赋值后，从用户窗体的文本框中获取压力、温度和湿度的值。由于这些是字符串量，因此使用内置的 Val 函数将其转换为数字。压力和温度条目有多重替代 If 语句，以处理相邻框架中单位的选择。If 条件使用选项按钮的名称，因为它们返回布尔结果。其余语句实现公式 12.8-12.10 以计算湿空气的密度并将其赋给 rho 变量（声明为 Public）。此外，结果以两位小数显示返回到用户窗体的 dens 文本框中。

空气密度用户窗体上的下一个事件处理程序与名为 ProjectileCalcs 的抛体计算命令按钮相关联。其目的是关闭当前用户窗体并使下一个窗体出现。其代码为

```vb
Private Sub ProjectileCalcs_Click()
    Projcalcs.Show vbModeless
    Projectcals.MultiPage1.Value = 0
    Unload AirDensity
    Set AirDensity = Nothing
End Sub
```

除了使用 Show 方法使抛体计算用户窗体出现外，还将多页对象设置为显示第一个选项卡（即左侧的选项卡）。之后，卸载 AirDensity 用户窗体，将其卸载并释放其内存。

AirDensity 用户窗体的最后一个事件处理程序与退出按钮相关。其代码简短而简单。通过将对象名称设置为 Nothing 来卸载 AirDensity 用户窗体并释放其内存。此外，为了确保电子表格显示返回到名为 Main 的工作表（启动按钮将位于该工作表），将选择该工作表。

```vb
Private Sub QuitDens_Click()
    Unload AirDensity
    Set AirDensity = Nothing
    Sheets("Main").Select
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_408_0.png)

图 12.41 使用空气密度用户窗体进行测试操作。

虽然我们尚未创建 ProjCalcs 用户窗体，但可以通过在项目的模块中创建启动宏来测试 AirDensity 用户窗体。此代码将为

```vb
Sub startup()
AirDensity.Show vbModeless
End Sub
```

然后添加标题为 Startup 的工作表按钮并将其链接到此宏。

图 12.41 说明了这一点，其中我们执行湿空气密度的计算，然后单击退出按钮。目前，我们不处理抛体计算按钮。如图所示，指定的条件为 100 kPa、30°C 和 60% 湿度，计算出的密度为 1.14 kg/m³。

在继续设计和编写抛体计算用户窗体之前，我们评论说空气密度用户窗体上的条目未受到错误值的保护。例如，我们不能接受负压力值（绝对压力值，而非表压）。事实上，我们需要防止用户将文本框条目留空。以下代码段对此进行处理。

```vb
Press = Val(PressStr)
If Press <= 0 Then
    MsgBox "Pressure must be > 0"
    Exit Sub
End If
```

```vb
Tmp = Val(TempStr)
If Tmp < -40 Then
    MsgBox "Temperature must be >= -40"
    Exit Sub
End If
```

```vb
Rh = Val(HumStr) / 100
If Rh < 0 Or Rh > 1 Then
    MsgBox "Humidity must be >= 0 and <= 100 %"
End If
```

每个段都会测试无效条目并显示纠正消息框。然后通过 Exit Sub 命令结束事件处理程序 Sub 的执行。这是以前 GoTo 技术的替代方案。然后用户可以单击消息框上的 OK 并进行必要的更正。请注意，空文本框的值为零，因此第三个测试会因零值而通过（即视为零湿度，干空气）。

接下来，我们进入抛体计算用户窗体的实现。在这里，我们利用 MultiPage 控件。图 12.42 说明了安装过程，包括添加第三页以匹配我们的设计。

用户窗体的名称为 ProjCalcs，其标题更改为抛体计算。当计算中有许多参数需要输入，并且可以整齐地组织在控件的不同选项卡上时，MultiPage 窗体非常有用。然后可以选择每个选项卡，并将其名称和标题自定义为应用程序。图 12.43 显示了添加了控件的第一个选项卡，并指示了与对象关联的名称。

请注意，选项卡名为 ProjSpecs，其标题更改为抛体。这里唯一的其他新元素是已安装并命名为 ShapeType 的 ListBox 控件。

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_409_0.png)

图 12.42 在用户窗体上安装 MultiPage 控件并添加选项卡。

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_410_0.png)

图 12.43 带有控件和关联名称的抛体选项卡。

图 12.44 显示了第二个选项卡及其控件和关联名称。选项卡名为 CondSpecs，其标题为条件。当然，这些名称是任意的，但它们被选择为将对象与所解决的问题相关联，而不是与 VBA 分配的默认名称相关联。在此，我们在几个名称后附加了 Str（表示字符串），以将它们与稍后在代码中使用的变量名称区分开来。

图 12.45 显示了 MultiPage 控件的第三个选项卡，其名称和标题均为结果。应用程序的大部分“工作”在 SolveModel 事件处理程序中进行。

在制定 MultiPage 控件及其选项卡后，我们回到抛体选项卡并处理 ListBox 控件。要使其正常工作，该控件需要一个引用

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_410_1.png)

图 12.44 带有控件和关联名称的条件选项卡。

