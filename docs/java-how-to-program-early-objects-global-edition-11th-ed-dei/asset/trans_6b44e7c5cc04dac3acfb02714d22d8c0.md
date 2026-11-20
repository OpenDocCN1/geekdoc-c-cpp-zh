
每个格式说明符都是值的占位符，并指定要输出的数据类型。格式说明符还可以包含可选的格式化信息。

格式说明符以百分号（%）开头，后跟表示数据类型的字符。例如，格式说明符 %s 是字符串的占位符。格式字符串指定 printf 应输出两个字符串，每个字符串后跟一个换行符。在第一个格式说明符的位置，printf 用格式字符串之后的第一个参数的值进行替换。在每个后续格式说明符的位置，printf 用下一个参数的值进行替换。因此，此示例用“Welcome to”替换第一个 %s，用“Java Programming!”替换第二个 %s。输出显示两行文本分别显示在两行上。

请注意，我们没有使用转义序列 \n，而是使用了 %n 格式说明符，这是一个跨操作系统可移植的行分隔符。你不能在 System.out.print 或 System.out.println 的参数中使用 %n；但是，System.out.println 在显示其参数后输出的行分隔符是跨操作系统可移植的。在线附录 P 介绍了使用 printf 格式化输出的更多细节。

## 2.5 另一个应用程序：添加整数

我们的下一个应用程序读取（或输入）用户在键盘上输入的两个整数（整数，例如 –22、7、0 和 1024），计算它们的和并显示它。此程序必须跟踪用户提供的数字，以便在程序后面的计算中使用。程序在计算机内存中记住数字和其他数据，并通过称为变量的程序元素访问该数据。图 2.7 中的程序演示了这些概念。在示例输出中，我们使用粗体文本来标识用户的输入（即 45 和 72）。与之前程序中的惯例一致，第 1–2 行说明图号、文件名和程序的目的。

```
1 // Fig. 2.7: Addition.java
2 // Addition program that inputs two numbers then displays their sum.
3 import java.util.Scanner; // program uses class Scanner
4
5 public class Addition {
6 // main method begins execution of Java application
7 public static void main(String[] args) {
8 // create a Scanner to obtain input from the command window
9 Scanner input = new Scanner(System.in);
10
11 System.out.print("Enter first integer: "); // prompt
12 int number1 = input.nextInt(); // read first number from user
13
14 System.out.print("Enter second integer: "); // prompt
15 int number2 = input.nextInt(); // read second number from user
16
17 int sum = number1 + number2; // add numbers, then store total in sum
18
19 System.out.printf("Sum is %d%n", sum); // display sum
20 } // end method main
21 } // end class Addition
```

```
Enter first integer: 45
Enter second integer: 72
Sum is 117
```

图 2.7 | 输入两个数字然后显示它们的和的加法程序。（第 2 部分，共 2 部分。）

### 2.5.1 import 声明

Java 的一大优势是其丰富的预定义类集合，你可以重用这些类，而无需“重复造轮子”。这些类被分组为包——相关类的命名组——并统称为 Java 类库，即 Java 应用程序编程接口（Java API）。第 3 行

```
import java.util.Scanner; // program uses class Scanner
```

是一个 import 声明，帮助编译器定位程序中使用的类。它指示程序使用名为 java.util 的包中的预定义 Scanner 类（稍后讨论）。然后编译器确保你正确使用该类。

> **常见编程错误 2.5**
> 所有 import 声明都必须出现在文件中的第一个类声明之前。将 import 声明放在类声明内部或之后是语法错误。

> **常见编程错误 2.6**
> 忘记为必须导入的类包含 import 声明会导致编译错误，其中包含诸如“无法找到符号”之类的消息。发生这种情况时，请检查你是否提供了正确的 import 声明，以及其中的名称是否正确，包括正确的大小写。

### 2.5.2 声明并创建 Scanner 以从键盘获取用户输入

变量是计算机内存中的一个位置，可以存储值以供程序后面使用。所有 Java 变量在使用前都必须声明名称和类型。变量名使程序能够访问内存中变量的值。变量名可以是任何有效标识符——即由字母、数字、下划线 (_) 和美元符号 ($) 组成的一系列字符，不能以数字开头且不包含空格。变量的类型指定内存中该位置存储什么类型的信息。与其他语句一样，声明语句以分号 (;) 结尾。

main 中的第 9 行

```
Scanner input = new Scanner(System.in);
```

是一个变量声明语句，指定此程序中使用的变量的名称（input）和类型（Scanner）。Scanner（包 java.util）使程序能够读取数据（例如，数字和字符串）以供程序使用。数据可以来自许多来源，例如键盘上的用户或磁盘上的文件。在使用 Scanner 之前，你必须创建它并指定数据源。

第 9 行中的 = 表示 Scanner 变量 input 应在其声明中用等号右侧表达式的结果——new Scanner(System.in)——进行初始化（即，准备在程序中使用）。该表达式使用 new 关键字创建一个 Scanner 对象，用于读取用户在键盘上输入的字符。标准输入对象 System.in 使应用程序能够读取用户输入的字节数据。Scanner 将这些字节转换为程序中可使用的类型（例如 int）。

> **良好编程实践 2.8**
> 选择有意义的变量名有助于使程序具有自文档性（即，只需阅读程序即可理解程序，而无需阅读相关文档或创建和查看过多注释）。

> **良好编程实践 2.9**
> 按照惯例，变量名标识符使用小写字母开头的驼峰命名法——例如，firstNumber。

### 2.5.3 提示用户输入

第 11 行

```
System.out.print("Enter first integer: "); // prompt
```

使用 System.out.print 显示消息 "Enter first integer: "。此消息称为提示，因为它指导用户采取特定操作。我们在此处使用 print 方法而不是 println，以便用户的输入出现在提示的同一行上。回顾第 2.2 节，以大写字母开头的标识符通常表示类名。类 System 是 java.lang 包的一部分。

> **软件工程观察 2.1**
> 默认情况下，每个 Java 程序都会导入包 java.lang；因此，java.lang 中的类是 Java API 中唯一不需要 import 声明的类。

### 2.5.4 声明存储整数的变量并从键盘获取整数

第 12 行中的变量声明语句

```
int number1 = input.nextInt(); // read first number from user
```

声明变量 number1 保存 int 类型的数据——即整数值，例如 7、–122 和 0。int 的取值范围是 –2,147,483,648 到 +2,147,483,647。但是，程序中使用的 int 值不能包含逗号；为了可读性，你可以在数字中放置下划线。因此，60_000_000 表示 int 值 60,000,000。

其他一些数据类型包括 float 和 double，用于保存实数，以及 char，用于保存字符数据。实数包含小数点，例如 3.4、0.0 和 –11.19。char 类型的变量表示单个字符，例如大写字母（如 A）、数字（如 7）、特殊字符（如 * 或 %）或转义序列（如制表符 \t）。int、float、double 和 char 类型称为原始类型。原始类型名称是关键字，必须全部小写。附录 D 总结了八种原始类型（boolean、byte、char、short、int、long、float 和 double）的特征。
