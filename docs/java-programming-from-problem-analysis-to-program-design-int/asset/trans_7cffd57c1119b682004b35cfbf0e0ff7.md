

本程序的工作原理如下。第 7 行的语句创建包含 100 个元素的数组 dice，每个元素都是类 RollDie 对象的引用。第 8 行的语句创建数组 rollCount，用于存储每个数字被掷出的次数。第 10 行的 for 循环实例化并初始化数组 dice 的每个元素。第 16 行的 for 循环获取每个骰子掷出的数字，并统计每个数字被掷出的次数。该循环还输出掷出的数字，每行 34 个数字。第 26 行的 for 循环输出每个数字被掷出的次数，并确定最大掷出次数。第 33 行的 for 循环输出被掷出次数最多的数字。

## 数组和可变长度参数列表（可选）

在第 7 章中，我们编写了方法 larger 来确定两个数字中较大的一个。同样，我们可以编写方法来确定三个数字、四个数字、五个数字等等中最大的一个。此外，利用方法重载机制，这些方法都可以命名为 largest。例如，我们可以编写以下几个这样的方法，其标题如下：

```
public static double largest(double x, double y)
public static double largest(double x, double y, double z)
public static double largest(double x, double y, double z,
                                 double u)
public static double largest(double x, double y, double z,
                                 double u, double v)
public static double largest(double x, double y, double z,
                                 double u, double v, double w)
```

然而，这要求我们编写每个方法的定义。Java 通过提供可变长度形式参数（列表）来简化此过程。声明可变长度形式参数（列表）的语法是：

```
dataType ... identifier
```

其中 dataType 是类型的名称，例如原始数据类型、Java 类或用户定义的数据类型。请注意此语法中的省略号；它是语法的一部分。例如，请考虑以下形式参数声明：

```
double ... numList
```

该语句将 numList 声明为可变长度形式参数。实际上，numList 是一个数组，其中每个元素的类型为 double，列表中的元素个数取决于传递给 numList 的参数个数。

请考虑以下方法定义：

```
public static double largest(double ... list)
{
    double max;
    if (list.length != 0)
    {
        max = list[0];
        for (int index = 1; index < list.length; index++)
        {
            if (max < list[index])
                max = list[index];
        }
        return max;
    }
    return 0.0;
}
```

方法 largest 的形式参数列表是可变长度的。在调用方法 largest 时，可以指定任意数量的 double 类型实际参数，或一个 double 类型的数组。如果方法 largest 的实际参数为 double 类型，则实际参数的值将被放入数组 list 中。由于实际参数的个数可以为零（此时 list 的长度为 0），在确定 list 中的最大数字之前，我们先检查 list 的长度是否为 0。

请考虑以下语句：

```
double num1 = largest(34, 56);            //Line 1
double num2 = largest(12.56, 84, 92);     //Line 2
double num3 = largest(98.32, 77, 64.67, 56); //Line 3
System.out.println(largest(22.50, 67.78, 92.58, 45, 34, 56)); //Line 4

double[] numberList = {18.50, 44, 56.23, 17.89,
                       92.34, 112.0, 77, 11, 22,
                       86.62};                              //Line 5
System.out.println(largest(numberList));              //Line 6
```

在第 1 行，方法 largest 被调用时传入两个参数；在第 2 行传入三个参数；在第 3 行传入四个参数；在第 4 行传入六个参数。在第 6 行，方法 largest 的实际参数是数组 numberList。

示例 9-10 进一步说明了方法 largest 在程序中的使用方法。

### 示例 9-10

