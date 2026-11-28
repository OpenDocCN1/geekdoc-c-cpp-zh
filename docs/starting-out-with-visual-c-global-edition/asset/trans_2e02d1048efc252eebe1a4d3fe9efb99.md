

第 62 行：这条语句将 `countryName` 变量的内容添加到 ListBox 中。
第 66 行：这条语句关闭文件。

步骤 6：在设计器中打开 Form1 窗体。双击 `getCountriesButton` 控件。这将打开代码编辑器，你将看到一个名为 `getCountriesButton_Click` 的空事件处理程序。通过键入程序 6-6 中第 77–83 行所示的代码来完成 `getCountriesButton_Click` 事件处理程序。让我们仔细看看代码：

第 77 行：这条语句声明一个名为 `filename` 的 `string` 变量。
第 80 行：这条语句调用 `GetFileName` 方法，并将 `filename` 变量作为参数传递。当方法返回时，`filename` 变量包含用户选择的文件名。
第 83 行：这条语句调用 `GetCountries` 方法，并将 `filename` 变量作为参数传递。该方法打开指定的文件，并用其内容填充 `countriesListBox` 控件。

步骤 7：将视图切换回设计器，然后双击 `exitButton` 控件。在代码编辑器中，你将看到一个名为 `exitButton_Click` 的空事件处理程序。通过键入程序 6-6 中第 88–89 行所示的代码来完成 `exitButton_Click` 事件处理程序。

步骤 8：保存项目。然后，按下工具栏上的“开始调试”按钮来编译并运行应用程序。当应用程序运行时，单击“获取国家”按钮。应会出现一个“打开”对话框。导航到学生示例程序中的 Chap06 文件夹，选择 NorthAmerica.txt 文件，然后单击“打开”按钮。这应使用所选文件中的国家名称填充 ListBox，如图 6-18 所示。单击“退出”按钮退出应用程序。

## 图 6-18 北美应用程序显示国家列表

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_387_0.png)

