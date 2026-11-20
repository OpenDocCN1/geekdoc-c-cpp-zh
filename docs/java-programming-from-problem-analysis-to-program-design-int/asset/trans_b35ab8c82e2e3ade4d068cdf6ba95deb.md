

```
str = String.format("The value of x with two decimal "
+ "places = %.2f%n", x)
+ String.format ("The value of y with two decimal "
+ "places = %.2f%n", y)
+ String.format ("The value of z with two decimal "
+ "places = %.2f%n", z)

JOptionPane.showMessageDialog(null, str,
"Formatting with the String Method format",
JOptionPane.INFORMATION_MESSAGE);
System.exit(0);
}
```

示例运行：（图 3-13 显示了本程序的输出。）

![](img/385f0ac1812333f7bf8ea10e955cbe13_185_0.png)

图 3-13 显示 x、y 和 z 值（保留两位小数）的输出对话框

请注意，在前面的程序中，我们首先使用 String 方法 format 构建了 str，然后在输出对话框中使用了 str。但是，你也可以直接在输出对话框中使用 String 方法 format。也就是说，你可以替换以下语句：

```
str = String.format ("The value of x with two decimal "
+ "places = %.2f%n", x)
+ String.format ("The value of y with two decimal "
+ "places = %.2f%n", y)
+ String.format ("The value of z with two decimal "
+ "places = %.2f%n", z)

JOptionPane.showMessageDialog(null, str,
"Formatting with the String Method format",
JOptionPane.INFORMATION_MESSAGE);
```

使用以下语句：

```
JOptionPane.showMessageDialog(null,
String.format ("The value of x with two decimal "
+ "places = %.2f%n", x)
+ String.format("The value of y with two decimal "
+ "places = %.2f%n", y)
+ String.format("The value of z with two decimal "
+ "places = %.2f%n", z);
"Formatting with the String Method format",
JOptionPane.INFORMATION_MESSAGE);
```

## 文件输入/输出

前几节详细讨论了如何从键盘（标准输入设备）获取输入并将输出发送到屏幕（标准输出设备）。但是，从键盘获取输入并将输出发送到屏幕存在局限性。如果输入数据量很大，每次运行程序时在键盘上输入都效率低下。除了输入大量数据的不便之外，输入还可能产生错误，无意的拼写错误会导致结果错误。如果数据量较小（不大于屏幕大小），将输出发送到屏幕效果很好，但假设你想以打印格式分发输出呢？解决这些问题的方法是使用另一种形式的输入和输出：文件。通过使用文件作为输入数据源，你可以在运行程序前准备数据，并且程序每次运行时都可以访问数据。将输出保存到文件允许保存输出并分发给其他人，并且一个程序生成的输出可以用作其他程序的输入。

本节讨论如何从其他输入设备（例如磁盘，即二级存储）获取数据，以及如何将输出保存到磁盘。Java 允许程序从二级存储获取数据并将输出保存到二级存储。程序可以使用文件 I/O 从文件读取数据或向文件写入数据。从正式定义来看，**文件**定义如下：

**文件：** 用于在二级存储中保存信息的区域。

在第 2 章中，你学习了如何使用 Scanner 对象从标准输入设备输入数据。请回顾，以下语句创建 Scanner 对象 console 并将其初始化为标准输入设备：

```
Scanner console = new Scanner(System.in);
```

你也可以通过传递适当参数来代替对象 System.in，将 Scanner 对象初始化为标准输入设备以外的输入源。为此，我们使用 **类 FileReader**，如下所示。（**类 FileReader** 包含在包 java.io 中。）假设输入数据存储在一个文件中，例如 prog.dat。以下语句创建 Scanner 对象 inFile 并将其初始化为文件 prog.dat：

```
Scanner inFile = new Scanner(new FileReader("prog.dat")); //Line 1
```

接下来，你使用对象 inFile 从文件 prog.dat 输入数据，就像你使用对象 console 通过 next、nextInt、nextDouble 等方法从标准输入设备输入数据一样。

第 1 行的语句假设文件 prog.dat 与你的程序位于同一目录（子目录）中。但是，如果它位于不同的目录（子目录），则必须指定文件所在的路径以及文件名。例如，假设文件 prog.dat 位于驱动器 H 的闪存中。那么，第 1 行的语句应修改为：

```
Scanner inFile = new Scanner(new FileReader("h:\\prog.dat"));
```

