

if (yellowRadioButton.Checked)
{
    this.BackColor = Color.Yellow;
}

private void redRadioButton_CheckedChanged(object sender, EventArgs e)
{
    if (redRadioButton.Checked)
    {
        this.BackColor = Color.Red;
    }
}

private void whiteRadioButton_CheckedChanged(object sender, EventArgs e)
{
    if (whiteRadioButton.Checked)
    {
        this.BackColor = Color.White;
    }
}

private void normalRadioButton_CheckedChanged(object sender, EventArgs e)
{
    if (normalRadioButton.Checked)
    {
        this.BackColor = SystemColors.Control;
    }
}

private void exitButton_Click(object sender, EventArgs e)
{
    // Close the form.
    this.Close();
}

### 检查点

- 4.26 如果在同一个 GroupBox 中创建了多个 RadioButton 控件，一次可以选中其中多少个？
- 4.27 如果在同一个 GroupBox 中创建了多个 CheckBox 控件，一次可以选中其中多少个？
- 4.28 在代码中，如何确定 RadioButton 或 CheckBox 控件是否已被选中？

## 4.10 switch 语句

**概念：** switch 语句允许变量或表达式的值决定程序将执行哪条路径。

switch 语句是一种多重选择决策结构。它允许你测试变量或表达式的值，然后使用该值来确定要执行哪条语句或哪组语句。图 4-30 显示了多重选择决策结构在流程图中的示例。

### 图 4-30 多重选择决策结构

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_271_0.png)

在流程图中，菱形符号显示 month，这是一个变量的名称。如果 month 变量包含值 1，程序显示 "January"。如果 month 变量包含值 2，程序显示 "February"。如果 month 变量包含值 3，程序显示 "March"。如果 month 变量不包含这些值中的任何一个，则执行标记为 default 的操作。在这种情况下，程序显示 "Error: Invalid month"。

以下是 C# 代码中 switch 语句的一般格式：

```
switch (testExpression)
{
    case value_1:
        statement;
        statement;
        etc.
        break;

    case value_2:
        statement;
        statement;
        etc.
        break;

    Insert as many case sections as necessary.

    case value_N:
        statement;
        statement;
        etc.
        break;

    default:
        statement;
        statement;
        etc.
        break;
}
```

语句的第一行以单词 `switch` 开头，后跟一个括号内的 `testExpression`。`testExpression` 是一个变量或表达式，其结果为整数、字符串或 `bool` 值。（我们尚未讨论的几种其他数据类型也是允许的。重要的是要记住，`testExpression` 不能是浮点数或十进制值。）

从下一行开始是一个用花括号括起来的代码块。在这个代码块内有一个或多个 `case` 部分。`case` 部分以单词 `case` 开头，后跟一个值，再跟一个冒号。每个 `case` 部分包含一条或多条语句，后跟一个 `break` 语句。每个 `case` 部分必须以 `break` 语句结束。末尾是一个可选的 `default` 部分。`default` 部分也必须以 `break` 语句结束。

当 `switch` 语句执行时，它将 `testExpression` 的值与每个 `case` 语句后面的值进行比较（从上到下）。当它找到与 `testExpression` 的值匹配的 `case` 值时，程序将分支到该 `case` 语句。紧随 `case` 语句之后的语句将被执行，直到遇到 `break` 语句。此时，程序跳出 `switch` 语句。如果 `testExpression` 与任何 `case` 值都不匹配，程序将分支到 `default` 语句并执行紧随其后的语句。

例如，以下代码执行与图 4-30 中流程图相同的操作：

```
switch (month)
{
    case 1:
        MessageBox.Show("January");
        break;
    case 2:
        MessageBox.Show("February");
        break;
    case 3:
        MessageBox.Show("March");
        break;
    default:
        MessageBox.Show("Error: Invalid month");
        break;
}
```

在此示例中，`testExpression` 是 `month` 变量。如果 `month` 变量中的值为 1，程序分支到 `case 1:` 部分并执行紧随其后的 `MessageBox.Show("January")` 语句。如果 `month` 变量中的值为 2，程序分支到 `case 2:` 部分并执行紧随其后的 `MessageBox.Show("February")` 语句。如果 `month` 变量中的值为 3，程序分支到 `case 3:` 部分并执行紧随其后的 `MessageBox.Show("March")` 语句。如果 `month` 变量中的值不是 1、2 或 3，程序分支到 `default:` 部分并执行紧随其后的 `MessageBox.Show("Error: Invalid month")` 语句。

`switch` 语句可以用作 `if-else-if` 语句的替代方案，后者用于测试同一变量或表达式的多个不同值。例如，之前显示的 `switch` 语句的工作方式如下这个 `if-else-if` 语句：

```
if (month == 1)
{
    MessageBox.Show("January");
}
else if (month == 2)
{
    MessageBox.Show("February");
}
else if (month == 3)
{
    MessageBox.Show("March");
}
else
{
    MessageBox.Show("Error: Invalid month");
}
```

要查看使用 switch 语句的应用程序，请参阅本书学生示例程序 Chap04 文件夹中的 Switch Example 项目。

### 检查点

- 4.29 将以下 if-else-if 代码转换为 switch 语句：

```
if (choice == 1)
    MessageBox.Show("You chose 1.");
else if (choice == 2)
    MessageBox.Show("You chose 2.");
else if (choice == 3)
    MessageBox.Show("You chose 3.");
else
    MessageBox.Show("Make another choice.");
```

## 4.11 列表框简介

**概念：** 列表框显示项目列表，并允许用户从列表中选择一个项目。

列表框显示项目列表，并允许用户从列表中选择一个或多个项目。在 Visual C# 中，你使用 ListBox 控件在应用程序窗体上创建列表框。图 4-31 显示了运行时带有两个 ListBox 控件的窗体。在运行时，用户可以选择其中一项，导致该项显示为选中状态。

图 4-31 中最上面的 ListBox 没有滚动条，但下面的有一个。当 ListBox 包含的项目多于提供的空间可以显示的数量时，会出现滚动条。在图中，最上面的 ListBox 有四个项目（Poodle、Great Dane、German Shepherd 和 Terrier），并且所有项目都显示出来。最下面的 ListBox 显示四个项目（Siamese、Persian、Bobtail 和 Burmese），但由于它有滚动条，我们知道 ListBox 中的项目多于这四个。

### 图 4-31 ListBox 示例

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_274_0.png)

你将在工具箱的“常用控件”部分找到 ListBox 控件。创建 ListBox 控件后，将项目添加到其 Items 属性中。你添加到 ListBox Items 属性中的项目将在 ListBox 中显示。

要在设计时将值存储在 Items 属性中，请执行以下步骤：

- 1. 在设计器窗口中选择 ListBox 控件。
- 2. 在“属性”窗口中，Items 属性的设置显示为 (Collection)。当你选择 Items 属性时，会出现一个省略号按钮 (...)。
- 3. 单击省略号按钮。将出现字符串集合编辑器对话框，如图 4-32 所示。
- 4. 将要在 ListBox 中显示的值键入到字符串集合编辑器对话框中。每个值单独占一行，在每个条目后按 Enter 键。
- 5. 输入所有值后，单击“确定”按钮。

### 图 4-32 字符串集合编辑器对话框

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_274_1.png)

> 注意：一旦掌握必要的技能，你就可以从外部数据源（如数据库）填充列表框的 Items 集合。

