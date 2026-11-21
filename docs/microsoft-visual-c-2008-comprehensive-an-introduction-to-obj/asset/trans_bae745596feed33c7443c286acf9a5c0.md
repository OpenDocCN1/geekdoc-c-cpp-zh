

图 5-15 显示了一个使用矩形二维数组来存储租金值的完整程序。图 5-16 显示了典型的执行情况。

```csharp
using System;
public class Rents
{
   public static void Main()
   {
      int[,] rents = { {400, 450, 510},
                         {500, 560, 630},
                         {625, 676, 740},
                         {1000, 1250, 1600} };

      int floor;
      int bedrooms;
      string inputString;
      Console.Write("Enter the floor on which you want to live ");
      inputString = Console.ReadLine();
      floor = Convert.ToInt32(inputString);
      Console.Write("Enter the number of bedrooms you need ");
      inputString = Console.ReadLine();
      bedrooms = Convert.ToInt32(inputString);
      Console.WriteLine("The rent is {0}",
                        rents[floor, bedrooms]);
   }
}
```

图 5-15 Rents 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_210_0.png)

图 5-16 Rents 程序的典型执行

C# 支持超过两个维度的数组。例如，如果你拥有一栋多层公寓楼，每层公寓的卧室数量不同，你可以使用二维数组来存储租金。如果你拥有多栋公寓楼，可能希望使用第三个维度来存储楼栋编号。假设你想要存储四栋楼的租金，每栋楼有三层，每层有两种类型的公寓。图 5-17 展示了如何定义这样的数组。

```csharp
int[,,] rents = { { {400, 500}, {450, 550}, {500, 550}},
                  { {510, 610}, {710, 810}, {910, 1010}},
                  { {525, 625}, {725, 825}, {925, 1025}},
                  { {850, 950}, {1050, 1150}, {1250, 1350}}};
```

图 5-17 三维数组定义

数据类型后跟随的空括号中包含两个逗号，表明该数组支持三个维度。一组花括号包围所有数据。四组内层花括号包围每层的数据。在此示例中，每一行值代表一栋楼（0 到 3）。然后，12 组最内层括号包围每层的值——先是零卧室公寓，然后是一卧室公寓。

使用图 5-17 中的三维数组，类似 rents[building, floor, bedrooms] 的表达式引用特定租金数值，该建筑的编号存储在 building 变量中，楼层和卧室数分别存储在 floor 和 bedrooms 变量中。具体来说，rents[3, 1, 0] 指的是 3 号楼一楼的单间（零卧室）公寓（图 5-17 中为 $1050）。在 C# 编程中，你可以在数组中使用四个、五个或更多维度。只要你能跟踪作为下标所需变量的顺序，并且不会耗尽计算机内存，C# 就允许你创建任意大小的数组。

C# 还支持锯齿数组。锯齿数组是一个一维数组，其中每个元素都是另一个数组。锯齿数组与矩形数组的主要区别在于，在锯齿数组中，每行的长度可以不同。

例如，假设有一个应用程序，你想要存储五条不同路线上每个站点的火车票价格。假设有些路线多达 10 个站点，而其他路线只有两个。五条路线中的每一条都可以用多维数组中的一行来表示。然后，对于列，你有两个合乎逻辑的选择：

> 你可以创建一个矩形二维数组，每行允许 10 列。在某些行中，多达 8 列将为空，因为有些路线只有两个站点。
> 你可以创建一个锯齿二维数组，每行允许不同数量的列。图 5-18 展示了如何实现此选项。

```csharp
double[][] tickets = {
new double[] {5.50, 6.75, 7.95, 9.00, 12.00,
13.00, 14.50, 17.00, 19.00, 20.25},
new double[] {5.00, 6.00},
new double[] {7.50, 9.00, 9.95, 12.00, 13.00, 14.00},
new double[] {3.50, 6.45, 9.95, 10.00, 12.75},
new double[] {15.00, 16.00} };
```

图 5-18 锯齿二维数组

## 第五章

图 5-18 中的数组包含五个独立的一维数组。数据类型后使用两个方括号。然后，在数组中，每行都需要自己的 new 运算符和数据类型。要引用锯齿数组元素，需在数组名后使用两组方括号——例如，tickets[route][stop]。在图 5-18 中，tickets[0][0] 的值为 5.50，tickets[0][1] 的值为 6.75，tickets[0][2] 的值为 7.95。tickets[1][0] 的值为 5.00，tickets[1][1] 的值为 6.00。引用 tickets[1][2] 是无效的，因为第二行中没有第 2 列（也就是说，第二趟火车路线只有两个站点，而不是三个）。

## TTF

## 两个真相和一个谎言：使用多维数组

