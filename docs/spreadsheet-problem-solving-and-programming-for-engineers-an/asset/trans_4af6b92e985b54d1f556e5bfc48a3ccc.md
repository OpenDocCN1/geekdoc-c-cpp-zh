

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_411_0.png)

图 12.45 带有控件及其关联名称的结果选项卡。

到一系列可选择的选项。由于这些与其对应的无量纲阻力系数 Cd 相关，我们在工作簿的单独工作表中创建一个表格。不必使用单独的工作表，但从组织角度来看，这样很方便。图 12.46 显示了此工作表。工作表选项卡（以及工作表本身）名为 Proj Type，表中有两个命名区域。shape 范围仅包含弹丸类型，而 shapeCd 范围包括类型和阻力系数值。我们将在表查找中使用后者。

在 Proj Type 工作表中设置好形状表后，我们可以通过为 RowSource 属性输入“shape”来调整 ListBox 的属性窗口。显示用户窗体时，它将呈现带有上下

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_411_1.png)

图 12.46 名为 Proj Type 的新工作表，包含两个命名区域：shape 和 shapeCd。

箭头供用户选择。我们可以输入一个事件处理程序，以响应 ListBox 中的选择，如下所示

```
Private Sub ShapeType_Click()
Cdrag = Application.WorksheetFunction.VLookup( _
    ShapeType.Value, Range("shapeCd"), 2, False)
Cd = Cdrag
End Sub
```

这将获取所选类型 ShapeType.Value 的阻力系数值，并将其分配给用户窗体上的 Cdrag 文本框。同时，它还为后续计算设置 Cd 变量的值。Cd 变量在模块中声明为 Public，以便在其他位置可用。

我们现在转到单击结果选项卡上的“Solve Model”按钮时发生的主事件处理程序。这需要对建模轨迹的四个微分方程求解进行编码。处理程序的第一部分从用户窗体获取关键数据，并将其分配给变量以供后续使用。对输入的有效性进行检查。这是主代码，与以前的应用程序类似。如果存在无效输入，将在消息框中显示错误并退出 Sub。然后用户可以单击消息框上的“OK”并返回用户窗体以输入正确值。在每种情况下，都需要正数输入，因此，如果未进行输入（相当于输入零），则将其标记为错误。

```
Private Sub SolveModel_Click()
Dim m, a, x0, y0, thetad, theta, v0, Pi
Dim TravTime, TravRange
Pi = 4 * Atn(1)
m = Val(Mass)
If m < 0 Then
    MsgBox "Mass must be > 0"
    Exit Sub
End If
If lb Then
    m = m * 0.45359
End If
a = Val(Area)
If a < 0 Then
    MsgBox "Area must be > 0"
    Exit Sub
End If
If sqft Then
    a = a * 0.0929
End If
x0 = Val(x0Str)
If x0ft Then
    x0 = x0 * 0.3048
End If
y0 = Val(y0Str)
If y0 < 0 Then
    MsgBox "y0 must be >= 0"
    Exit Sub
End If
If y0ft Then
    y0 = y0 * 0.3048
End If
thetad = Val(thetastr)
If thetad <= 0 Or thetad > 75 Then
    MsgBox "Theta must be > 0 and <= 75 degrees"
    Exit Sub
End If
theta = thetad / 180 * Pi
v0 = Val(v0Str)
If v0 < 0 Then
    MsgBox "v0 must be > 0"
    Exit Sub
End If
If ftpers Then
    v0 = v0 * 0.3048
End If
```

随后的计算主要包括求解微分方程。在此，我们选择将其放在模块中，并从事件处理程序调用 Sub。这包括事件处理程序的最终语句，如下所示

```
Call SolvMod1(m, a, x0, y0, theta, v0, TravTime, TravRange)
travTimeStr = FormatNumber(TravTime, 2)
If ftRange Then
    TravRange = TravRange / 0.3048
End If
RangeStr = FormatNumber(TravRange, 2)
End Sub
```

SolvMod1 Sub 的参数包括求解方程所需的所有输入变量以及两个额外参数 TravTime 和 TravRange，它们是返回以在用户窗体上显示的结果。最终语句使用这两个参数，检查范围显示的单位。请注意，变量 Cd 和 rho 在模块中声明为 Public，因此可用于该处的计算。

接下来我们考虑模块中的 SolvMod1 Sub。这涉及制定求解微分方程的策略。自变量是时间。我们希望求解方程直到一个最终时间，使轨迹高度 y 达到零，即弹丸接触地面。一个难题是，对于每组参数，这个时间都会不同。如果使用欧拉法求解方程（如第 7 章所示），我们需要使用足够小的步长以提供可接受的解。