## 程序 6-6 北美应用程序中 Form1 的完整代码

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
11 using System.IO;
12
13 namespace North_America
14 {
15     public partial class Form1 : Form
16     {
17         public Form1()
18         {
19             InitializeComponent();
20         }
21
22         // The GetFileName method gets a filename from the
23         // user and assigns it to the variable passed as
24         // an argument.
25         private void GetFileName(out string selectedFile)
26         {
27             if (openFile.ShowDialog() == DialogResult.OK)
28             {
29                 selectedFile = openFile.FileName;
30             }
31             else
32             {
33                 selectedFile = "";
34             }
35         }
36
37         // The GetCountries method accepts a filename as an
38         // argument. It opens the specified file and displays
39         // its contents in the countriesListBox control.
40         private void GetCountries(string filename)
41         {
42             try
43             {
44                 // Declare a variable to hold a country name.
45                 string countryName;
46
47                 // Declare a StreamReader variable.
48                 StreamReader inputFile;
49
50                 // Open the file and get a StreamReader object.
51                 inputFile = File.OpenText(filename);
52
53                 // Clear anything currently in the ListBox.
54                 countriesListBox.Items.Clear();
55
56                 // Read the file's contents.
57                 while (!inputFile.EndOfStream)
58                 {
59                     // Get a country name.
60                     countryName = inputFile.ReadLine();
61
62                     // Add the country name to the ListBox.
63                     countriesListBox.Items.Add(countryName);
64                 }
65
66                 // Close the file.
67                 inputFile.Close();
68             }
69             catch (Exception ex)
70             {
71                 // Display an error message.
72                 MessageBox.Show(ex.Message);
73             }
74         }
75
76         private void getCountriesButton_Click(object sender, EventArgs e)
77         {
78             string filename; // To hold the filename
79
80             // Get the filename from the user.
81             GetFileName(out filename);
82
83             // Get the countries from the file.
84             GetCountries(filename);
85         }
86
87         private void exitButton_Click(object sender, EventArgs e)
88         {
89             // Close the form.
90             this.Close();
91         }
92     }
93 }
```

## 检查点

- 6.11 什么是引用参数？
- 6.12 方法如何使用引用参数进行通信？
- 6.13 用于指定引用参数的关键字是什么？
- 6.14 什么是输出参数？

## 6.5 返回值的方法

### 概念：返回值的方法是向调用它的程序部分返回一个值的方法。

返回值的方法与 `void` 方法在以下方面相似：

- 它包含一组执行特定任务的语句。
- 当你想要执行该方法时，调用它。

但是，当返回值的方法完成时，它会向调用它的语句返回一个值。从方法返回的值可以像任何其他值一样使用：它可以赋值给变量、在屏幕上显示、用于数学表达式（如果是数字），等等。

你已经使用过 .NET Framework 中的许多返回值的方法。例如，`int.Parse` 方法接受一个字符串作为参数，并返回将字符串转换为 int 后的值。让我们回顾一下该方法的工作原理。在以下语句中，假设 number 是一个 int 变量：

```
number = int.Parse("100");
```

## 图 6-19 调用 int.Parse 方法的语句

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_390_0.png)

读取为 int.Parse("100") 的语句部分是对 int.Parse 方法的调用，其中字符串 "100" 作为参数传递。图 6-19 说明了语句的这一部分。
请注意，对 int.Parse 方法的调用出现在 = 运算符的右侧。调用方法时，它返回一个整数。返回的整数被赋值给 number 变量，如图 6-20 所示。

## 图 6-20 int.Parse 方法返回一个值

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_390_1.png)

## 编写你自己的返回值的方法

你编写返回值的方法的方式与编写 void 方法相同，有两个例外：

- 必须为返回值的方法指定一个数据类型。从方法返回的值必须是指定的数据类型。
- 返回值的方法必须有一个 return 语句。return 语句会从方法返回一个值。

以下是 C# 中返回值的方法定义的一般格式：

```
AccessModifier DataType MethodName(ParameterList)
{
    statement;
    statement;
    etc.
    return expression;
}
```

- AccessModifier 是访问修饰符，例如 private 或 public。
- DataType 是方法返回的值的数据类型。我们通常称其为方法的返回类型。例如，如果方法返回一个整数，则此处出现单词 int。如果方法返回一个 double 值，则此处出现单词 double。同样，如果方法返回一个 decimal 值，则此处出现单词 decimal。
- MethodName 是方法的名称。
- ParameterList 是可选的参数列表。如果方法不接受参数，则出现一组空括号。

方法内部的语句中必须有一个 `return` 语句，其形式如下：

```
return expression;
```

关键字 `return` 后面的 `expression` 的值会发送回调用该方法的语句。这可以是任何具有值的值、变量或表达式（例如数学表达式）。返回的值必须与方法标头中指定的数据类型相同，否则会发生编译器错误。

以下是一个返回值的方法示例：

```
private int Sum(int num1, int num2)
{
   return num1 + num2;
}
```

图 6-21 说明了方法标头的各个部分。请注意，该方法返回一个 int，方法的名称是 sum，该方法有两个名为 num1 和 num2 的 int 参数。

## 图 6-21 方法标头的各个部分

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_391_0.png)

此方法的目的是接受两个 int 值作为参数并返回它们的和。请注意，return 语句返回表达式 num1 + num2 的值。当 return 语句执行时，方法结束其执行，并将 num1 + num2 的值发送回调用该方法的程序部分。

让我们看看一个演示 Sum 方法的完整程序。在本书学生示例程序的 Chap06 文件夹中，你会找到一个名为 Sum 的项目。图 6-22 显示了应用程序的窗体，程序 6-7 显示了窗体的代码。当你运行应用程序时，将两个整数输入到 age1TextBox 和 age2TextBox 控件中。当你单击“计算合计年龄”按钮时，两个整数的和将显示在 combinedAgeLabel 控件中。

## 图 6-22 Sum 应用程序的窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_391_1.png)

