

## 储蓄账户 - 按键捕获

- 1. 我们修改储蓄账户示例，以处理零利率值，并在三个文本框的 KeyPress 事件中实现按键捕获。实现的按键捕获仅允许数字、一个小数点和退格键。如果按下 <Enter> 键，焦点将传递到下一个控件。对于每个文本框控件，KeyPress 事件不是控件的默认事件。因此，要访问该事件，不能双击控件。必须从属性窗口中选择 KeyPress 事件。

- 2. 修改 btnCalculate 单击事件代码，以适应零利率输入。请注意，如果利率为零，最终值就是存款金额乘以月数。修改后的例程如下（新代码已着色）：

```csharp
private void btnCalculate_Click(object sender, EventArgs e) {
    double intRate;
    // read values from text boxes
    deposit = Convert.ToDouble(txtDeposit.Text);
    interest = Convert.ToDouble(txtInterest.Text);
    intRate = interest / 1200;
    months = Convert.ToDouble(txtMonths.Text);
    // compute final value and put in text box
    if (interest == 0)
    {
        final = deposit * months;
    }
    else
    {
        final = deposit * (Math.Pow(1 + intRate, months) - 1) / intRate;
    }
    txtFinal.Text = String.Format("{0:f2}", final);
}
```

（上述某些语句中，文字处理器可能会在不应该换行的地方造成换行。在这些笔记中的所有代码里，始终要注意此类情况。）

- 3. 将以下代码添加到 txtDeposit 文本框的 KeyPress 事件。请记住，您需要使用属性窗口选择此事件。双击控件将弹出 TextChanged 事件（文本框的默认事件）；这是默认事件不是所需事件的一种情况。

```csharp
private void txtDeposit_KeyPress(object sender, KeyPressEventArgs e) {
    // only allow numbers, a single decimal point, backspace or enter
    if ((e.KeyChar >= '0' && e.KeyChar <= '9') || (int)e.KeyChar == 8) {
        // acceptable keystrokes
        e.Handled = false;
    }
    else if ((int)e.KeyChar == 13)
    {
        // enter key - move to next box
        txtInterest.Focus();
    }
    else if (e.KeyChar == '.')
    {
        // check for existence of decimal point
        if (txtDeposit.Text.IndexOf(".") == -1)
        {
            e.Handled = false;
        }
        else
        {
            e.Handled = true;
        }
    }
    else
    {
        e.Handled = true;
    }
}
```

此代码将按键限制为数字、一个小数点、退格键，并且如果按下 <Enter> 键，则将焦点移动到 txtInterest 控件。

- 4. 将以下代码添加到 txtInterest 文本框的 KeyPress 事件（与上述几乎相同 – 使用剪切和粘贴 – 差异涉及控件名称以及按下 <Enter> 后焦点移动的位置）：

```csharp
private void txtInterest_KeyPress(object sender, KeyPressEventArgs e) {
    // only allow numbers, a single decimal point, backspace or enter
    if ((e.KeyChar >= '0' && e.KeyChar <= '9') || (int)e.KeyChar == 8) {
        // acceptable keystrokes
        e.Handled = false;
    }
    else if ((int)e.KeyChar == 13)
    {
        // enter key - move to next box
        txtMonths.Focus();
    }
    else if (e.KeyChar == '.')
    {
        // check for existence of decimal point
        if (txtInterest.Text.IndexOf(".") == -1)
        {
            e.Handled = false;
        }
        else
        {
            e.Handled = true;
        }
    }
    else
    {
        e.Handled = true;
    }
}
```

此代码将按键限制为数字、一个小数点、退格键，并且如果按下 <Enter> 键，则将焦点移动到 txtMonths 控件。

- 5. 将以下代码添加到 txtMonths 文本框的 KeyPress 事件（与上述几乎相同 – 使用剪切和粘贴 – 差异涉及控件名称、不允许小数点以及按下 <Enter> 后焦点移动的位置）：

```csharp
private void txtMonths_KeyPress(object sender, KeyPressEventArgs e) {
    // only allow numbers, a single decimal point, backspace or enter
    if ((e.KeyChar >= '0' && e.KeyChar <= '9') || (int)e.KeyChar == 8) {
        // acceptable keystrokes
        e.Handled = false;
    }
    else if ((int)e.KeyChar == 13)
    {
        // enter key - move to calculate button
        btnCalculate.Focus();
    }
    else
    {
        e.Handled = true;
    }
}
```

此代码将按键限制为数字、退格键，并且如果按下 <Enter> 键，则将焦点移动到 btnCalculate 控件。请注意，此处不允许输入小数点 – 你不能输入小数月份！

- 6. 重新运行应用程序并测试按键捕获性能。以下是我运行的一个用于测试零利率可能性的示例：

