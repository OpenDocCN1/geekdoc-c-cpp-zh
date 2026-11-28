

## Figure 5-9 示例输出

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_299_0.png)

**步骤 4：** 切换到代码编辑器，插入程序 5-2 中第 42–45 行所示的代码。（新代码行以粗体显示。）第 43–45 行的语句将一个字符串添加到 detailListBox 控件。如果您仔细检查该语句，会发现它使用连接来创建以下格式的字符串：
月份 count 的结束余额为 balance。
在实际创建的字符串中，count 将是 count 变量的值，balance 将是 balance 变量的值，格式为货币。

**步骤 5：** 在代码编辑器中找到 clearButton_Click 事件处理程序。按第 69–70 行所示更新注释，并插入第 74 行所示的代码行。（这些行以粗体显示。）第 74 行的语句清除 detailListBox 控件的内容。

**步骤 6：** 保存项目。然后，按键盘上的键或单击工具栏上的“开始调试”按钮来编译并运行应用程序。
如图 5-9 所示，输入 1000 作为起始余额，8 作为月份数。单击“计算平均值”按钮。您的输出应与图 5-9 所示类似。单击“清除”按钮，并输入任何您希望用于进一步测试应用程序的其他值。完成后，单击“退出”按钮，窗体应关闭。

## 程序 5-2 结束余额应用程序的已完成 Form1 代码

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Ending_Balance
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void calculateButton_Click(object sender, EventArgs e)
        {
            // Constant for the monthly interest rate.
            const decimal INTEREST_RATE = 0.005m;

            // Local variables
            decimal balance;        // The account balance
            int months;             // The number of months
            int count = 1;          // Loop counter, initialized with 1

            // Get the starting balance.
            if (decimal.TryParse(startingBalanceTextBox.Text, out balance))
            {
                // Get the number of months.
                if (int.TryParse(monthsTextBox.Text, out months))
                {
                    // The following loop calculates the ending balance.
                    while (count <= months)
                    {
                        // Add this month's interest to the balance.
                        balance = balance + (INTEREST_RATE * balance);

                        // Display this month's ending balance.
                        detailListBox.Items.Add("The ending balance " +
                            "for month " + count + " is " +
                            balance.ToString("c"));

                        // Add one to the loop counter.
                        count = count + 1;
                    }

                    // Display the ending balance.
                    endingBalanceLabel.Text = balance.ToString("c");
                }
                else
                {
                    // Invalid number of months was entered.
                    MessageBox.Show("Invalid value for months.");
                }
            }
            else
            {
                // Invalid starting balance was entered.
                MessageBox.Show("Invalid value for starting balance.");
            }
        }

        private void clearButton_Click(object sender, EventArgs e)
        {
            // Clear the TextBoxes, the endingBalanceLabel control,
            // and the ListBox.
            startingBalanceTextBox.Text = "";
            monthsTextBox.Text = "";
            endingBalanceLabel.Text = "";
            detailListBox.Items.Clear();

            // Reset the focus.
            startingBalanceTextBox.Focus();
        }

        private void exitButton_Click(object sender, EventArgs e)
        {
            // Close the form.
            this.Close();
        }
    }
}
```

## 无限循环

除极少数情况外，循环必须包含一种在自身内部终止的方式。这意味着循环内部的某个东西最终必须使循环的布尔表达式为假。程序 5-2 中的循环在表达式 `count <= months` 为假时停止。如果循环没有停止的方式，则称为无限循环。无限循环会一直重复，直到程序被中断。无限循环通常发生在程序员忘记在循环内部编写使测试条件为假的代码时。在大多数情况下，您应该避免编写无限循环。

以下代码示例演示了一个无限循环。在第 1 行，`count` 变量被声明并初始化为值 1。从第 5 行开始的 while 循环只要 `count` 小于或等于 5 就会执行。循环内部没有代码来更改 `count` 变量的值，因此第 5 行中的表达式 `count <= 5` 始终为真。因此，循环没有停止的方式。

```
// Declare a variable to count the loop iterations.
int count = 1;

// How many times will this loop iterate?
while (count <= 5)
{
    // Display the message box.
    MessageBox.Show("Hello");
}
```

## 检查点

- 5.4 什么是循环迭代？
- 5.5 什么是计数器变量？
- 5.6 什么是预测试循环？
- 5.7 while 循环是在执行迭代之前还是之后测试其条件？
- 5.8 什么是无限循环？

## 5.3 ++ 和 -- 运算符

概念：递增变量意味着增加其值，递减变量意味着减少其值。C# 提供了用于递增和递减变量的特殊运算符。

递增变量意味着增加其值，递减变量意味着减少其值。以下两条语句都将变量 `num` 递增 1：

```
num = num + 1;
num += 1;
```

以下两条语句都将 `num` 递减 1：

```
num = num - 1;
num -= 1;
```

在程序中，递增和递减操作非常常见，因此 C# 提供了一组专门用于递增和递减变量的简单一元运算符。递增运算符是 `++`，递减运算符是 `--`。以下语句使用 `++` 运算符向 `num` 添加 1：

```
num++;
```

执行此语句后，`num` 的值增加 1。以下语句使用 `--` 运算符从 `num` 减去 1：

```
num--;
```

> 注意：`++` 运算符读作“plus plus”，`--` 运算符读作“minus minus。”表达式 `num++` 读作“num plus plus”，表达式 `num--` 读作“num minus minus。”

在这些示例中，我们将 `++` 和 `--` 运算符写在操作数之后（或在操作数的右侧）。这称为后缀模式。运算符也可以写在操作数之前（或在操作数的左侧），这称为前缀模式。以下是示例：

```
++num;
--num;
```

当您编写简单语句来递增或递减变量时，例如这里所示的语句，使用前缀模式还是后缀模式都无关紧要。运算符在两种模式下的作用相同；但是，如果您编写将这些运算符与其他运算符或其他操作混合在一起的语句，则两种模式的工作方式存在差异。此类复杂代码可能难以理解和调试。当我们使用递增和递减运算符时，将仅以直观且易于理解的方式使用，例如之前所示的语句。

我们在此处介绍这些运算符，是因为它们在循环中很常用。以下代码段显示了一个示例。在代码中，`count` 变量初始化为值 1。从第 5 行开始的 `while` 循环只要 `count` 小于或等于 5 就会迭代。第 11 行的语句递增 `count`。循环将迭代 5 次。

```
// Declare a variable to count the loop iterations.
int count = 1;
```

