

作为参数并返回数组中的最高值。此方法使用的算法与你在本章前面看到的用于查找数组中最高值的算法类似。

步骤 5：键入 Lowest 方法的注释和代码，如程序 7-2 中第 65–86 行所示。Lowest 方法的目的是接受一个 int 数组作为参数并返回数组中的最低值。此方法使用的算法与你在本章前面看到的用于查找数组中最低值的算法类似。

步骤 6：现在为 Button 控件创建 Click 事件处理程序。切换回设计器并双击 getScoresButton 控件。这将打开代码编辑器，你将看到一个名为 getScoresButton_Click 的空事件处理程序。通过键入程序 7-2 中第 90–134 行所示的代码来完成 getScoresButton_Click 事件处理程序。让我们来审查此代码：

第 90 行：这是 try-catch 语句的开头，用于处理从文件读取和处理数据时抛出的任何异常。如果在 try 块（第 92–128 行）中发生异常，程序将跳转到 catch 块，第 133 行显示一条错误消息。

第 93–99 行：以下声明出现在这些行中：

- SIZE—一个常量，设置为 5，用于测试分数的数量
- scores—一个 int 数组，用于保存测试分数
- index—一个 int 变量，初始化为 0，用于在循环中遍历 scores 数组的元素
- highestScore—一个 int，用于保存最高分
- lowestScore—一个 int，用于保存最低分
- averageScore—一个 double，用于保存平均分
- inputFile—一个变量，引用用于从文件读取数据的 StreamReader 对象

第 102 行：此语句执行后，TestScores.txt 文件将以读取方式打开，inputFile 变量将引用与该文件关联的 StreamReader 对象。

第 105 行：这是一个 while 循环的开头，只要未到达 TestScores.txt 文件的末尾且 index 小于 scores.Length，循环就会继续。（回顾 index 从值 0 开始。）

第 107 行：此语句从文件读取一行文本并将其赋给数组元素 scores[index]。

第 108 行：此语句递增 index 变量。

第 112 行：此语句关闭 TestScores.txt 文件。

第 115–118 行：此 foreach 循环在 testScoresListBox 控件中显示 scores 数组的内容。

第 121 行：此语句调用 Highest 方法，将 scores 数组作为参数传递。该方法返回数组中的最高值，并将其赋给 highestScore 变量。

第 122 行：此语句调用 Lowest 方法，将 scores 数组作为参数传递。该方法返回数组中的最低值，并将其赋给 lowestScore 变量。

第 123 行：此语句调用 Average 方法，将 scores 数组作为参数传递。该方法返回数组中值的平均值，并将其赋给 averageScore 变量。

第 126–128 行：这些语句显示最高分、最低分和平均分。

步骤 7：将视图切换回设计器并双击 exitButton 控件。在代码编辑器中，你将看到一个名为 exitButton_Click 的空事件处理程序。通过键入程序 7-2 中第 139–140 行所示的代码来完成 exitButton_Click 事件处理程序。

步骤 8：保存项目。然后，按键盘上的键或单击工具栏上的“开始调试”按钮来编译并运行应用程序。当应用程序运行时，单击“获取分数”按钮。这应在 ListBox 中显示一组测试分数以及测试分数的最高值、最低值和平均值，如图 7-28 所示。单击“退出”按钮退出应用程序。

## 图 7-28 测试平均值应用程序

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_452_0.png)

## 程序 7-2 测试平均值应用程序中 Form1 的完整代码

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
using System.IO;

