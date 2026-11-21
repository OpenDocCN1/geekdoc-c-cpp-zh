

## 使用多维数组

- 你可以创建一个矩形的二维数组，每行允许十列。在某些行中，多达八列可能为空，因为某些路线只有两个站点。

- 你可以创建一个锯齿状的二维数组，每行允许不同数量的列。图 6-21 展示了如何实现此选项。

```
double[][] tickets = {
    new double[] {5.50, 6.75, 7.95, 9.00, 12.00,
    13.00, 14.50, 17.00, 19.00, 20.25},
    new double[] {5.00, 6.00},
    new double[] {7.50, 9.00, 9.95, 12.00, 13.00, 14.00},
    new double[] {3.50, 6.45, 9.95, 10.00, 12.75},
    new double[] {15.00, 16.00} };
```

**图 6-21** 锯齿状二维数组

图 6-21 中，数组数据类型后面使用了两个方括号。这种表示法声明了一个锯齿数组，它由五个独立的一维数组组成。在锯齿数组中，每行都需要自己的 new 运算符和数据类型。要引用锯齿数组元素，需要在数组名后面使用两组方括号——例如，tickets[route][stop]。在图 6-21 中，tickets[0][0] 的值为 5.50，tickets[0][1] 的值为 6.75，tickets[0][2] 的值为 7.95。tickets[1][0] 的值为 5.00，tickets[1][1] 的值为 6.00。引用 tickets[1][2] 是无效的，因为第二行中没有第 2 列（也就是说，第二条火车路线只有两个站点，而不是三个）。

## 使用多维数组

- 1. 矩形数组的列数与行数相同。

- 2. 以下数组包含两行三列：
  int [,] departments = {{12, 54, 16},
  {22, 44, 47}};

- 3. 锯齿数组是一个一维数组，其中每个元素都是另一个数组。

## GUI 程序中的数组问题

在 GUI 程序中使用数组时，主要的特殊考虑是：如果数组值基于用户输入而更改，则数组必须存储在响应用户事件的任何方法之外。例如，考虑一个应用程序，它为公司四个部门之间的筹款活动竞赛累积捐款总额。图 6-22 的左侧显示了一个窗体，用户在其中输入部门编号和捐款金额。用户单击“确定”，然后输入下一个捐款金额。当用户单击“完成”按钮时，会出现捐款摘要，如图 6-22 的右侧所示。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_280_0.png)

**图 6-22** CountContributions 程序的窗体，在用户输入值以及单击“完成”后

图 6-23 显示了实现该应用程序所需的代码。名为 `total` 的数组在任何方法之外声明。`okButton_Click()` 方法从用户处接受部门编号和捐款金额。然后它将捐款添加到对应部门的数组元素中，并清除文本框，使其在下一次输入前为空。`total` 数组必须在 `okButton_Click()` 方法之外声明；如果它在方法内部，则会在每次单击按钮时重新声明，并且其所有元素都会重置为 0。`doneButton_Click()` 方法显示数组的内容。

```
double[] total = { 0, 0, 0, 0 };
private void okButton_Click(object sender, EventArgs e)
{
    int dept;
    double contribution;
    dept = Convert.ToInt32(deptTextbox.Text);
    contribution = Convert.ToDouble(contributionTextbox.Text);
    --dept;
    total[dept] += contribution;
    deptTextbox.Text = "";
    contributionTextbox.Text = "";
}

private void doneButton_Click(object sender, EventArgs e)
{
    outputLabel.Text = "Dept\tTotal";
    for (int x = 0; x < total.Length; ++x)
    outputLabel.Text +=
    String.Format("\n {0}{1, 10}", x + 1, total[x].ToString("C"));
}
```

**图 6-23** 声明数组和 CountContributions 应用程序所需的两个方法的代码

## GUI 程序中的数组问题

- 1. GUI 程序可以包含任意数量的任何数据类型的数组声明。

- 2. 如果方法响应用户发起的事件，则它不能包含数组声明。

- 3. 如果方法响应用户发起的事件且该方法包含数组声明，则数组会在每次事件发生时重新声明。

错误的陈述是 #2。如果方法响应用户发起的事件，它可以包含数组。唯一的问题是，该数组会在每次新事件时重新声明，因此它无法存储必须在多个事件之间持续存在的数据。

