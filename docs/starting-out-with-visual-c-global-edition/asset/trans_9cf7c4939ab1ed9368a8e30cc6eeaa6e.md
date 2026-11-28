

图 3-26 测试平均值窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_181_0.png)

表 3-14 控件属性设置

| 控件名称 | 控件类型 | 属性设置 |
| :--- | :--- | :--- |
| test1PromptLabel | Label | 文本: 测试 1: |
| test2PromptLabel | Label | 文本: 测试 2: |
| test3PromptLabel | Label | 文本: 测试 3: |
| outputDescriptionLabel | Label | 文本: 平均测试分数: |
| test1TextBox | TextBox | 未更改任何属性 |
| test2TextBox | TextBox | 未更改任何属性 |
| test3TextBox | TextBox | 未更改任何属性 |
| averageLabel | Label | AutoSize: False<br>BorderStyle: FixedSingle<br>文本: (Text 属性的内容已被擦除。)<br>TextAlign: MiddleCenter |
| calculateButton | Button | 文本: 计算销售价格 |
| clearButton | Button | 文本: 清除 |
| exitButton | Button | 文本: 退出 |

### 步骤 3:

一旦你使用控件设置好窗体，就可以为按钮控件创建 Click 事件处理程序。在本教程结束时，程序 3-4 显示了窗体的完整代码。编写事件处理程序时，你将被指导参考程序 3-4。（请记住，程序 3-4 中显示的行号不是程序的一部分。它们仅供参考。）

在设计器中，双击 calculateButton 控件。这将打开代码编辑器，你将看到一个名为 calculateButton_Click 的空事件处理程序。通过键入程序 3-4 中第 22–45 行显示的代码来完成 calculateButton_Click 事件处理程序。让我们仔细看看代码：

第 22 行：这是 try-catch 语句的开头。try 块出现在第 24–39 行，catch 块出现在第 43–44 行。

第 24–27 行：这些语句声明了以下 double 变量：test1、test2、test3 和 average。这些变量将保存三个测试分数和平均测试分数。

第 30 行：此语句将 test1TextBox 控件的 Text 属性转换为 double，并将结果赋给 test1 变量。
第 31 行：此语句将 test2TextBox 控件的 Text 属性转换为 double，并将结果赋给 test2 变量。
第 32 行：此语句将 test3TextBox 控件的 Text 属性转换为 double，并将结果赋给 test3 变量。
第 35 行：此语句计算 test1、test2 和 test3 变量的平均值，并将结果赋给 average 变量。
第 39 行：此语句将 average 变量转换为字符串，并将结果赋给 averageLabel 控件的 Text 属性。请注意，"n1" 格式字符串作为参数传递给 ToString 方法。这会导致数字四舍五入到一位小数。

### 步骤 4:

将视图切换回设计器，然后双击 clearButton 控件。在代码编辑器中，你将看到一个名为 clearButton_Click 的空事件处理程序。通过键入程序 3-4 中第 50–54 行显示的代码来完成 clearButton_Click 事件处理程序。
第 51–53 行：这些语句中的每一条都将一个空字符串 ("") 赋给一个文本框控件的 Text 属性。这些语句执行完毕后，文本框控件将显示为空。
第 54 行：此语句将一个空字符串 ("") 赋给 averageLabel 控件的 Text 属性。语句执行后，标签将显示为空。

### 步骤 5:

将视图切换回设计器，然后双击 exitButton 控件。在代码编辑器中，你将看到一个名为 exitButton_Click 的空事件处理程序。通过键入程序 3-4 中第 59–60 行显示的代码来完成 exitButton_Click 事件处理程序。

### 步骤 6:

保存项目。然后，按键盘上的键或单击工具栏上的“开始调试”按钮来编译并运行应用程序。
首先，通过在文本框中输入有效数值并单击“计算平均值”按钮来测试应用程序。应显示测试平均值，类似于图 3-27 左侧显示的图像。

图 3-27 测试平均值应用程序

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_182_0.png)

接下来，单击“清除”按钮以清除文本框和平均值。然后为测试 1 输入非数值，并单击“计算平均值”按钮。将抛出异常，你应该会看到图 3-27 右侧图像中显示的消息框。

随意继续测试应用程序。完成后，单击“退出”按钮，窗体应关闭。

