

```java
default:
    System.out.println("Invalid input.");
}
while (choice != 99);
}
```

```java
public static void showChoices()
{
    System.out.println("Enter--");
    System.out.println("1: To convert from inches to "
    + "centimeters.");
    System.out.println("2: To convert from centimeters to "
    + "inches.");
    System.out.println("99: To quit the program.");
}
```

```java
public static int inchesToCentimeters(int in)
{
    return (int) (in * CONVERSION);
}
```

```java
public static int centToInches(int ct)
{
    return (int) (ct / CONVERSION);
}
```

```

## 示例运行：（在此示例运行中，用户输入被遮阴。）

```
Enter--
1: To convert from inches to centimeters.
2: To convert from centimeters to inches.
99: To quit the program.
2
Enter centimeters: 34

34 centimeter(s) =  13 inch(es)
Enter--
1: To convert from inches to centimeters.
2: To convert from centimeters to inches.
99: To quit the program.
1
Enter inches: 45

45 inch(es) = 114 centimeter(s)
Enter--
1: To convert from inches to centimeters.
2: To convert from centimeters to inches.
99: To quit the program.
99
```

方法 main 中的 do...while 循环将继续执行，只要用户未输入 99，这允许用户随意运行程序。前述示例运行不言自明。

## 方法重载：简介

在 Java 中，类中可以有多个同名方法。这称为**方法重载**或**重载方法名**。在阐述重载方法的规则之前，让我们先定义以下内容：

如果两个方法都具有以下特征，则认为它们具有**不同的形式参数列表**：

- 形式参数的数量不同，或
- 如果形式参数的数量相同，那么按列出的顺序，形式参数的数据类型必须在至少一个位置上不同。

例如，考虑以下方法标题：

```
public void methodOne(int x)
public void methodTwo(int x, double y)
public void methodThree(double y, int x)
public int methodFour(char ch, int x, double y)
public int methodFive(char ch, int x, String name)
```

这些方法都具有不同的形式参数列表。

现在考虑以下标题：

```
public void methodSix(int x, double y, char ch)
public void methodSeven(int one, double u, char firstCh)
```

方法 methodSix 和 methodSeven 都有三个形式参数，且对应参数的数据类型相同。因此，这些方法具有相同的形式参数列表。

要在类中重载方法名，该类中方法的任何两个定义都必须具有不同的形式参数列表。

**方法重载：** 在类中创建多个同名方法。

方法的**签名**由方法名及其形式参数列表组成。如果两个方法名称不同或形式参数列表不同，则它们具有不同的签名。（注意，方法的签名不包括方法的返回类型。）

如果方法名被重载，那么所有同名方法如果具有不同的形式参数列表，则它们具有不同的签名。因此，以下方法标题正确地重载了方法 methodXYZ：

```
public void methodXYZ ()
public void methodXYZ (int x, double y)
public void methodXYZ (double one, int y)
public void methodXYZ (int x, double y, char ch)
```

考虑以下方法标题以重载方法 methodABC：

```
public void methodABC (int x, double y)
public int methodABC (int x, double y)
```

这两个方法标题具有相同的名称和相同的形式参数列表。因此，这些用于重载方法 methodABC 的方法标题是不正确的。在这种情况下，编译器将生成语法错误。（注意，这些方法标题的返回类型不同。）

如果方法名被重载，那么在调用该方法时，方法的形式参数列表决定执行哪个方法。

> 某些作者将方法的签名定义为形式参数列表；其他作者则认为方法的整个标题即为其签名。在本书中，方法的签名由方法名及其形式参数列表组成。如果方法名不同，那么编译器自然可以毫无问题地识别调用的是哪个方法并正确翻译代码。但是，如果方法名被重载，那么如前所述，方法的形式参数列表决定哪个方法的方法体执行。

假设你需要编写一个方法来确定两个项目中的较大者。这两个项目可以是整数、浮点数、字符或字符串。你可以按以下方式编写多个方法（我们仅给出方法标题）：

```
int largerInt (int x, int y)
char largerChar (char first, char second)
double largerDouble (double u, double v)
String largerString (String first, String second)
```

方法 largerInt 确定两个整数中的较大者，方法 largerChar 确定两个字符中的较大者，以此类推。所有这些方法都执行类似的操作。与其给这些方法起不同的名称，不如为每个方法使用相同的名称——例如，larger——也就是说，你可以按以下方式重载方法 larger：

```
int larger (int x, int y)
char larger (char first, char second)
double larger (double u, double v)
String larger (String first, String second)
```

例如，如果调用是 larger(5, 3)，则第一个方法执行，因为实际参数与第一个方法的形式参数匹配。如果调用是 larger('A', '9')，则第二个方法执行，以此类推。

当你对不同类型的数据执行相同操作时，会使用方法重载。当然，为了使方法重载生效，你必须提供每个方法的定义。

## 编程示例：数据比较

某地方大学的两组学生在暑期学期修读特殊课程。这些课程是首次开设，由不同教师授课。学期末，两组学生参加相同课程的相同测试，成绩记录在单独的文件中。每个文件中的数据形式如下：

```
courseID score1, score2, ..., scoreN -999
courseID score1, score2, ..., scoreM -999
.
.
.
```

此编程示例说明：

- 1. 如何在同一程序中从多个文件读取数据。
- 2. 如何将输出发送到文件。
- 3. 如何生成条形图。
- 4. 在方法和参数传递的帮助下，如何在不同（但相似）的数据集上使用相同的程序段。
- 5. 如何使用结构化设计解决问题以及如何执行参数传递。

此程序分为两部分。首先，你学习如何从多个文件读取数据。其次，你学习如何生成条形图。

接下来，我们编写一个程序，用于查找每组每门课程的平均课程分数。输出形式如下：

| 课程 ID | 组号 | 课程平均分 |
|---|---|---|
| CSC | 1 | 83.71 |
| | 2 | 80.82 |
| ENG | 1 | 82.00 |
| | 2 | 78.20 |
| . | . | . |
| . | . | . |
| . | . | . |

组 1 的平均分：82.04
组 2 的平均分：82.01

输入：由于两组的数据记录在单独的文件中，输入数据出现在两个单独的文件中

输出：如上所示

## 问题分析与算法设计

从两个文件读取输入数据非常简单。假设组 1 的数据存储在文件 group1.txt 中，组 2 的数据存储在文件 group2.txt 中。处理完一组的数据后，我们可以处理第二组相同课程的数据，并继续直到数据用完。处理每门课程的数据过程相似，并使用以下步骤：

- a. 计算课程的总分。
- b. 统计课程的学生人数。
- c. 用总分除以学生人数，求得课程平均分。
- d. 输出结果。

我们只比较每组中对应课程的平均分。每个文件中的数据均按课程 ID 排序。为确保只比较对应课程的平均分，我们比较每组的课程 ID。如果对应的课程 ID 不相同，则输出错误消息并终止程序。

上述讨论表明，我们应该编写一个名为 calculateAverage 的方法来查找课程平均分。我们还应该编写另一个名为 printResult 的方法，以给定形式输出数据。通过传递适当的参数，我们可以使用相同的方法 calculateAverage 和 printResult 来处理两组中每门课程的数据。（在程序的第二部分中，我们将修改方法 printResult。）

上述讨论转化为以下算法：

- 1. 初始化变量。
- 2. 获取组 1 和组 2 的课程 ID。
- 3. 如果课程 ID 不同，则打印错误消息并退出程序。
- 4. 计算组 1 和组 2 的课程平均分。
- 5. 以先前给出的形式打印结果。
- 6. 对每门课程重复步骤 2 至 5。
- 7. 打印最终结果。

### 变量（方法 main）

上述讨论表明，方法 main 中用于数据操作的程序需要以下变量：

```
String courseId1; //course ID for group 1
String courseId2; //course ID for group 2
```

