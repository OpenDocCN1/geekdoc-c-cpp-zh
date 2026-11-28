
- 第 5 步：将视图切换回设计器，然后双击 exitButton 控件。在代码编辑器中，你会看到一个名为 exitButton_Click 的空事件处理程序。通过键入 Program 4.2 中第 85–86 行所示的代码来完成 exitButton_Click 事件处理程序。

- 第 6 步：保存项目并运行应用程序。首先，为工作小时数输入 40，为每小时工资率输入 20。单击“计算总薪资”按钮，应用程序应显示 $800.00 作为总薪资。未加班，因此总薪资简单计算为工作小时数 × 每小时工资率。单击“清除”按钮。为工作小时数输入 50，为每小时工资率输入 20。单击“计算总薪资”按钮，应用程序应显示 $1,100.00 作为总薪资。这次工作了超过 40 小时，因此应用程序计算的总薪资包含加班费。随意继续测试应用程序。完成后，单击“退出”按钮，窗体应关闭。

## Program 4-2 加班工资单应用程序的已完成 Form1 代码

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 namespace Payroll_with_Overtime
12 {
13 public partial class Form1 : Form
14 {
15 public Form1()
16 {
17 InitializeComponent();
18 }
19
20 private void calculateButton_Click(object sender, EventArgs e)
21 {
22 try
23 {
24 // Named constants
25 const decimal BASE_HOURS = 40m;
26 const decimal OT_MULTIPLIER = 1.5m;
27
28 // Local variables
29 decimal hoursWorked; // Number of hours worked
30 decimal hourlyPayRate; // Hourly pay rate
31 decimal basePay; // Pay not including overtime
32 decimal overtimeHours; // Overtime hours worked
33 decimal overtimePay; // overtime pay
34 decimal grossPay; // total gross pay
35
36 // Get the hours worked and hourly pay rate
37 hoursWorked = decimal.Parse(hoursWorkedTextBox.Text);
38 hourlyPayRate = decimal.Parse(hourlyPayRateTextBox.Text);
// Determine the gross pay.
if (hoursWorked > BASE_HOURS)
{
    // Calculate the base pay (without overtime).
    basePay = hourlyPayRate * BASE_HOURS;

    // Calculate the number of overtime hours.
    overtimeHours = hoursWorked - BASE_HOURS;

    // Calculate the overtime pay.
    overtimePay = overtimeHours * hourlyPayRate *
        OT_MULTIPLIER;

    // Calculate the gross pay.
    grossPay = basePay + overtimePay;
}
else
{
    // Calculate the gross pay.
    grossPay = hoursWorked * hourlyPayRate;
}

// Display the gross pay.
grossPayLabel.Text = grossPay.ToString("c");
}
catch (Exception ex)
{
    // Display an error message.
    MessageBox.Show(ex.Message);
}
}
private void clearButton_Click(object sender, EventArgs e)
{
    // Clear the TextBoxes and gross pay label.
    hoursWorkedTextBox.Text = "";
    hourlyPayRateTextBox.Text = "";
    grossPayLabel.Text = "";

    // Reset the focus.
    hoursWorkedTextBox.Focus();
}
private void exitButton_Click(object sender, EventArgs e)
{
    // Close the form.
    this.Close();
}
}
}
```

## 检查点

- 4.8 描述双备择决策结构的工作原理。

- 4.9 在 if-else 语句中，在什么情况下 else 子句后面的语句会执行？

- 4.10 编写一个 if-else 语句，其工作方式如下：如果 sales 变量大于或等于 50,000，则将 commissionRate 变量赋值为 0.2。否则，将 commissionRate 变量赋值为 0.1。

## 4.3 嵌套决策结构

概念：要测试多个条件，可以将一个决策结构嵌套在另一个决策结构中。

在第 4.1 节中，我们提到控制结构决定一组语句执行的顺序。程序通常设计为不同控制结构的组合。例如，图 4-10 显示了一个将决策结构与两个序列结构相结合的流程图。

## 图 4-10 将序列结构与决策结构相结合

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_234_0.png)

图 4-10 中的流程图以一个序列结构开始。假设你在窗户上有一个室外温度计，第一步是“去窗户”，下一步是“读取温度计”。接着出现一个决策结构，测试条件“外面冷”。如果为真，则执行动作“穿上外套”。接着出现另一个序列结构。执行步骤“打开门”，然后是“出去”。

通常，结构必须嵌套在其他结构中。例如，查看图 4-11 中的部分流程图。它显示了一个内部嵌套了序列结构的决策结构。决策结构测试条件“外面冷”。如果该条件为真，则执行序列结构中的步骤。

## 图 4-11 嵌套在决策结构内的序列结构

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_235_0.png)

你也可以有嵌套决策结构，即出现在其他决策结构内部的决策结构。这在需要测试多个条件的程序中很常见。例如，考虑一个确定银行客户是否符合贷款资格的程序。要符合资格，必须满足两个条件：(1) 客户年收入必须至少为 $40,000；(2) 客户在当前工作上的工作年限必须至少为 2 年。图 4-12 显示了可用于此类程序的算法的流程图。假设 salary 变量包含客户的年薪，yearsOnJob 变量包含客户在当前工作上的工作年限。

如果我们遵循执行流程，会看到正在测试布尔表达式 salary >= 40000。如果该表达式为假，则无需进行进一步测试；我们知道客户不符合贷款资格。但是，如果该表达式为真，则需要测试第二个条件。这是通过一个测试布尔表达式 yearsOnJob >= 2 的嵌套决策结构来完成的。如果该表达式为真，则客户符合贷款资格。如果该表达式为假，则客户不符合资格。在教程 4-3 中，你将创建一个执行此算法的应用程序。

## 图 4-12 嵌套决策结构

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_236_0.png)

## 教程 4-3：完成贷款资格审查应用程序

教程 4-3：完成贷款资格审查应用程序

在本教程中，你将完成一个确定某人是否符合贷款资格的应用程序。要符合贷款资格，该人必须年收入至少为 $40,000，并且在当前工作上的工作年限必须至少为 2 年。

为了节省时间，项目已经为你创建好了，应用程序的窗体也已经创建。要完成项目，请按照本教程中的步骤操作。

- **第 1 步：** 启动 Visual Studio。打开本书学生示例程序的 *Chap04* 文件夹中名为 *贷款资格审查* 的项目。

- **第 2 步：** 在设计器中打开 Form1 窗体。图 4-13 显示了该窗体，以及重要控件的名称。

- **第 3 步：** 现在，你将为按钮控件创建 Click 事件处理程序。在本教程结束时，Program 4-3 显示了窗体的已完成代码。编写事件处理程序时，将指导你参考 Program 4-3。

## 图 4-13 贷款资格审查窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_237_0.png)

在设计器中，双击 checkButton 控件。这将打开代码编辑器，你会看到一个名为 checkButton_Click 的空事件处理程序。通过键入 Program 4-3 中第 22–62 行所示的代码来完成 checkButton_Click 事件处理程序。让我们仔细看看代码：

第 22 行：这是 try-catch 语句的开头。try 块出现在第 24–56 行，catch 块出现在第 60–61 行。此 try-catch 语句的目的是在用户输入无效输入时优雅地响应。如果 try 块内的任何语句抛出异常，程序将跳转到 catch 块，并且第 61 行显示一条错误消息。

第 25–26 行：这些语句声明以下命名常量：

- MINIMUM_SALARY，一个设置为 40,000 的常量 decimal，这是一个人必须赚取的最低工资才能符合贷款资格
- MINIMUM_YEARS_ON_JOB，一个设置为 2 的常量 int，这是一个人必须在当前工作上工作的最少年限才能符合贷款资格

第 29–30 行：这些语句声明以下变量：

- salary，一个用于保存工资的 decimal 变量
- yearsOnJob，一个用于保存当前工作年限的 int 变量

第 33–34 行：这些语句从 TextBox 控件获取工资和当前工作年限，并将这些值分配给 salary 和 yearsOnJob 变量。

第 37 行：此 if 语句确定 salary 是否大于或等于 MINIMUM_SALARY。如果是，程序继续在第 39 行。否则，程序跳转到第 51 行的 else 子句，在第 54–55 行将字符串“未满足最低工资要求。”分配给 decisionLabel 控件的 Text 属性。

第 39 行：此 if 语句确定 yearsOnJob 是否大于或等于 MINIMUM_YEARS_ON_JOB。如果是，程序继续在第 42 行，在那里将字符串“你符合贷款资格。”分配给 decisionLabel 控件的 Text 属性。否则，程序跳转到第 44 行的 else 子句，在第 47–48 行将字符串“未满足当前工作最低年限要求。”分配给 decisionLabel 控件的 Text 属性。

第 4 步：将视图切换回设计器，然后双击 clearButton 控件。在代码编辑器中，你会看到一个名为 clearButton_Click 的空事件处理程序。通过键入 Program 4-3 中第 67–73 行所示的代码来完成 checkButton_Click 事件处理程序。
