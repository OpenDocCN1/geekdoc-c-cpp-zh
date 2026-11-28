

步骤 8：接下来，你为按钮控件创建单击事件处理程序。切换回设计器，然后双击 getScoresButton 控件。这将打开代码编辑器，你将看到一个名为 getScoresButton_Click 的空事件处理程序。通过键入程序 7-5 中第 122–145 行所示的代码来完成 getScoresButton_Click 事件处理程序。让我们审查此代码：

第 122-124 行：这些语句声明以下变量：

- averageScore—此变量用于保存平均测试分数。
- numAboveAverage—此变量用于保存高于平均分的测试分数数量。
- numBelowAverage—此变量用于保存低于平均分的测试分数数量。

第 127 行：此语句创建一个 List<int> 对象，由 scoresList 变量引用。

第 130 行：此语句调用 ReadScores 方法，将 scoresList 对象作为参数传递。此语句执行后，scoresList 对象包含 TestScores.txt 文件中的测试分数。

第 133 行：此语句调用 DisplayScores 方法，将 scoresList 对象作为参数传递。此语句执行后，scoresList 对象中的项将在 testScoresListBox 控件中显示。

第 136 行：此语句调用 Average 方法，将 scoresList 对象作为参数传递。该方法返回 scoresList 对象中值的平均值，并将其赋给 averageScore 变量。

第 137 行：此语句在 averageLabel 控件中显示平均分数。

第 140 行：此语句调用 AboveAverage 方法，将 scoresList 对象作为参数传递。该方法返回 scoresList 对象中高于平均分的分数数量，并将其赋给 numAboveAverage 变量。

第 141 行：此语句在 aboveAverageLabel 控件中显示高于平均分的分数数量。

第 144 行：此语句调用 BelowAverage 方法，将 scoresList 对象作为参数传递。该方法返回 scoresList 对象中低于平均分的分数数量，并将其赋给 numBelowAverage 变量。

第 145 行：此语句在 belowAverageLabel 控件中显示低于平均分的分数数量。

步骤 9：将视图切换回设计器，然后双击 exitButton 控件。在代码编辑器中，你将看到一个名为 exitButton_Click 的空事件处理程序。通过键入程序 7-5 中第 150–151 行所示的代码来完成事件处理程序。

步骤 10：保存项目。然后，按键盘上的键或单击工具栏上的“开始调试”按钮 () 来编译并运行应用程序。当应用程序运行时，单击“获取分数”按钮。这应在列表框中显示一组测试分数，以及平均分数、高于平均分的分数数量和低于平均分的分数数量，如图 7-43 所示。单击“退出”按钮退出应用程序。

### 图 7-43 测试分数列表应用程序

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_480_0.png)

### 程序 7-5 测试分数列表应用程序中 Form1 的完整代码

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

using System.IO;

namespace Test_Score_List
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        // The ReadScores method reads the scores from the
        // TestScores.txt file into the scoresList parameter.
        private void ReadScores(List<int> scoresList)
        {
            try
            {
                // Open the TestScores.txt file.
                StreamReader inputFile = File.OpenText("TestScores.txt");

                // Read the scores into the list.
                while (!inputFile.EndOfStream)
                {
                    scoresList.Add(int.Parse(inputFile.ReadLine()));
                }

                // Close the file.
                inputFile.Close();
            }
            catch (Exception ex)
            {
                // Display an error message.
                MessageBox.Show(ex.Message);
            }
        }

        // The DisplayScores method displays the contents of the
        // scoresList parameter in the ListBox control.
        private void DisplayScores(List<int> scoresList)
        {
            foreach (int score in scoresList)
            {
                testScoresListBox.Items.Add(score);
            }
        }

        // The Average method returns the average of the values
        // in the scoresList parameter.
        private double Average(List<int> scoresList)
        {
            int total = 0;       // Accumulator
            double average;      // To hold the average

            // Calculate the total of the scores.
            foreach (int score in scoresList)
            {
                total += score;
            }

            // Calculate the average of the scores.
            average = (double)total / scoresList.Count;

            // Return the average.
            return average;
        }

        // The AboveAverage method returns the number of
        // above average scores in scoresList.
        private int AboveAverage(List<int> scoresList)
        {
            int numAbove = 0;    // Accumulator

            // Get the average score.
            double avg = Average(scoresList);

            // Count the number of above average scores.
            foreach (int score in scoresList)
            {
                if (score > avg)
                {
                    numAbove++;
                }
            }

            // Return the number of above average scores.
            return numAbove;
        }

        // The BelowAverage method returns the number of
        // below average scores in scoresList.
        private int BelowAverage(List<int> scoresList)
        {
            int numBelow = 0; // Accumulator

            // Get the average score.
            double avg = Average(scoresList);

            // Count the number of below average scores.
            foreach (int score in scoresList)
            {
                if (score < avg)
                {
                    numBelow++;
                }
            }

            // Return the number of below average scores.
            return numBelow;
        }

        private void getScoresButton_Click(object sender, EventArgs e)
        {
            double averageScore; // To hold the average score
            int numAboveAverage; // Number of above average scores
            int numBelowAverage; // Number of below average scores

            // Create a List to hold the scores.
            List<int> scoresList = new List<int>();

            // Read the scores from the file into the List.
            ReadScores(scoresList);

            // Display the scores.
            DisplayScores(scoresList);

            // Display the average score.
            averageScore = Average(scoresList);
            averageLabel.Text = averageScore.ToString("n1");

            // Display the number of above average scores.
            numAboveAverage = AboveAverage(scoresList);
            aboveAverageLabel.Text = numAboveAverage.ToString();

            // Display the number of below average scores.
            numBelowAverage = BelowAverage(scoresList);
            belowAverageLabel.Text = numBelowAverage.ToString();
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

7.22 编写一条语句，用 4 个 double 数据类型的值初始化 List。

7.23 编写一条语句，向检查点 7.22 中创建的 List 对象添加一个新值。

7.24 编写一条语句，清除检查点 7.22 中创建的 List 对象的内容。

7.25 是否可以编写代码在 List 上执行顺序搜索、二分查找、选择排序等等？为什么或为什么不？

## 关键术语

- Add 方法
- 数组
- 二分查找
- Clear 方法
- Count 属性
- 元素
- foreach 循环
- 垃圾回收
- IndexOf 方法
- 初始化列表
- Insert 方法
- 迭代变量
- 交错数组
- Length 属性
- List
- new 运算符
- 离一错误
- 一维的
- 矩形数组
- 引用
- 引用副本
- 引用类型
- 引用变量
- Remove 方法
- RemoveAt 方法
- 搜索算法
- 选择排序
- 顺序搜索算法
- 大小说明符
- 下标
- 二维的
- 值类型

## 复习问题

### 多项选择题

1. ________ 是值类型。
a. class type
b. array type
c. list type
d. bool type

2. ________ 是引用类型。
a. int
b. double
c. String
d. bool

3. 当你想要处理对象时，使用一个保存称为 ________ 的特殊值的变量，以将变量与对象关联。
a. union
b. reference
c. object linker
d. data coupling

4. ________ 在内存中创建对象并返回指向该对象的引用。
a. = 运算符
b. 对象分配器
c. 引用变量
d. new 运算符

5. ________ 是一个对象，可以保存一组全部为相同数据类型的值。
a. array
b. collection

