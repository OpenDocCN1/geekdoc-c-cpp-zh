

```
// Main method begins app execution
static void Main()
{
   // one-dimensional array of student grades
   int[] gradesArray = {87, 68, 94, 100, 83, 78, 85, 91, 76, 87};
   var myGradeBook = new GradeBook(
      "CS101 Introduction to C++ Programming", gradesArray);
   myGradeBook.DisplayMessage();
   myGradeBook.ProcessGrades();
}
```

图 8.16 | 使用成绩数组创建 GradeBook 对象。（第 2 部分，共 2 部分。）

## 8.9 多维数组

二维数组常用于表示以行和列排列信息的值的表格。要标识特定表格元素，必须指定两个索引。按照惯例，第一个索引标识元素的行，第二个索引标识其列。（多维数组可以有超过两个维度，但此类数组超出了本书的范围。）C# 支持两种二维数组——矩形数组和交错数组。

### 8.9.1 矩形数组

矩形数组用于以行和列的形式表示信息表格，其中每行具有相同数量的列。图 8.17 说明了一个名为 a 的矩形数组，包含三行四列——即三乘四数组。一般来说，具有 m 行和 n 列的数组称为 m 乘 n 数组。

| | 第 0 列 | 第 1 列 | 第 2 列 | 第 3 列 |
|---|---|---|---|---|
| 第 0 行 | a[0, 0] | a[0, 1] | a[0, 2] | a[0, 3] |
| 第 1 行 | a[1, 0] | a[1, 1] | a[1, 2] | a[1, 3] |
| 第 2 行 | a[2, 0] | a[2, 1] | a[2, 2] | a[2, 3] |

图 8.17 | 具有三行四列的矩形数组。

### 二维矩形数组的数组访问表达式

图 8.17 中数组 a 的每个元素都由形式为 a[row, column] 的数组访问表达式标识；a 是数组的名称，row 和 column 是按行号和列号唯一标识数组 a 中每个元素的索引。第 0 行中的元素名称的第一个索引均为 0，第 3 列中的元素名称的第二个索引均为 3。

### 二维矩形数组的数组初始化器

与一维数组一样，多维数组可以在声明中使用数组初始化器进行初始化。具有两行两列的矩形数组 b 可以使用嵌套数组初始化器按如下方式声明和初始化：

```
int[,] b = { { 1, 2 }, { 3, 4 } };
```

初始化器值按行用大括号分组。因此，1 和 2 分别初始化 b[0, 0] 和 b[0, 1]，3 和 4 分别初始化 b[1, 0] 和 b[1, 1]。编译器会计算初始化器列表中嵌套数组初始化器的数量（由两组内部大括号表示，不包括外部大括号），以确定数组 b 的行数。编译器会计算某行嵌套数组初始化器中的初始化器值，以确定该行的列数（两个）。如果每行中的初始化器数量不相同，编译器会生成错误，因为矩形数组的每一行必须具有相同的长度（即相同的列数）。

### 8.9.2 交错数组

交错数组作为一维数组维护，其中每个元素引用一个一维数组。交错数组的表示方式使其非常灵活，因为数组中行的长度不必相同。例如，交错数组可用于存储单个学生在多个课程中的考试成绩，其中考试次数可能因课程而异。

### 二维交错数组的数组初始化器

我们可以使用形式为 arrayName[row][column] 的数组访问表达式来访问交错数组中的元素——这与矩形数组的数组访问表达式类似，但每个维度都有一组单独的方括号。具有三行不同长度的交错数组可以按如下方式声明和初始化：

```
int[][] jagged = { new int[] { 1, 2 },
new int[] { 3 },
new int[] { 4, 5, 6 } };
```

