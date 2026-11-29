

| 红桃A | 红桃10 | 红桃2 | 梅花2 |
| :--- | :--- | :--- | :--- |
| 红桃J | 黑桃9 | 红桃4 | 梅花7 |
| 黑桃Q | 方块7 | 方块5 | 梅花A |
| 梅花4 | 方块10 | 梅花J | 方块6 |
| 方块8 | 红桃K | 梅花3 | 黑桃K |
| 方块K | 黑桃6 | 黑桃2 | 黑桃5 |
| 梅花Q | 梅花K | 方块2 | 红桃Q |
| 方块A | 方块J | 梅花2 | 红桃7 |
| 方块Q | 方块J | 方块4 | 方块9 |
| 红桃9 | 红桃3 | 梅花6 | 红桃8 |

图 8.12 | 卡片洗牌和发牌应用。（第 2 部分，共 2 部分）

## 8.7 将数组和数组元素传递给方法

要将数组参数传递给方法，请指定数组名称，不带任何方括号。例如，如果 hourlyTemperatures 声明为

```
var hourlyTemperatures = new double[24];
```

则方法调用

```
ModifyArray(hourlyTemperatures);
```

将数组 hourlyTemperatures 的引用传递给方法 ModifyArray。每个数组对象“都知道”其自身长度（并通过其 Length 属性使其可用）。因此，当我们将数组对象的引用传递给方法时，无需将数组长度作为额外参数传递。

### 指定数组参数

为了让方法通过方法调用接收数组引用，方法的参数列表必须指定一个数组参数。例如，方法 ModifyArray 的方法标头可以写成

```
void ModifyArray(double[] b)
```

表示 ModifyArray 在参数 b 中接收 double 数组的引用。方法调用传递数组 hourlyTemperatures 的引用，因此当被调用方法使用变量 b 时，它引用与调用方法中的 hourlyTemperatures 相同的数组对象。

### 按值传递与按引用传递

当参数是整个数组或引用类型的单个数组元素时，被调用方法接收引用的副本。但是，当方法的参数是值类型的单个数组元素时，被调用方法接收元素值的副本。要将单个数组元素传递给方法，请使用数组的索引名称作为参数（例如，hourlyTemperatures[21]）。如果要按引用传递值类型数组元素给方法，必须使用 ref 关键字，如第 7.18 节所示。

### 传递整个数组与传递单个数组元素

图 8.13 演示了传递整个数组与传递值类型数组元素给方法之间的区别。第 16–19 行的 foreach 语句输出数组的五个 int 元素。第 21 行调用方法 ModifyArray，将数组作为参数传递。方法 ModifyArray（第 38–44 行）接收数组引用的副本，并使用该引用将数组的每个元素乘以 2。为了证明数组的元素（在 Main 中）已被修改，第 25–28 行的 foreach 语句再次输出数组的五个元素。如输出所示，方法 ModifyArray 使每个元素的值翻倍。

```
1 // Fig. 8.13: PassArray.cs
2 // Passing arrays and individual array elements to methods.
3 using System;
4
5 class PassArray
6 {
7 // Main creates array and calls ModifyArray and ModifyElement
8 static void Main()
9 {
10 int[] array = { 1, 2, 3, 4, 5 };
11
12 Console.WriteLine("Effects of passing reference to entire array:\n" +
13 Console.WriteLine("The values of the original array are:");
14
15 // output original array elements
16 foreach (var value in array)
17 {
18 Console.Write($"{value}");
19 }
20 }
21
22 ModifyArray(array); // pass array reference
23 Console.WriteLine("\n\nThe values of the modified array are:");
24
25 // output modified array elements
26 foreach (var value in array)
27 {
28 Console.Write($"{value}");
29 }
30
31 Console.WriteLine($"\n\nEffects of passing array element value:\n" +
32 $"array[3] before ModifyElement: {array[3]}");
33
34 ModifyElement(array[3]); // attempt to modify array[3]
35 Console.WriteLine($"array[3] after ModifyElement: {array[3]}");
36 }
37
38 // multiply each element of an array by 2
39 static void ModifyArray(int[] array2)
40 {
41 for (var counter = 0; counter < array2.Length; ++counter)
42 {
43 array2[counter] *= 2;
44 }
45 }
```

