
- 1. 在设计视图窗口中显示 MainPage.xaml 窗体。(在解决资源管理器中，在 MathOperators 项目中，打开文件 MainPage.xaml。)

![](img/9e8943a8ec32fe260d556824a524bdf0_95_0.png)

文档大纲窗口出现，显示窗体上控件的名称和类型。文档大纲窗口提供了一种简单的方法来定位和选择复杂窗体上的控件。控件按层次结构排列，从构成窗体的 Page 开始。如第 1 章中所述，通用 Windows 平台 (UWP) 应用页面包含一个 Grid 控件，其他控件放置在此 Grid 中。如果在文档大纲窗口中展开 Grid 节点，则会显示其他控件，从另一个 Grid 开始（外部 Grid 充当框架，内部 Grid 包含窗体上可见的控件）。如果展开内部 Grid，可以看到窗体上的每个控件。

![](img/9e8943a8ec32fe260d556824a524bdf0_96_0.png)

如果选择其中任何控件，则在设计视图窗口中会突出显示相应的元素。同样，如果在设计视图窗口中选择控件，则在文档大纲窗口中会选择相应的控件。(要查看此操作，请通过取消选择文档大纲窗口右上角的“自动隐藏”按钮来固定文档大纲窗口。)

- 3. 在窗体上，选择用户输入数字的两个 TextBox 控件。在文档大纲窗口中，验证它们分别命名为 lhsOperand 和 rhsOperand。窗体运行时，这些控件各自的 Text 属性保存用户输入的值。

- 4. 在窗体底部附近，验证用于显示正在计算的表达式的 TextBlock 控件命名为 expression，以及用于显示计算结果的 TextBlock 控件命名为 result。

- 5. 关闭文档大纲窗口。

- 6. 在“视图”菜单上，选择“代码”以在代码和文本编辑器窗口中显示 MainPage.xaml.cs 文件的代码。

- 7. 在代码和文本编辑器窗口中，找到 addValues 方法。它如下所示：

```
private void addValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Add rhs to lhs and store the result in outcome
    expression.Text = $"({lhsOperand.Text}) + ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

此方法的主体包含六条语句：

  - 此方法中的第一条语句声明一个名为 lhs 的 int 变量，并使用用户在 lhsOperand 框中输入的值对应的整数对其进行初始化。请记住，TextBox 控件的 Text 属性包含字符串，但 lhs 是 int，因此在将其赋值给 lhs 之前，必须先将此字符串转换为整数。int 数据类型提供 int.Parse 方法，它正是用于此目的。

  - 第二条语句声明一个名为 rhs 的 int 变量，并将其初始化为 rhsOperand 框中的值（转换为 int 后）。

  - 第三条语句声明一个名为 outcome 的 int 变量。

  - 第四条语句由一条注释组成，该注释指出需要将 rhs 加到 lhs 并将结果存储在 outcome 中。这是你需要实现的缺失代码部分，将在下一步中完成。

  - 第五条语句使用字符串插值构建一个指示正在执行的计算的字符串，并将结果赋值给 expression.Text 属性。这会导致该字符串出现在窗体的 Expression 框中。

  - 第六条语句通过将计算结果赋值给结果框的 Text 属性来显示计算结果。请记住，Text 属性是字符串，而计算结果是 int，因此在将其赋值给 Text 属性之前，必须先将 int 转换为字符串。请回顾，int 类型的 ToString 方法正是用于此目的。

- 8. 在 addValues 方法中间的注释下方，添加以下语句（此处以粗体显示）：

```
private void addValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Add rhs to lhs and store the result in outcome
    outcome = lhs + rhs;
    expression.Text = $"({lhsOperand.Text}) + ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

此语句计算表达式 lhs + rhs 并将结果存储在 outcome 中。

- 9. 检查 subtractValues 方法。你会发现它遵循类似的模式。此处需要添加语句以计算 lhs 减去 rhs 的结果并将其存储在 outcome 中。向此方法添加以下语句（以粗体显示）：

```csharp
private void subtractValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Subtract rhs from lhs and store the result in outcome
    outcome = lhs - rhs;
    expression.Text = $"({lhsOperand.Text}) - ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

- 10. 检查 multiplyValues、divideValues 和 remainderValues 方法。同样，它们都缺少执行指定计算的关键语句。向这些方法添加适当的语句（以粗体显示）：

```csharp
private void multiplyValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Multiply lhs by rhs and store the result in outcome
    outcome = lhs * rhs;
    expression.Text = $"({lhsOperand.Text}) * ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

```csharp
private void divideValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Divide lhs by rhs and store the result in outcome
    outcome = lhs / rhs;
    expression.Text = $"({lhsOperand.Text}) / ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

```csharp
private void remainderValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;
    // TODO: Calculate the remainder after dividing lhs by rhs and store the result in outcome
    outcome = lhs % rhs;
    expression.Text = $"({lhsOperand.Text}) % ({rhsOperand.Text})";
    result.Text = outcome.ToString();
}
```

- 1. 在 **调试** 菜单上，选择 **开始调试** 以生成并运行应用程序。

- 2. 在 **左操作数** 框中键入 **54**，在 **右操作数** 框中键入 **13**，选择 **+ 加法** 选项，然后选择 **计算**。

  值 **67** 应出现在结果框中。

- 3. 选择 **- 减法** 选项，然后选择 **计算**。验证结果现在为 **41**。

- 4. 选择 **\* 乘法** 选项，然后选择 **计算**。验证结果现在为 **702**。

- 5. 选择 **/ 除法** 选项，然后选择 **计算**。验证结果现在为 **4**。

  在现实生活中，54/13 是 4.153846 循环小数，但这并非现实生活；这是 C# 执行整数除法。当用一个整数除以另一个整数时，得到的答案是一个整数，如前所述。

- 6. 选择 **% 余数** 选项，然后选择 **计算**。验证结果现在为 **2**。

  在处理整数时，54 除以 13 后的余数是 2：(54 – (54/13) * 13) 等于 2。这是因为计算在每个阶段都向下取整为整数。（如果告诉我的文法学校数学老师 (54/13) * 13 不等于 54，他会震惊不已！）

- 7. 返回 Visual Studio 并停止调试。

## 控制优先级

优先级控制表达式中运算符的求值顺序。请考虑使用 + 和 * 运算符的以下表达式：

```
2 + 3 * 4
```

此表达式可能存在歧义：是先执行加法还是先执行乘法？运算顺序很重要，因为它会改变结果：

- 如果先执行加法，然后执行乘法，则加法的结果 (2 + 3) 构成 * 运算符的左操作数，整个表达式的结果是 5 * 4，即 20。
- 如果先执行乘法，然后执行加法，则乘法的结果 (3 * 4) 构成 + 运算符的右操作数，整个表达式的结果是 2 + 12，即 14。

在 C# 中，乘法运算符 (*, / 和 %) 的优先级高于加法运算符 (+ 和 -)，因此在诸如 2 + 3 * 4 之类的表达式中，先执行乘法，然后执行加法。因此，2 + 3 * 4 的答案是 14。