![](img/da3db8c23c9184c7b36b2733f0aad18a_221_0.png)

保存应用程序（LearnVCS\VCS Code\Class 2 文件夹中的 Example 2-3 文件夹）。

## Visual C# 循环

许多应用程序需要重复某些代码段。例如，你可能希望掷骰子（当然是模拟骰子），直到出现六点。或者，你可能会生成财务结果，直到达到一定的回报总和。重复代码的这种想法称为迭代或循环。

在 Visual C# 中，循环有两种格式之一。第一种是 **while** 循环：**while (condition)**

```csharp
{
    [process this code]
}
```

在这种结构中，大括号中的代码块会重复执行，只要布尔表达式条件为真。请注意，如果 while 条件第一次为假，while 循环结构甚至不会执行一次。如果进入循环，则假设某个时刻条件会变为假，以允许退出。请注意，while 语句后面没有分号。

这引出了一个非常重要的点 – 如果使用循环，请确保能够跳出循环！！在 Visual C# 事件驱动应用程序的事件驱动环境中，这一点尤其重要。只要你的代码在某个循环中运行，就无法处理任何事件。你也可以使用 **break** 语句退出循环。这将使你跳出循环，并将程序控制权转移到循环右大括号之后的语句。当然，你需要在循环中加入逻辑，以决定何时适合使用 break。

你也可以在循环中使用 **continue** 语句。当遇到 continue 时，循环中的所有后续步骤都将被跳过，程序操作将转移到循环顶部。

### 示例：

```csharp
counter = 1;
while (counter <= 1000)
{
    counter += 1;
}
```

只要变量 counter 小于或等于 1000，此循环就会重复执行。

### 另一个示例：

```csharp
roll = 0;
counter = 0;
while (counter < 10)
{
    // Roll a simulated die
    roll += 1;
    if (myRandom.Next(6) + 1 == 6)
    {
        counter += 1;
    }
}
```

只要 counter 变量小于 10，此循环就会重复执行。每当模拟骰子掷出 6 时，counter 变量就会递增。roll 变量告诉你为了达到 10 个六点需要掷多少次骰子。

Visual C# 中的第二种循环结构是 do/while 结构：do

```csharp
{
    [process this code]
}
while (condition);
```

只要布尔表达式条件为真，此循环就会重复执行。循环至少会执行一次。循环中的某个位置必须将条件更改为 false，以允许退出。请注意，while 语句后面有一个分号。

### 示例：

```csharp
sum = 0;
do
{
    sum += 3;
}
while (sum <= 50);
```

在此示例中，我们将 sum 递增 3，直到 sum 超过 50（或者 **while** sum 小于或等于 50）。

### 另一个示例：

```csharp
sum = 0;
counter = 0;
do
{
    // Roll a simulated die
    sum += myRandom.Next(6) + 1;
    counter += 1;
}
while (sum <= 30);
```

只要掷出的点数之和不超过 30，此循环就会掷模拟骰子 **while**。它还会跟踪达到此总和所需的掷骰次数（counter）。

再次强调，请确保始终能够跳出循环！无限循环绝非好事。有时唯一的出路就是重启你的机器！

## Visual C# 计数

使用 while 和 do/while 结构时，我们通常事先不知道要执行循环或迭代多少次。如果你知道需要对某些代码迭代多少次，则希望使用 Visual C# 计数。计数对于将项目添加到列表或可能对已知数量的值求和以求平均值很有用。

Visual C# 计数是使用 **for** 循环实现的：**for (initialization; expression; update)**

```csharp
{
    [process this code]
}
```

**初始化** 步骤只执行一次，用于初始化计数器变量。**表达式** 步骤在每次循环重复之前执行。如果 expression 为真，则执行代码；如果为假，则退出循环。**更新** 步骤在每次循环迭代后执行。它用于更新计数器变量。

### 示例：

```csharp
for (degrees = 0; degrees <= 360; degrees += 10) {
    // convert to radians
    r = degrees * Math.PI / 180;
    a = Math.Sin(r);
    b = Math.Cos(r);
    c = Math.Tan(r);
}
```

在此示例中，我们计算从 0 到 360 度、每次递增 10 度的角度的三角函数。假设所有变量都已正确声明。

### 另一个示例：

```csharp
for (countdown = 10; countdown <= 0; countdown--) {
    timeTextField.setText(String.valueOf(countdown));
}
```

NASA 打电话要求我们将文本字段控件格式化为从 10 倒计时到 0。上面的循环完成了该任务。请注意使用了 **递减** 运算符。

### 还有另一个示例：

```csharp
double[] myValues = new double[100];
sum = 0;
for (int i = 0; i < 100; i++)
```