图 8.13 | 将数组和单个数组元素传递给方法。（第 1 部分，共 2 部分）

```
// multiply argument by 2
static void ModifyElement(int element)
{
    element *= 2;
    Console.WriteLine($"Value of element in ModifyElement: {element}");
}
}
```

```
Effects of passing reference to entire array:
The values of the original array are:
1 2 3 4 5

The values of the modified array are:
2 4 6 8 10

Effects of passing array element value:
array[3] before ModifyElement: 8
Value of element in ModifyElement: 16
array[3] after ModifyElement: 8
```

图 8.13 | 将数组和单个数组元素传递给方法。（第 2 部分，共 2 部分）

图 8.13 接下来演示，当将单个值类型数组元素的副本传递给方法时，在被调用方法中修改副本不会影响调用方法中该元素的原始值。为了显示调用方法 ModifyElement 之前 array[3] 的值，第 30–31 行显示 array[3] 的值，即 8。第 33 行调用方法 ModifyElement（第 47–51 行）并将 array[3] 作为参数传递。请记住，array[3] 实际上是数组中的 int 值（8）。因此，应用传递 array[3] 值的副本。方法 ModifyElement 将作为参数接收的值乘以 2，将结果存储在其参数 element 中，然后输出 element 的值（16）。由于方法参数（如局部变量）在声明它们的方法执行完毕后将不复存在，因此当方法 ModifyElement 终止时，方法参数 element 被销毁。当应用将控制权返回给 Main 时，第 34 行显示 array[3] 的未修改值（即 8）。

## 8.8 案例研究：使用数组存储成绩的 GradeBook

我们现在介绍 GradeBook 类的第一个版本，教师可以使用它来维护学生的考试成绩，并显示包含成绩、班级平均分、最低分、最高分和成绩分布条形图的成绩报告。本节介绍的 GradeBook 类版本将一次考试的成绩存储在一维数组中。在第 8.10 节中，我们将介绍 GradeBook 类的第二个版本，该版本使用二维数组存储学生多次考试的成绩。

### 在 GradeBook 类中将学生成绩存储在数组中

图 8.14 显示了汇总我们存储在 GradeBook 类对象（图 8.15）中的 10 个成绩的输出，该对象使用整数数组存储 10 名学生一次考试的成绩。数组 grades 在图 8.15 的第 7 行声明为实例变量——因此，每个 GradeBook 对象维护自己的成绩集。

```
Welcome to the grade book for
CS101 Introduction to C# Programming!

The grades are:

Student 1: 87
Student 2: 68
Student 3: 94
Student 4: 100
Student 5: 83
Student 6: 78
Student 7: 85
Student 8: 91
Student 9: 76
Student 10: 87

Class average is 84.90
Lowest grade is 68
Highest grade is 100

Grade distribution:
00-09:
10-19:
20-29:
30-39:
40-49:
50-59:
60-69: *
70-79: ***
80-89: ****
90-99: *
100: *
```

图 8.14 | 存储一次考试成绩在数组中的 GradeBook 示例的输出。

```
// Fig. 8.15: GradeBook.cs

// Grade book using an array to store test grades.
using System;

class GradeBook
{
   private int[] grades; // array of student grades

   // getter-only auto-implemented property CourseName
   public string CourseName { get; }

   // two-parameter constructor initializes
   // auto-implemented property CourseName and grades array
   public GradeBook(string name, int[] gradesArray)
   {
      CourseName = name; // set CourseName to name
      grades = gradesArray; // initialize grades array
   }
```

图 8.15 | 使用数组存储测试成绩的成绩簿。（第 1 部分，共 4 部分）。