- 1. 矩形数组的列数与行数相同。
- 2. 以下数组包含两行三列：
  ```csharp
  int[,] departments = { {12, 54, 16}, {22, 44, 71} };
  ```
- 3. 锯齿数组是一个一维数组，其中每个元素都是另一个数组。

错误的陈述是 #1。矩形数组每行的列数相同，但行数和列数可能不同。

## 亲自动手

### 创建和使用数组

在接下来的步骤中，你将创建一个小数组来了解数组的用法。该数组将存储四类员工的薪资率。

### 创建使用数组的程序：

- 1. 在文本编辑器中打开一个新文本文件。
- 2. 输入以下内容以开始演示数组用法的类：
  ```csharp
  using System;
  public class ArrayDemo1
  {
      public static void Main()
      {
      }
  ```
- 3. 输入以下内容来声明并创建一个可容纳四个 double 值的数组：
  ```csharp
  double[] payRate;
  payRate = new double[4];
  ```
- 4. 逐个为四个 payRate 数组元素赋值，输入以下内容：
  ```csharp
  payRate[0] = 6.00;
  payRate[1] = 7.35;
  payRate[2] = 8.12;
  payRate[3] = 12.45;
  ```

- 5. 为确认已分配四个值，请使用以下代码逐个打印薪资率：

```csharp
Console.WriteLine("Pay rate {0} is {1}",
    0, payRate[0].ToString("C"));
Console.WriteLine("Pay rate {0} is {1}",
    1, payRate[1].ToString("C"));
Console.WriteLine("Pay rate {0} is {1}",
    2, payRate[2].ToString("C"));
Console.WriteLine("Pay rate {0} is {1}",
    3, payRate[3].ToString("C"));
```

- 6. 添加结束 Main() 方法和 ArrayDemo1 类的两个右花括号。

- 7. 将程序另存为 ArrayDemo1.cs。

- 8. 编译并运行程序。程序的输出显示在图 5-19 中。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_213_0.png)

图 5-19 ArrayDemo1 程序的输出

### 初始化数组

接下来，你将修改 ArrayDemo1 程序，以初始化 double 数组，而不是分步声明数组并稍后赋值。

### 初始化 double 数组：

- 1. 在文本编辑器中打开 ArrayDemo1.cs 文件，并立即将其另存为 ArrayDemo2.cs。将类名从 ArrayDemo1 改为 ArrayDemo2。

- 2. 删除 Main() 方法中的前六条语句；这些语句声明数组、实例化数组并赋四个值。用一条完成相同任务的语句替换它们：

```csharp
double[] payRate = { 6.00, 7.35, 8.12, 12.45 };
```

- 3. 保存、编译并执行程序。输出与图 5-19 中的相同。

### 使用 for 循环处理数组

接下来，你将修改 ArrayDemo2 程序以使用 for 循环处理数组。

### 使用 for 循环处理数组：

- 1. 在文本编辑器中打开 ArrayDemo2.cs 文件，并立即将其另存为 ArrayDemo3.cs。将类名改为 ArrayDemo3。

- 2. 删除打印四个数组值的四条 `WriteLine()` 语句，并用以下 `for` 循环替换它们：

```csharp
for(int x = 0; x < 4; ++x)
 Console.WriteLine("Pay rate {0} is {1}",
 x, payRate[x].ToString("C"));
```

在此版本的语句中，随着 x 从 0 变化到 3，x 的值和 payRate[x] 的值都会显示。

- 3. 保存、编译并运行程序。同样，输出与图 5-19 中的相同。

### 将 Length 属性与数组一起使用

接下来，你将修改 ArrayDemo3 程序以使用 Length 属性。这样，如果以后更改数组大小，`for` 循环就不需要做任何更改——Length 字段会自动更新以保存数组的当前大小。

### 使用 Length 属性：

- 1. 在文本编辑器中打开 ArrayDemo3.cs 文件，并立即将其另存为 ArrayDemo4.cs。将类名改为 ArrayDemo4。
- 2. 在打印数组元素的 `for` 语句中，将 4 改为 `payRate.Length`。
- 3. 保存、编译并执行程序。输出与图 5-19 中的相同。
- 4. 在薪资率列表末尾，插入一个逗号和一个新的第五个费率 22.22。
- 5. 保存程序，然后再次编译并执行它。输出如图 5-20 所示。尽管你只是添加了一个新的薪资率，而没有对程序做任何其他调整，但所有五个薪资率都能正确打印，因为 C# 调整了 Length 属性。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_214_0.png)

图 5-20 ArrayDemo4 程序的输出

### 使用 Sort() 和 Reverse() 方法

在接下来的步骤中，你将创建一个整数数组，并使用 Sort() 和 Reverse() 方法来操作它。

