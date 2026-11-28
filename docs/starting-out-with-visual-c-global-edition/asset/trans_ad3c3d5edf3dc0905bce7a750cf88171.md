

## 图 3-23 异常报告

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_177_0.png)

图 3-23 所示的异常窗口显示了大量信息，但如果你查看窗口标题栏下方的那一行，你会看到消息 Input string was not in a correct format。这是导致异常发生的情况描述。要退出中断模式，请单击停止调试按钮（■），或按 Ctrl+Alt+Break。Visual Studio 随后将返回到正常模式。

## 处理异常

C# 与大多数现代编程语言一样，允许你编写在抛出异常时做出响应的代码，并防止程序突然崩溃。这种代码称为异常处理程序，使用 try-catch 语句编写。编写 try-catch 语句有多种方式，但以下通用格式是最简单的变体：

```csharp
try
{
    statement;
    statement;
    etc.
}
catch
{
    statement;
    statement;
    etc.
}
```

首先出现关键字 try，后面跟着一组位于一组花括号内的一个或多个语句。这组语句称为 try 块。try 块内的一个或多个语句可能会抛出异常。

try 块之后，会出现一个 catch 子句。catch 子句后面跟着一组用一组花括号括起来的一个或多个语句。这组语句称为 catch 块。

当 try-catch 语句执行时，try 块中的语句按其出现的顺序执行。如果 try 块中的某个语句抛出异常，程序会立即跳转到 catch 子句并执行 catch 块中的语句。如果 try 块中的所有语句都在没有异常的情况下执行，则会跳过 catch 块。

让我们看看如何在“燃油经济”应用程序中使用 try-catch 语句。以下是该应用程序 calculateButton_Click 事件处理程序的修改版本：

```csharp
private void calculateButton_Click(object sender, EventArgs e)
{
   try
   {
      double miles; // To hold miles driven
      double gallons; // To hold gallons used
      double mpg; // To hold MPG

      // Get the miles driven and assign it to
      // the miles variable.
      miles = double.Parse(milesTextBox.Text);

      // Get the gallons used and assign it to
      // the gallons variable.
      gallons = double.Parse(gallonsTextBox.Text);

      // Calculate MPG.
      mpg = miles / gallons;

      // Display the MPG in the mpgLabel control.
      mpgLabel.Text = mpg.ToString();
   }
   catch
   {
      // Display an error message.
      MessageBox.Show("Invalid data was entered.");
   }
}
```

编写 try-catch 语句时，你将所有可能抛出异常的代码放在 try 块内。在此版本的事件处理程序中，try 块出现在第 5-21 行。（在此示例中，我们将以前出现在事件处理程序中的所有语句都放在了 try 块内。）如果 try 块内的任何语句抛出异常，程序将立即跳转到第 23 行的 catch 子句。然后，catch 块（第 25-26 行）中的语句将执行。

假设应用程序正在运行，用户在 milesTextBox 控件中输入了无效输入。当事件处理程序执行时，第 11 行的语句会抛出异常，因为 double.Parse 方法无法将控件的 Text 属性转换为 double。程序将立即跳转到第 23 行的 catch 子句，然后执行 catch 块内的语句。第 26 行显示带有错误消息的消息框。图 3-24 说明了此过程。

另一方面，如果 try 块内的所有语句都执行且未抛出任何异常，则会跳过 catch 块。

## 显示异常的默认错误消息

当抛出异常时，内存中会创建一个称为异常对象的对象。异常对象具有包含有关异常数据的各种属性。编写 catch 子句时，可以选择为异常对象指定一个名称，如下所示：

```csharp
catch (Exception ex)
```

括号内出现的表达式指定我们将异常对象命名为 ex。（名称 ex 没有任何特殊之处。这只是我们为示例选择的名称。你可以使用任何你希望的名称。）在 catch 块内，我们可以使用名称 `ex` 来访问异常对象的属性。其中之一是 Message 属性，它包含异常的默认错误消息。以下代码演示了如何实现这一点。这是 Fuel Economy 项目的 calculateButton_Click 事件处理程序的另一个修改版本。