请注意，h: 后面有两个 \\。请回顾第 2 章，在 Java 中 \\ 是转义字符。因此，要在字符串中生成一个 \，你需要 \\。（此外，为了绝对确定指定输入文件存储的源，例如闪存驱动器 h:\\，请查看系统的文档。）

假设程序从文件读取数据。由于不同计算机的驱动器标签不同，为简单起见，在本书中，我们假设包含数据的文件和从文件读取数据的程序位于同一目录（子目录）中。

要将输出发送到文件，你使用类 PrintWriter。该类包含在包 java.io 中。

总结一下，Java 文件 I/O 是一个四步过程：

- 1. 将包 java.util 和 java.io 中的必要类导入程序。
- 2. 创建并关联适当的对象与输入/输出源。
- 3. 使用与步骤 2 中创建的变量关联的适当方法来输入/输出数据。
- 4. 关闭文件。

我们现在解释这四个步骤，然后提供一个骨架程序，展示这些步骤可能在程序中出现的方式。

步骤 1 要求从包 java.util 和 java.io 导入必要的类。以下语句完成此任务：

```
import java.util.*;
import java.io.*;
```

步骤 2 要求你创建并关联适当的类变量与输入/输出源。我们已经讨论了如何声明和关联 Scanner 对象以从文件输入数据。下一节描述了如何创建适当的对象以将输出发送到文件。

步骤 3 要求我们使用步骤 2 中创建的变量从输入文件读取数据。示例 3-16 描述了如何从文件读取数据。

在步骤 4 中，你关闭输入和输出文件。为此，你使用方法 close，如本节后面所述。

## 示例 3-16

假设一个输入文件，例如 employeeData.txt，包含以下数据：

Emily Johnson 45 13.50

该文件包含员工姓名、员工工作的小时数和薪资率。以下语句声明适当的变量以读取并将数据存储到变量中：

```
//Create and associate the Scanner object to the input source
Scanner inFile = new Scanner(new FileReader("employeeData.txt"));

String firstName; //variable to store first name
String lastName; //variable to store last name
double hoursWorked; //variable to store hours worked
double payRate; //variable to store pay rate
double wages; //variable to store wages

firstName = inFile.next(); //get the first name
lastName = inFile.next(); //get the last name
hoursWorked = inFile.nextDouble(); //get hours worked
payRate = inFile.nextDouble(); //get pay rate

wages = hoursWorked * payRate;
```

以下语句关闭与 inFile 关联的输入文件：

```
inFile.close(); //close the input file
```

## 将输出存储（写入）到文件

要将程序的输出存储在文件中，你使用类 PrintWriter。你声明一个 PrintWriter 变量并将此变量与目标（即将存储输出的文件）关联。假设输出要存储在文件 prog.out 中。考虑以下语句：

```
PrintWriter outFile = new PrintWriter("prog.out");
```

此语句创建 PrintWriter 对象 outFile 并将其与文件 prog.out 关联。（此语句假设文件 prog.out 将在主程序所在的目录 [子目录] 中创建。）

> **注意** 如果你希望输出文件存储在，例如，驱动器 H 的闪存中，则上述语句采用以下形式：
> 
> `PrintWriter outFile = new PrintWriter("h:\\prog.out");`

现在你可以以与对象 System.out 使用的相同方式，将方法 print、println 和 printf 与 outFile 一起使用。

例如，语句：

```
outFile.println("The paycheck is: $" + pay);
```

将输出—The paycheck is: $565.78—存储在文件 prog.out 中。此语句假设变量 pay 的值为 565.78。

一旦输出完成，步骤 4 要求关闭文件。你使用方法 close 关闭输入和输出文件。例如，假设 inFile 和 outFile 如前面声明，关闭这些文件的语句是：

```
inFile.close();
outFile.close();
```

关闭输出文件可确保保存输出的缓冲区被清空，即程序生成的全部输出将被发送到输出文件。

步骤 3 要求你为文件 I/O 创建适当的对象。对于输入文件，文件必须在程序执行之前存在。如果输入文件不存在，则将对象与输入文件关联的语句将失败并抛出 FileNotFoundException。此时，我们不要求程序处理此异常，因此方法 main 也将抛出此异常。因此，方法 main 的标题必须包含适当的命令来抛出 FileNotFoundException。

输出文件在打开之前不需要存在；如果输出文件不存在，计算机会为输出准备一个空文件。如果指定的输出文件已存在，默认情况下，打开文件时旧内容会被擦除（丢失）。请注意，如果程序无法创建或访问输出文件，它会抛出 FileNotFoundException。

