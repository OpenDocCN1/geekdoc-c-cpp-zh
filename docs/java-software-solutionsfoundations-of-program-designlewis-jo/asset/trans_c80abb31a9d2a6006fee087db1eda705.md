

## 自我复习问题（参见附录 N 中的答案）

- SR 8.17 什么是命令行参数？
- SR 8.18 编写一个 main 方法，用于输出程序前两个命令行参数的字符串长度之和。
- SR 8.19 编写一个 main 方法，用于输出程序前两个命令行参数（均为整数）的值之和。

## 8.5 可变长度参数列表

假设我们想要设计一个方法，在每次调用时处理不同数量的数据。例如，让我们设计一个名为 average 的方法，它接受若干个整数值并返回它们的平均值。在一次方法调用中，我们可能传入三个整数给 average：

```
mean1 = average(42, 69, 37);
```

在同一方法的另一次调用中，我们可能传入七个整数给 average：

```
mean2 = average(35, 43, 93, 23, 40, 21, 75);
```

### 关键概念

Java 方法可以定义为接受可变数量的参数。

为了实现这一点，我们可以定义 average 方法的重载版本，但这要求我们知道可能存在的最大参数数量，并为每种可能性创建单独的方法版本。或者，我们可以定义方法以接受一个整数数组，每次调用的数组大小可以不同。但这要求在调用方法中将整数打包成数组并传入一个参数。

Java 提供了一种定义接受可变长度参数列表的方法的方式。通过在方法的形式参数列表中使用一些特殊语法，我们可以定义方法以接受任意数量的参数。参数会自动放入数组中，以便在方法中轻松处理。例如，average 方法可以编写如下：

```
public double average (int ... list)
{
   double result = 0.0;

   if (list.length != 0)
   {
       int sum = 0;
       for (int num : list)
           sum += num;
       result = (double)sum / list.length;
   }

   return result;
}
```

注意形式参数的定义方式。省略号（三个连续的句点）表示该方法接受可变数量的参数。在此例中，该方法接受任意数量的 int 参数，并自动将其放入名为 list 的数组中。在方法中，我们正常处理该数组。

现在我们可以向 average 方法传递任意数量的 int 参数，包括不传递任何参数。这就是为什么在计算平均值之前，我们会检查数组的长度是否为零。

多个参数的类型可以是任何原始类型或对象类型。例如，以下方法接受并打印多个 Grade 对象（我们在本章前面定义了 Grade 类）：

```
public void printGrades (Grade ... grades)
{
    for (Grade letterGrade : grades)
        System.out.println (letterGrade);
}
```

接受可变数量参数的方法也可以接受其他参数。例如，以下方法接受一个 int、一个 String 对象，然后是一组可变数量的 double 值，这些值将存储在名为 nums 的数组中：

```
public void test (int count, String name, double ... nums)
{
    // whatever
}
```

可变参数必须位于形式参数的最后。单个方法不能接受两组可变参数。

构造函数也可以设置为接受可变数量的参数。清单 8.11 所示的程序创建两个 Family 对象，将可变数量的字符串（表示家庭成员姓名）传入 Family 构造函数。

### 清单 8.11

```
// **********************************************************
// VariableParameters.java Author: Lewis/Loftus
// Demonstrates the use of a variable length parameter list.
// **********************************************************

public class VariableParameters
{
   // Creates two Family objects using a constructor that accepts
   // a variable number of String objects as parameters.
   public static void main (String[] args)
   {
      Family lewis = new Family ("John", "Sharon", "Justin", "Kayla",
                                 "Nathan", "Samantha");

      Family camden = new Family ("Stephen", "Annie", "Matt", "Mary",
                                  "Simon", "Lucy", "Ruthie", "Sam", "David");

      System.out.println(lewis);
      System.out.println();
      System.out.println(camden);
   }
}
```

### 输出

John
Sharon
Justin
Kayla
Nathan
Samantha

Stephen
Annie
Matt
Mary
Simon
Lucy
Ruthie
Sam
David

### 清单 8.12

```
//********************************************************
//  Family.java       Author: Lewis/Loftus
//
//  Demonstrates the use of variable length parameter lists.
//********************************************************

public class Family
{
   private String[] members;

   //----------------------------------------------------------
   //  Constructor: Sets up this family by storing the (possibly
   //  multiple) names that are passed in as parameters.
   //----------------------------------------------------------
   public Family (String ... names)
   {
      members = names;
   }

   //----------------------------------------------------------
   //  Returns a string representation of this family.
   //----------------------------------------------------------
   public String toString()
   {
      String result = "";

      for (String name : members)
         result += name + "\n";

      return result;
   }
}
```

Family 类如清单 8.12 所示。构造函数仅存储对数组参数的引用，直到需要时才使用。通过为构造函数使用可变长度参数列表，我们使创建任意大小的家庭变得容易。

### 自我复习问题（参见附录 N 中的答案）

- SR 8.20 Java 方法如何拥有可变长度参数列表？

- SR 8.21 编写一个名为 distance 的方法，它接受多个整数参数（每个代表旅程一段的距离），并返回行程的总距离。

- SR 8.22 编写一个名为 travelTime 的方法，它接受一个表示平均速度的整数参数，后跟多个整数参数（每个代表旅程一段的距离），并返回行程的总时间。

## 8.6 二维数组

迄今为止我们考察的所有数组都是一维数组，因为它们表示一个简单的值列表。正如名称所暗示的，二维数组在两个维度上具有值，通常被视为表格的行和列。图 8.4 以图形方式比较了一维数组与二维数组。我们必须使用两个索引来引用二维数组中的一个值，一个指定行，另一个指定列。

方括号用于表示数组中的每个维度。因此，存储整数的二维数组的类型是 int[][]。从技术上讲，Java 将二维数组表示为数组的数组。二维整数数组实际上是对一维整数数组的引用的一维数组。

清单 8.13 所示的 TwoDArray 程序实例化了一个整数的二维数组。与一维数组一样，维度的大小在创建数组时指定。维度的大小可以不同。

TwoDArray 程序使用嵌套 for 循环将值加载到数组中，并以表格格式打印这些值。仔细跟踪处理过程，以了解嵌套循环最终如何访问二维数组中的每个元素。请注意，外层循环由 table.length 控制，它表示行数，而内层循环由 table[row].length 控制，它表示该行中的列数。

![](img/1efaab5d34a978460f04ec9facb45c1a_432_0.png)

图 8.4 一维数组和二维数组