### 图 3-24 处理异常

```csharp
private void calculateButton_Click(object sender, EventArgs e)
{
    try
    {
        double miles;    // To hold miles driven
        double gallons;  // To hold gallons used
        double mpg;      // To hold MPG

        // Get the miles driven and assign it to
        // the miles variable.
        miles = double.Parse(milesTextBox.Text);

        // Get the gallons used and assign it to
        // the gallons variable.
        gallons = double.Parse(gallonsTextBox.Text);

        // Calculate MPG.
        mpg = miles / gallons;

        // Display the MPG in the mpgLabel control.
        mpgLabel.Text = mpg.ToString();
    }
    catch
    {
        // Display an error message.
        MessageBox.Show("Invalid data was entered.");
    }
}
```

如果此语句抛出异常……

程序会跳转到 catch 子句并执行 catch 块中的语句。

```csharp
1 private void calculateButton_Click(object sender, EventArgs e)
2 {
3    try
4    {
5       double miles;    // To hold miles driven
6       double gallons;  // To hold gallons used
7       double mpg;      // To hold MPG
8
9       // Get the miles driven and assign it to
10      // the miles variable.
11      miles = double.Parse(milesTextBox.Text);
12
13      // Get the gallons used and assign it to
14      // the gallons variable.
15      gallons = double.Parse(gallonsTextBox.Text);
16
17      // Calculate MPG.
18      mpg = miles / gallons;
19
20      // Display the MPG in the mpgLabel control.
21      mpgLabel.Text = mpg.ToString();
22   }
23   catch (Exception ex)
24   {
25      // Display the default error message.
26      MessageBox.Show(ex.Message);
27   }
28 }
```

第 26 行的语句只是将异常对象的 Message 属性传递给 MessageBox.Show 方法。这会导致默认错误消息在消息框中显示。图 3-25 显示了用户为 milesTextBox 或 gallonsTextBox 控件输入无效输入后显示的消息示例。

### 图 3-25 显示异常默认错误消息的消息框

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_180_0.png)

在教程 3-4 中，你将创建一个应用程序，该应用程序使用 try-catch 语句来处理当用户向 TextBox 控件输入无效数据时抛出的异常。

## 教程 3-4：创建带异常处理的测试平均值应用程序

- 视频笔记 教程 3-4：创建带异常处理的测试平均值应用程序

确定一组值的平均值是一个简单的计算：你将所有值相加，然后将总和除以值的数量。虽然这是一个简单直接的计算，但在编写计算平均值的程序时很容易出错。例如，假设变量 a、b 和 c 各自持有一个值，我们想要计算这些值的平均值。如果我们不小心，可能会编写如下语句来执行计算：

```
average = a + b + c / 3.0;
```

你能看出此语句中的错误吗？执行时，除法会先进行。c 中的值将被 3 除，然后结果将加到 a + b。这不是计算平均值的正确方法。要纠正此错误，我们需要在 a + b + c 周围加上括号，如下所示：

```
average = (a + b + c) / 3.0;
```

在本教程中，你将创建一个计算三个测试分数平均值的应用程序。图 3-26 显示了应用程序的窗体，以及所有控件的名称。当应用程序运行时，用户将把测试分数输入到 TextBox 控件中。当用户单击 calculateButton 控件时，应用程序将计算平均测试分数，并在 averageLabel 控件中显示结果。clearButton 控件将清除 TextBox 和 averageLabel 控件的内容。exitButton 控件关闭应用程序的窗体。

### 步骤 1：启动 Visual Studio 并开始一个名为 Test Average 的新 Windows 窗体应用程序项目。

### 步骤 2：如图 3-26 所示设置应用程序的窗体。请注意，窗体的 Text 属性设置为 Test Average。图中显示了控件的名称。在将每个控件放置到窗体上时，请参阅表 3-14 以获取相关属性设置。

