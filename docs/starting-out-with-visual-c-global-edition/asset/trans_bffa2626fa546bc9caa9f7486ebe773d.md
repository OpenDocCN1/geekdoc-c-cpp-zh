

Step 2: 在图 5-47 所示的方式设置应用程序的窗体。注意，窗体的 Text 属性设置为 _掷硬币_。图中显示了控件的名称。在将每个控件放置到窗体上时，请参考表 5-1 了解相关属性设置。（确保 headsPictureBox 控件的 Visible 属性设置为 True，且 tailsPictureBox 控件的 Visible 属性设置为 False。这样会导致应用程序运行时硬币最初显示为正面朝上。）

### Figure 5-47 Initial setup of the Coin Toss form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_347_0.png)

### Table 5-1 Control property settings

| Control Name | Control Type | Property Settings |
|---|---|---|
| headsPictureBox | PictureBox | Image: 从学生示例程序的 Chap05 文件夹中选择并导入 Heads1.bmp 文件。<br>Size: 170, 170<br>SizeMode: Zoom<br>Visible: True |
| tailsPictureBox | PictureBox | Image: 从学生示例程序的 Chap05 文件夹中选择并导入 Tails1.bmp 文件。<br>Size: 170, 170<br>SizeMode: Zoom<br>Visible: False |
| tossButton | Button | Text: 抛掷 |
| exitButton | Button | Text: 退出 |

Step 3: 在按照表 5-1 所示设置所有控件属性后，将 PictureBox 控件移动到彼此重叠的位置，如图 5-48 所示。（在图中，headsPictureBox 控件位于上方，但实际上哪个在上方并不重要。）还要减小窗体的宽度，并按图所示定位按钮控件。

### Figure 5-48 The controls repositioned and the form size adjusted

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_348_0.png)

Step 4: 现在你将为 Button 控件创建 Click 事件处理程序。在本教程结束时，程序 5-8 显示了窗体的完整代码。在编写事件处理程序时，你将被指导参考程序 5-8。

在设计器中，双击 tossButton 控件。这将打开代码编辑器，你将看到一个名为 tossButton_Click 的空事件处理程序。通过键入程序 5-8 中第 22-44 行显示的代码来完成 tossButton_Click 事件处理程序。让我们仔细看看代码：

第 23 行：此语句声明一个名为 sideUp 的 int 变量。该变量用于保存一个随机数，该随机数指示硬币的哪一面朝上。

第 26 行：此语句执行以下操作：

- 它声明一个名为 rand 的变量，该变量可用于引用 Random 对象。
- 它在内存中创建一个 Random 对象。
- = 运算符导致 rand 变量引用 Random 对象。

第 30 行：此语句获取 0 到 1 范围内的随机整数，并将其赋值给 sideUp 变量。随机整数表示硬币的哪一面朝上。值 0 表示反面朝上，值 1 表示正面朝上。

第 33-44 行：此 if-else 语句显示朝上的硬币一面。如果 sideUp 等于 0，则第 36 行和第 37 行的语句显示 tailsPictureBox 控件并隐藏 headsPictureBox 控件。如果 sideUp 等于 1，则第 42 行和第 43 行的语句显示 headsPictureBox 控件并隐藏 tailsPictureBox 控件。

Step 5: 将视图切换回设计器，然后双击 exitButton 控件。在代码编辑器中，你将看到一个名为 exitButton_Click 的空事件处理程序。通过键入程序 5-8 中第 49-50 行显示的代码来完成 exitButton_Click 事件处理程序。

Step 6: 保存项目。然后，按键盘上的 F5 或单击工具栏上的“开始调试”按钮（▶）来编译并运行应用程序。当应用程序运行时，多次单击“抛掷”按钮来模拟多次抛硬币。完成后，单击“退出”按钮退出应用程序。

### Program 5-8 Completed code for Form1 in the Coin Toss application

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
11 namespace Coin_Toss
12 {
13     public partial class Form1 : Form
14     {
15         public Form1()
16         {
17             InitializeComponent();
18         }
19
20         private void tossButton_Click(object sender, EventArgs e)
21         {
22             // Variable to indicate which side is up
23             int sideUp;
24
25             // Create a Random object.
26             Random rand = new Random();
27
28             // Get a random integer in the range of 0 through 1.
29             // 0 means tails up, 1 means heads up.
30             sideUp = rand.Next(2);
31
32             // Display the side that is up.
33             if (sideUp == 0)
34             {
35                 // Display tails up.
36                 tailsPictureBox.Visible = true;
37                 headsPictureBox.Visible = false;
38             }
39             else
40             {
41                 // Display heads up.
42                 headsPictureBox.Visible = true;
43                 tailsPictureBox.Visible = false;
44             }
45         }
46
47         private void exitButton_Click(object sender, EventArgs e)
48         {
49             // Close the form.
50             this.Close();
51         }
52     }
53 }
```

## Random Number Seeds

Random 类生成的数字不是真正的随机数。相反，它们是由公式计算的伪随机数。用于生成随机数的公式必须使用一个称为种子值的值进行初始化。种子值用于返回系列中下一个随机数的计算。当在内存中创建 Random 对象时，它会从计算机的内部时钟中检索系统时间，并将其用作种子值。系统时间是一个表示当前日期和时间的整数，精确到百分之一秒。

如果 Random 对象每次创建时都使用相同的种子值，则它始终生成相同的随机数系列。由于系统时间每百分之一秒就变化一次，因此在大多数情况下，它是用作种子的首选值。但是，如果需要，在创建 Random 对象时可以指定不同的整数值作为种子。示例如下：

```
Random rand = new Random(1000);
```

在此示例中，创建的 Random 对象使用 1000 作为种子值。每次使用此语句创建 Random 对象时，它都会生成相同的随机数系列。在某些应用程序中，这可能是可取的，当你始终希望生成相同的伪随机数集时。

### Checkpoint

- 5.35 Random 对象的 Next 方法返回什么？
- 5.36 Random 对象的 NextDouble 方法返回什么？
- 5.37 编写代码，创建一个 Random 对象，然后将 1 到 100 范围内的随机整数赋值给变量 randomNumber。
- 5.38 编写代码，创建一个 Random 对象，然后将 100 到 399 范围内的随机整数赋值给变量 randomNumber。
- 5.39 如果未指定种子值，Random 对象使用什么作为其种子值？
- 5.40 每次创建 Random 对象时都使用相同的种子值会发生什么？

## 5.9 The Load Event

**概念：** 当应用程序的窗体加载到内存中时，会发生一个称为 Load 事件的事件。你可以为 Load 事件编写事件处理程序，该处理程序将在窗体显示前立即执行。

运行应用程序时，应用程序的窗体会加载到内存中，并发生一个称为 Load 事件的事件。Load 事件发生在窗体显示在屏幕上之前。如果你想在此点执行一些代码，可以编写一个包含所需代码的 Load 事件处理程序。

要为窗体创建 Load 事件处理程序，只需在设计器窗口中双击窗体上没有其他控件的任何区域。代码编辑器将打开一个空的 Load 事件处理程序。如果窗体名为 Form1，则事件处理程序名为 Form1_Load。你在事件处理程序中编写的任何代码都将在窗体的 Load 事件发生时执行。以下是名为 Form1 的窗体中 Load 事件处理程序的示例：

```
private void Form1_Load(object sender, EventArgs e)
{
    MessageBox.Show("Prepare to see the form!");
}
```