```
//Program: Largest of a set of numbers
import java.util.*;
public class LargestNumber
{
public static void main(String[] args)
{
double[] numberList = {23, 45.5, 89, 34, 92.78,
36, 90, 120.89, 97, 23,
90, 89}; //Line 1
System.out.println("Line 2: The larger of 5.6 "
+ "and 10.8 is "
+ largest(5.6, 10.8)); //Line 2
System.out.println("Line 3: The largest of 23, "
+ "78, and 56 is "
+ largest(23, 78, 56)); //Line 3
System.out.println("Line 4: The largest of 93, "
+ "28, 83, and 66 is "
+ largest(93, 28, 83, 66)); //Line 4
System.out.println("Line 5: The largest of 22.5, "
+ "12.34, 56.74, 78, "
+ "98.45, 25, 78, 23 and 36 is "
+ largest(22.5, 12.34, 56.34,
78, 98.45, 25, 78,
23, 36)); //Line 5
System.out.println("Line 6: The largest "
+ "number in numList is "
+ largest(numberList)); //Line 6
System.out.println("Line 7: A call to the method "
+ "largest with an empty "
+ "list parameter "
+ "returns the value "
+ largest()); //Line 7
}
public static double largest(double ... numList)
{
double max;
```

```
if (numList.length != 0)
{
   max = numList[0];
   for (int index = 1; index < numList.length; index++)
   {
      if (max < numList [index])
         max = numList [index];
   }
   return max;
}
return 0.0;
}
```

### 示例运行：

第 2 行：5.6 和 10.9 中最大的是 10.8
第 3 行：23、78 和 56 中最大的是 78.0
第 4 行：93、28、83 和 66 中最大的是 93.0
第 5 行：22.5、12.34、56.34、78、
   98.45、25、78、23 和 36 中最大的是 98.45
第 6 行：numList 中最大的数字是 120.89
第 7 行：使用空参数列表调用方法 largest
   返回的值是 0.0

在前面的程序中，第 2 行调用方法 largest 时传入两个参数；第 3 行传入三个参数；第 4 行传入四个参数；第 5 行传入九个参数。请注意，在第 6 行，方法 largest 是使用数字数组调用的，但在第 7 行它是不带参数调用的。

正如你可以使用原始数据类型作为可变长度形式参数（列表）来创建方法一样。示例 9-11 和 9-12 将向你展示如何操作。首先，我们规定在使用可变长度形式参数列表时应遵循的一些规则。

- 1. 方法可以同时拥有可变长度形式参数和其他形式参数。例如，请考虑以下方法标题：
   `public static void myMethod(String name, double num, int ... intList)`
   形式参数 name 的类型为 String，形式参数 num 的类型为 double，形式参数 intList 是可变长度的。与 intList 对应的实际参数可以是 int 数组，也可以是任意数量的 int 变量和/或 int 值。

- 2. 方法最多只能有一个可变长度形式参数。

- 3. 如果方法同时拥有可变长度形式参数和其他类型的形式参数，则可变长度形式参数必须是形式参数列表中的最后一个形式参数。

在给出更多带有可变长度形式参数列表的方法示例之前，我们先说明以下几点。

处理数组元素的一种方法是从第一个元素开始，使用初始化为 0 的索引变量和一个循环，逐个处理元素。例如，要处理数组 list 的元素，可以使用如下 for 循环：

```
for (int index = 0; index < list.length; index++)
//process list[index]
```

事实上，本章使用这类循环来处理数组的元素。Java 的最新版本提供了一种特殊的 for 循环，用于处理对象（例如数组）的元素。使用此 for 循环处理数组元素的语法是：

```
for (dataType identifier : arrayName)
statements
```

其中 identifier 是一个变量，identifier 的数据类型与数组元素的数据类型相同。这种形式的 for 循环称为 foreach 循环。

例如，假设 list 是一个数组，每个元素的类型为 double，sum 是一个 double 变量。以下代码计算 list 元素的总和：

```
sum = 0; //line 1
for (double num : list) //line 2
sum = sum + num; //line 3
```

第 2 行的 for 语句表示对 list 中的每个 num 执行循环。标识符 num 初始化为 list[0]。在下一次迭代中，num 的值为 list[1]，以此类推。

使用 foreach 循环，示例 9-10 中方法 largest 的 for 循环可以写成：

```
for (double num : list)
{
if (max < num)
max = num;
}
```

（使用 foreach 循环来确定 list 中最大元素的修改版程序，名为 LargestNumberVersionII.java，可在 Additional Student Files 中找到，网址为 www.cengagebrain.com。）

示例 9-11 表明，方法的可变长度形式参数（列表）可以是对象。此示例使用在第 8 章中设计的类 Clock。