程序 3-4 测试平均值应用程序的完整 Form1 代码

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Test_Average
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void calculateButton_Click(object sender, EventArgs e)
        {
            try
            {
                double test1; // To hold test score #1
                double test2; // To hold test score #2
                double test3; // To hold test score #3
                double average; // To hold the average test score

                // Get the three test scores.
                test1 = double.Parse(test1TextBox.Text);
                test2 = double.Parse(test2TextBox.Text);
                test3 = double.Parse(test3TextBox.Text);

                // Calculate the average test score.
                average = (test1 + test2 + test3) / 3.0;

                // Display the average test score, with
                // the output rounded to 1 decimal point.
                averageLabel.Text = average.ToString("n1");
            }
            catch (Exception ex)
            {
                // Display the default error message.
                MessageBox.Show(ex.Message);
            }
        }

        private void clearButton_Click(object sender, EventArgs e)
        {
            // Clear the input and output controls.
            test1TextBox.Text = "";
            test2TextBox.Text = "";
            test3TextBox.Text = "";
            averageLabel.Text = "";
        }

        private void exitButton_Click(object sender, EventArgs e)
        {
            // Close the form.
            this.Close();
        }
    }
}
```

### 检查点

- 3.35 什么会导致应用程序抛出异常？
- 3.36 当抛出异常时，如何退出中断模式？
- 3.37 try-catch 语句的 try 块包含什么样的代码？
- 3.38 什么会导致程序跳转到 try-catch 语句的 catch 子句并执行 catch 块？
- 3.39 当抛出异常时，如何显示默认错误消息？
- 3.40 为一个计算两个整数之和并显示结果的应用程序编写一个 try-catch 语句。该应用程序使用两个名为 value1TextBox 和 value2TextBox 的文本框控件来收集输入，并使用一个名为 sumLabel 的标签控件来显示结果。

## 3.8 使用命名常量

概念：命名常量是一个名称，表示在程序执行期间不能更改的值。

假设以下语句出现在一个计算贷款相关数据的银行程序中：
amount = balance * 0.069;

在这样的程序中，会出现两个潜在问题。首先，除了原程序员之外，任何人都不清楚 0.069 是什么。它看起来像是一个利率，但在某些情况下，贷款支付会有相关费用。在不仔细检查程序其余部分的情况下，如何确定此语句的目的？

第二个问题是，如果此数字在程序中的其他计算中使用，并且必须定期更改。假设此数字是利率，如果利率从 6.9% 更改为 7.2% 怎么办？程序员将不得不在源代码中搜索该数字的每个出现位置。

这两个问题都可以通过使用命名常量来解决。命名常量是一个名称，表示在程序执行期间不能更改的值。以下是你在 C# 中声明命名常量的示例：

```
const double INTEREST_RATE = 0.129;
```

此语句声明了一个名为 INTEREST_RATE 的命名常量，并将其初始化为值 0.129。它看起来像常规变量声明，不同之处在于关键字 const 出现在数据类型之前，变量名采用大写字母编写。关键字 const 是一个限定符，告诉编译器将变量设置为只读。如果语句尝试更改常量的值，则在编译程序时会发生错误。声明命名常量时，需要初始化值。

不要求常量名采用大写字母编写，但许多程序员偏爱这种写法，以便它们与常规变量名轻松区分。当你阅读程序代码并看到大写标识符时，你会立即知道它是一个常量。

注意：在许多编程语言中，用大写字母编写常量名称是传统做法，本书遵循这一惯例。在 C# 社区中，一些程序员遵循此惯例，而另一些则不遵循。在课堂上，你应该使用讲师偏好的命名约定。

使用命名常量的一个优点是它们使程序更具自解释性。语句
amount = balance * 0.069;

可以更改为读取
amount = balance * INTEREST_RATE;

新程序员可以读取第二条语句并知道正在发生什么。很明显，balance 正在乘以利率。这种方法的另一个优点是可以轻松对程序进行广泛更改。假设利率在程序中的十几个不同语句中出现。当利率更改时，命名常量声明中的初始化值是唯一需要修改的值。如果利率增加到 7.2%，则声明可以更改为以下内容：
const double INTEREST_RATE = 0.072;

新值 0.072 将随后在每个使用 INTEREST_RATE 常量的语句中使用。在教程 3-5 中，你将创建一个使用命名常量的应用程序。

## 3.9 将变量声明为字段

概念：字段是在类级别声明的变量。字段的作用域是整个类。

在本章迄今为止，我们使用过的所有变量都是局部变量。局部变量在方法内部声明，仅对该方法中的语句可见。另一种变量类型是字段，它是在类内部但不在任何方法内部声明的变量。字段的作用域是整个类，因此当你声明字段时，类中的所有方法都可以访问该变量。