在此语句中，1 和 2 分别初始化 jagged[0][0] 和 jagged[0][1]；3 初始化 jagged[1][0]；4、5 和 6 分别初始化 jagged[2][0]、jagged[2][1] 和 jagged[2][2]。因此，前面声明中的数组 jagged 实际上由四个独立的一维数组组成——一个表示行，一个包含第一行的值 (1, 2)，一个包含第二行的值 ({3})，一个包含第三行的值 (4, 5, 6)。因此，数组 jagged 本身是一个包含三个元素的数组，每个元素都是对 int 值的一维数组的引用。

### 内存中二维交错数组的图示

观察矩形数组和交错数组的数组创建表达式之间的差异。紧跟在 jagged 类型后面的两组方括号表示这是一个 int 数组的数组。此外，在数组初始化器中，C# 要求使用 new 关键字为每一行创建一个数组对象。图 8.18 说明了声明和初始化后的数组引用 jagged。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_371_0.png)

图 8.18 | 具有三行不同长度的交错数组。

### 使用数组创建表达式创建二维数组

可以使用数组创建表达式创建矩形数组。例如，以下行声明变量 b 并将其分配给一个三乘四矩形数组的引用：

```
int[,] b;
b = new int[3, 4];
```

在此示例中，我们使用字面量值 3 和 4 分别指定行数和列数，但这不是必需的——应用程序也可以使用变量和表达式来指定数组维度。与一维数组一样，矩形数组的元素在创建数组对象时进行初始化。

交错数组不能使用单个数组创建表达式完全创建。以下语句是语法错误：

```
int[][] c = new int[2][5]; // error
```

相反，交错数组中的每个一维数组必须分别初始化。交错数组可以按如下方式创建：

```
int[][] c;
c = new int[2][]; // create 2 rows
c[0] = new int[5]; // create 5 columns for row 0
c[1] = new int[3]; // create 3 columns for row 1
```

前面的语句创建了一个具有两行的交错数组。第 0 行有五列，第 1 行有三列。

### 8.9.3 二维数组示例：显示元素值

图 8.19 演示了如何使用数组初始化器初始化矩形数组和交错数组，并使用嵌套 for 循环遍历数组（即访问每个数组的每个元素）。类 InitArray 的 main 方法创建两个数组。第 12 行使用嵌套数组初始化器初始化变量 rectangular，其中第 0 行的值为 1、2 和 3，第 1 行的值为 4、5 和 6。第 17–19 行使用不同长度的嵌套初始化器初始化变量 jagged。在此示例中，初始化器使用 new 关键字为每一行创建一个一维数组。第 0 行初始化为具有两个元素，值分别为 1 和 2。第 1 行初始化为具有一个元素，值为 3。第 2 行初始化为具有三个元素，值分别为 4、5 和 6。

```csharp
// Fig. 8.19: InitArray.cs
// Initializing rectangular and jagged arrays.
using System;

class InitArray
{
   // Create and output rectangular and jagged arrays
   static void Main()
   {
      // rectangular arrays,
      // every row must be the same length.
      int[,] rectangular = {{1, 2, 3}, {4, 5, 6}};

      // jagged arrays
      // we need to use "new [][]" for every row,
      // but every row does not need to be the same length.
      int[][] jagged = {new int[] {1, 2},
                         new int[] {3},
                         new int[] {4, 5, 6}};

      OutputArray(rectangular); // displays array rectangular by row
      Console.WriteLine(); // output a blank line
      OutputArray(jagged); // displays array jagged by row
   }

   // output rows and columns of a rectangular array
   static void OutputArray(int[,] array)
   {
      Console.WriteLine("Values in the rectangular array by row");

      // loop through array's rows
      for (var row = 0; row < array.GetLength(0); ++row)
      {
         // loop through columns of current row
         for (var column = 0; column < array.GetLength(1); ++column)
         {
            Console.Write("{array[row, column]} ");
         }
      }
      Console.WriteLine(); // start new line of output
   }

   // output rows and columns of a jagged array
   static void OutputArray(int[][] array)
   {
      Console.WriteLine("Values in the jagged array by row");

      // loop through each row
      foreach (var row in array)
   }
```

