

```
Console.Write("Enter second integer: "); // prompt user
// read second number from user
number2 = int.Parse(Console.ReadLine());

sum = number1 + number2; // add numbers

Console.WriteLine($"Sum is {sum}"); // display sum
} // end Main
} // end class Addition
```

```
Enter first integer: 45
Enter second integer: 72
Sum is 117
```

**图 3.14 |** 显示从键盘输入的两个数字之和。（第 2 部分，共 2 部分。）

## 注释

第 1–2 行

```
// Fig. 3.14: Addition.cs
// Displaying the sum of two numbers input from the keyboard.
```

说明图号、文件名和应用的用途。

## 类 Addition

第 5 行

```
class Addition
```

开始声明类 Addition。请记住，每个类声明的主体以左大括号（第 6 行）开始，以右大括号（第 26 行）结束。

## 函数 Main

应用从 Main（第 8–25 行）开始执行。左大括号（第 9 行）标记 Main 主体的开始，相应的右大括号（第 25 行）标记 Main 主体的结束。方法 Main 在类 Addition 的主体内缩进一级，Main 主体中的代码再缩进一级，以提高可读性。

## 3.6.1 声明 int 变量 number1

第 10 行

```
int number1; // declare first number to add
```

这是一个变量声明语句，指定 number1 的类型为 int——它将保存整数值（例如 7、–11、0 和 31914 等整数）。int 的取值范围是 –2,147,483,648（int.MinValue）到 +2,147,483,647（int.MaxValue）。我们很快将讨论 float、double 和 decimal 类型，用于指定带有小数点的数字（例如 3.4、0.0 和 –11.19），以及 char 类型，用于指定字符。float 和 double 类型的变量在内存中存储实数的近似值。decimal 类型的变量精确存储带有小数点的数字（精确到 28–29 位有效数字），因此 decimal 变量常用于货币计算——我们在第 4 章的 Account 类中使用 decimal 类型表示余额。char 类型的变量表示单个字符，例如大写字母（如 A）、数字（如 7）、特殊字符（如 * 或 %）或转义序列（例如换行符 \n）。int、float、double、decimal 和 char 等类型称为简单类型。简单类型名称是关键字，必须全部小写。附录 B 汇总了简单类型（bool、byte、sbyte、char、short、ushort、int、uint、long、ulong、float、double 和 decimal）的特性，包括存储每种类型值所需的内存量。

## 3.6.2 声明变量 number2 和 sum

第 11–12 行的变量声明语句

```csharp
int number2; // declare second number to add
int sum; // declare sum of number1 and number2
```

声明变量 number2 和 sum 的类型为 int。

> **良好编程实践 3.6**
> 在单独的行上声明每个变量。这种格式允许轻松在每个声明旁边插入注释。

> **良好编程实践 3.7**
> 选择有意义的变量名有助于代码自文档化（即，可以通过阅读代码本身来理解代码，而无需阅读文档手册或查看过多注释）。

> **良好编程实践 3.8**
> 按照惯例，变量名标识符以小写字母开头，名称中第一个单词之后的每个单词以大写字母开头（例如 firstNumber）。这种命名约定称为驼峰命名法。

## 3.6.3 提示用户输入

第 14 行

```csharp
Console.Write("Enter first integer: "); // prompt user
```

使用 Console.Write 显示消息“Enter first integer: ”。此消息称为提示，因为它指示用户采取特定操作。

## 3.6.4 将值读入变量 number1

第 16 行

```csharp
number1 = int.Parse(Console.ReadLine());
```

分两步工作。首先，它调用 Console 的 ReadLine 方法，该方法等待用户在键盘上输入一串字符并按 Enter 键。如我们所提到，有些方法执行任务，然后返回该任务的结果。在此示例中，ReadLine 返回用户输入的文本。然后，返回的字符串作为参数传递给 int 类型的 Parse 方法，该方法将这组字符转换为 int 类型的数据。

## 可能的错误用户输入

从技术上讲，用户可以将任何内容作为输入值。ReadLine 会接受它并将其传递给 int 的 Parse 方法。该方法假设字符串包含有效的整数值。在此应用中，如果用户输入非整数值，将发生名为异常的运行时逻辑错误，并且应用将终止。您将在第 16 章学习的字符串处理技术可用于在尝试将字符串转换为 int 之前检查输入格式是否正确。C# 还提供一种称为异常处理的技术，可帮助您使应用更加健壮，使其能够处理异常并继续执行。这也称为使应用具备容错能力。我们在第 8.4 节介绍异常处理，然后在第 10 章中再次使用它。我们将在第 13 章和全书中更深入地探讨异常处理。

## 为变量赋值

在第 16 行中，通过赋值运算符 = 将 int 的 Parse 方法调用的结果（一个 int 值）放入变量 number1。该语句读作“number1 获取 int.Parse 返回的值”。运算符 = 是二元运算符，因为它作用于两个信息。这些称为其操作数——在此示例中，操作数是 number1 和方法调用 int.Parse 的结果。此语句称为赋值语句，因为它为变量赋值。赋值运算符 = 右侧的所有内容始终在执行赋值之前求值。

> 良好编程实践 3.9
> 在二元运算符两侧放置空格，以使代码更易读。

## 3.6.5 提示用户输入并将值读入 number2

第 18 行

```
Console.Write("Enter second integer: "); // prompt user
```

提示用户输入第二个整数。第 20 行

```
number2 = int.Parse(Console.ReadLine());
```

读取第二个整数并将其赋值给变量 number2。

## 3.6.6 求和 number1 和 number2

第 22 行

```
sum = number1 + number2; // add numbers
```

计算 number1 和 number2 的和，并使用赋值运算符 = 将结果赋值给变量 sum。该语句读作“sum 获取 number1 + number2 的值”。当遇到 number1 + number2 时，变量中存储的值将用于计算。加法运算符是二元运算符——其两个操作数是 number1 和 number2。包含计算的语句部分称为表达式。事实上，表达式是语句中任何具有关联值的部分。例如，表达式 number1 + number2 的值是数字之和。同样，表达式 Console.ReadLine() 的值是用户输入的字符串。

## 3.6.7 使用字符串插值显示和

执行计算后，第 24 行

```
Console.WriteLine($"Sum is {sum}"); // display sum
```

使用 Console.WriteLine 方法显示和。C# 将第 22 行计算出的和替换插值表达式 {sum}。因此，WriteLine 方法显示 "Sum is "，后跟 sum 的值和一个换行符。

## 3.6.8 在输出语句中执行计算

插值表达式中也可以执行计算。我们本可以将第 22 行和第 24 行的语句合并为以下语句

```
Console.WriteLine($"Sum is {number1 + number2}");
```

## 3.7 内存概念

number1、number2 和 sum 等变量名实际上对应计算机内存中的位置。每个变量都有一个名称、一个类型、一个大小（由类型确定）和一个值。

在图 3.14 的加法应用中，当语句（第 16 行）

```
number1 = int.Parse(Console.ReadLine());
```

执行时，用户输入的数字将被放入运行时分配给名称 number1 的内存位置。假设用户输入 45。计算机将该整数值放入位置 number1，如图 3.15 所示。每当将值放入内存位置时，该值都会替换该位置中的先前值——先前值被销毁。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_125_0.png)

图 3.15 | 显示变量 number1 的名称和值的内存位置。

当语句（第 20 行）

```
number2 = int.Parse(Console.ReadLine());
```

执行时，假设用户输入 72。计算机将该整数值放入位置 number2。内存现在如图 3.16 所示。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_125_1.png)

图 3.16 | 存储 number1 和 number2 的值后的内存位置。