## 亲自动手

### 创建和使用数组

在接下来的步骤中，你将创建一个小数组以了解其用法。该数组将保存四类员工的薪水。

要创建使用数组的程序：

- 1. 在文本编辑器中打开一个新文本文件。

- 2. 输入以下内容以开始演示数组用法的类：

```
using System;
public class ArrayDemo1
{
    public static void Main()
    {
```

- 3. 输入以下内容以声明并创建一个保存四个 double 值的数组：

```
double[] payRate = {6.00, 7.35, 8.12, 12.45};
```

- 4. 要确认已分配四个值，请使用以下代码显示它们：

```
for(int x = 0; x < payRate.Length; ++x)
    Console.WriteLine("Pay rate {0} is {1}",
        x, payRate[x].ToString("C"));
```

- 5. 添加结束 Main() 方法和 ArrayDemo1 类的两个右花括号。

- 6. 将程序另存为 ArrayDemo1.cs。

- 7. 编译并运行程序。程序的输出显示在图 6-24 中。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_282_0.png)

**图 6-24** ArrayDemo1 程序的输出

### 使用 Sort() 和 Reverse() 方法

在接下来的步骤中，你将创建一个整数数组，并使用 Sort() 和 Reverse() 方法对其进行操作。

要使用 Sort() 和 Reverse() 方法：

- 1. 在文本编辑器中打开一个新文件。

- 2. 输入名为 ArrayDemo2 的类的开头，该类包含一个八个整数测试分数的数组、一个将用作下标的整数以及一个将保存用户输入数据的字符串。

```
using System;
public class ArrayDemo2
{
   public static void Main()
   {
      int[] scores = new int[8];
      int x;
      string inputString;
   }
```

程序会在每个 score[x] 旁边显示 x + 1，因为虽然数组元素从 0 开始编号，但人们通常从 1 开始计数。

- 3. 添加一个循环，提示用户、接受测试分数、将分数转换为整数，并将其存储为 scores 数组的相应元素。

```
for(x = 0; x < scores.Length; ++x)
{
   Console.Write("Enter your score on test {0} ", x + 1);
   inputString = Console.ReadLine();
   scores[x] = Convert.ToInt32(inputString);
}
```

你在第 2 章学习格式字符串时学会了如何设置显示字段大小。

- 4. 添加一条语句来创建虚线，以直观地分隔输入和输出。显示 "Scores in original order:"，然后使用循环在宽度为六个字符的字段中显示每个分数。

```
Console.WriteLine("\n---------------------");
Console.WriteLine("Scores in original order:");
for(x = 0; x < scores.Length; ++x)
   Console.Write("{0, 6}", scores[x]);
```

- 5. 添加另一条虚线以进行视觉分隔，然后将 scores 数组传递给 Array.Sort() 方法。显示 "Scores in sorted order:"，然后使用循环显示每个新排序后的分数。

```
Console.WriteLine("\n---------------------");
Array.Sort(scores);
Console.WriteLine("Scores in sorted order:");
for(x = 0; x < scores.Length; ++x)
   Console.Write("{0, 6}", scores[x]);
```

- 6. 再添加一条虚线，通过将 scores 传递给 Array.Reverse() 方法来反转数组元素，显示 "Scores in reverse order:" 并显示重新排列后的分数。

```
Console.WriteLine("\n-----------------------------------");
Array.Reverse(scores);
Console.WriteLine("Scores in reverse order:");
for(x = 0; x < scores.Length; ++x)
    Console.Write("{0, 6}", scores[x]);
```

- 7. 添加两个右花括号——一个用于 Main() 方法，一个用于类。将文件另存为 ArrayDemo2.cs。编译并执行程序。图 6-25 显示了程序的典型执行情况。用户输入的分数不是按顺序排列的，但在调用 Sort() 方法后，它们以升序显示。在调用 Reverse() 方法后，它们以降序显示。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_284_0.png)

**图 6-25** ArrayDemo2 程序的典型执行

## 章节摘要

- • 数组是一组数据项的列表，所有数据项都具有相同的类型和相同的名称，但通过下标或索引相互区分。你通过在类型后插入一对方括号来声明数组变量，并使用关键字 new 为数组预留内存。任何数组的元素都从 0 编号到数组长度减 1。在 C# 中，数组是对象。