我们采用的策略是使用描述无空气阻力弹丸的公式 12.1，求解 y = 0 时的射程距离 x_max。给定该值以及发射速度在 x 方向的分量后，我们可以计算 t_max 值。一旦包含空气阻力并求解微分方程，我们知道弹丸返回地面的实际时间和距离将小于基于公式 12.1 的预测，但这些预测将为求解方程提供一个实际极限。公式 12.1 是一个二次多项式，因此，对于 y = 0，我们可以将其写成

y = 0 = \tan(\theta)x_{max} - \frac{g}{2v_0^2 \cos^2(\theta)}x_{max}^2 + y_0

或者，按传统格式，

-\frac{g}{2v_0^2 \cos^2(\theta)}x_{max}^2 + \tan(\theta)x_{max} + y_0 = 0 \Leftrightarrow ax_{max}^2 + bx_{max} + c = 0

其中解的众所周知形式为

x_{max} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} \quad \text{where} \quad a = -\frac{g}{2v_0^2 \cos^2(\theta)} \quad b = \tan(\theta) \quad c = y_0

其中 \pm 的正确结果为负号，即

事件处理程序的初始语句如下：

```
Sub SolvMod1(m, Ar, x0, y0, theta, v0, TravTime, TravRange)
Dim cdd, a, b, c, xmax, tmax, dt, vx0, vy0
Dim i As Integer, imax As Integer, j As Integer
Dim tm(1000), x(1000), y(1000), vx(1000), vy(1000)
Dim dx(1000), dy(1000), dvx(1000), dvy(1000), soln()
g = 9.81
cdd = Cd * rho * Ar
' based on no-drag, parabolic model,
' solve for x and t when y => 0
a = -g / 2 / v0 ^ 2 / Cos(theta) ^ 2
b = Tan(theta)
c = y0
xmax = (-b - Sqr(b ^ 2 - 4 * a * c)) / 2 / a
vx0 = v0 * Cos(theta)
tmax = xmax / vx0
dt = tmax / 1000
```

Dim 语句包括用于确定 x_max 和 t_max 值的局部变量。事件处理程序代码后面还有其他用于变量的 Dim 语句。您可以看到如何使用公式 12.14 确定 x_max，然后通过将 x_max 除以发射速度的 x 分量 v_x(0) 来确定 t_max。

然后，计算解的步长以允许 1,000 个步骤。因此，我们现在已定义微分方程欧拉法求解的范围。基于公式 12.2 至 12.5，以下代码生成该解

```
'solve 4 ode's using the Euler method
'establish initial conditions, i = 0
vy0 = v0 * Sin(theta)
tm(0) = 0
x(0) = x0
y(0) = y0
vx(0) = vx0
vy(0) = vy0
For i = 0 To 999
    'compute derivatives
    dx(i) = vx(i)
    dy(i) = vy(i)
    dvx(i) = -cdd * vx(i) / 2 / m * Sqr(vx(i) ^ 2 + vy(i) ^ 2)
    dvy(i) = -g - cdd * vy(i) / 2 / m * Sqr(vx(i) ^ 2 + vy(i) ^ 2)
    'integrate
    tm(i + 1) = tm(i) + dt
    x(i + 1) = x(i) + dx(i) * dt
    y(i + 1) = y(i) + dy(i) * dt
    vx(i + 1) = vx(i) + dvx(i) * dt
    vy(i + 1) = vy(i) + dvy(i) * dt
Next i
```

解填充了 Dim 语句中声明的数组。您会注意到，我们在此未使用 Base 1 选项声明。我们发现使用 0 索引作为初始条件，然后从那里向前进行 1,000 个步骤很方便。For 循环仅迭代到 i = 999，因为最后一次迭代计算索引 i + 1 = 1,000 的解。

求解完成后，它包括直到 tmax 的时间值，这些值将包含低于零的 y 值，因为 tmax 是基于无摩擦模型确定的。我们需要确定 y 值何时变为负数。以下代码从 y 数组末尾开始向后步进，以确定发生这种情况的索引。这将提供变为负数之前的最后一个正 y 值，并且，鉴于步长很小，它将足够接近地面，以便绘制描述良好的轨迹图。

```
'find travel time and range
'step back from end of solution
'until y >= 0
For i = 1000 To 0 Step -1
    If y(i) >= 0 Then Exit For
Next i
imax = i
```