namespace Test_Average
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        // The Average method accepts an int array argument
        // and returns the Average of the values in the array.
        private double Average(int[] iArray)
        {
            int total = 0; // Accumulator, initialized to 0
            double average; // To hold the average

            // Step through the array, adding each element to
            // the accumulator.

            for (int index = 0; index < iArray.Length; index++)
            {
                total += iArray[index];
            }

            // Calculate the average.
            average = (double) total / iArray.Length;

            // Return the average.
            return average;
        }

        // The Highest method accepts an int array argument
        // and returns the highest value in that array.
        private int Highest(int[] iArray)
        {
            // Declare a variable to hold the highest value, and
            // initialize it with the first value in the array.
            int highest = iArray[0];

            // Step through the rest of the array, beginning at
            // element 1. When a value greater than highest is found,
            // assign that value to highest.
            for (int index = 1; index < iArray.Length; index++)
            {
            if (iArray[index] > highest)
            {
                highest = iArray[index];
            }
            }

            // Return the highest value.
            return highest;
        }

        // The Lowest method accepts an int array argument
        // and returns the lowest value in that array.
        private int Lowest(int[] iArray)
        {
            // Declare a variable to hold the lowest value, and
            // initialize it with the first value in the array.
            int lowest = iArray[0];

            // Step through the rest of the array, beginning at
            // element 1. When a value less than lowest is found,
            // assign that value to lowest.
            for (int index = 1; index < iArray.Length; index++)
            {
            if (iArray[index] < lowest)
            {
                lowest = iArray[index];
            }
            }

            // Return the lowest value.
            return lowest;
        }

        private void getScoresButton_Click(object sender, EventArgs e)
        {
            try
            {
                // Local variables
                const int SIZE = 5; // Number of tests
                int[] scores = new int[SIZE]; // Array of test scores
                int index = 0; // Loop counter
                int highestScore; // To hold the highest score
                int lowestScore; // To hold the lowest score
                double averageScore; // To hold the average score
                StreamReader inputFile; // For file input

                // Open the file and get a StreamReader object.
                inputFile = File.OpenText("TestScores.txt");

                // Read the test scores into the array.
                while (!inputFile.EndOfStream && index < scores.Length)
                {
                    scores[index] = int.Parse(inputFile.ReadLine());
                    index++;
                }

                // Close the file.
                inputFile.Close();

                // Display the test scores.
                foreach (int value in scores)
                {
                    testScoresListBox.Items.Add(value);
                }

                // Get the highest, lowest, and average scores.
                highestScore = Highest(scores);
                lowestScore = Lowest(scores);
                averageScore = Average(scores);

                // Display the values.
                highScoreLabel.Text = highestScore.ToString();
                lowScoreLabel.Text = lowestScore.ToString();
                averageScoreLabel.Text = averageScore.ToString("n1");
            }
            catch (Exception ex)
            {
                // Display an error message.
                MessageBox.Show(ex.Message);
            }
        }

        private void exitButton_Click(object sender, EventArgs e)
        {
            // Close the form.
            this.Close();
        }
    }
}
```

## 7.6 对数组进行排序和搜索的高级算法

**概念：** 排序算法用于将数据排列成某种顺序。搜索算法是在较大的数据集合中定位特定项目的方法。选择排序和二分查找是流行的排序和搜索算法。

### 选择排序算法

通常，数组中的数据必须按某种顺序排序。例如，客户列表通常按字母顺序排序。学生成绩可能按从高到低排序。产品代码可以排序，以便所有相同颜色的产品存储在一起。在本节中，我们将探讨如何编写自己的排序算法。排序算法是一种扫描数组并按特定顺序重新排列其内容的技术。我们将探讨的算法称为选择排序。

选择排序的工作原理如下：找到数组中最小的值并将其移动到元素 0。然后找到下一个最小的值并将其移动到元素 1。此过程持续进行，直到所有元素都按正确顺序排列。让我们看看选择排序在排列图 7-29 中数组元素时的工作原理。

### 图 7-29 数组中的值

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_455_0.png)

选择排序从元素 0 开始扫描数组，并找到值最小的元素。然后，将该元素的内容与元素 0 的内容交换。在此示例中，元素 5 中存储的 1 与元素 0 中存储的 5 交换。交换后，数组如图 7-30 所示。

### 图 7-30 第一次交换后数组中的值

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_455_1.png)

然后，算法重复此过程，但由于元素 0 已经包含数组中最小的值，因此可以将其排除在过程之外。这次，算法从元素 1 开始扫描。在此示例中，元素 2 中的值与元素 1 中的值交换。然后，数组如图 7-31 所示。

