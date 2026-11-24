

## 软件工程提示：文档

![](img/2f70687b46b1c97cd2f65c31b526af4b_200_0.png)

当你创建功能分解或面向对象设计时，你正在为程序开发文档。文档包括程序的书面问题规格说明、设计、开发历史记录和实际代码。

良好的文档有助于其他程序员阅读和理解程序，在软件调试和修改（维护）时非常宝贵。如果你六个月没有查看过自己的程序并需要修改它，你会庆幸自己文档写得很好。当然，如果其他人需要使用和修改你的程序，文档是必不可少的。

文档既包括程序外部的文档，也包括程序内部的文档。外部文档包括规格说明、开发历史记录和设计文档。内部文档包括程序格式和自文档代码——即有意义的标识符和注释。你可以将设计过程中的伪代码作为程序中的注释。

这种文档对于阅读或维护你程序的人来说可能已经足够。但是，如果程序将由非程序员使用，你还必须提供用户手册。

请务必保持文档的及时更新。在所有相关文档中注明对程序所做的任何更改。使用自文档代码使程序更易读。

自文档代码 包含有意义标识符以及审慎使用的注释的程序代码。

现在让我们看一个演示功能分解的案例研究。

## 快速检查

- 4.7.1 在功能分解中，我们从______到______进行工作。（第 168–169 页）
- 4.7.2 如果解决方案明显涉及一系列主要步骤，我们必须做什么？（第 169 页）
- 4.7.3 什么是模块？（第 170 页）
- 4.7.4 什么是功能内聚？（第 170 页）
- 4.7.5 什么是伪代码？（第 171 页）
- 4.7.6 将功能分解转换为 C++ 程序时，我们从哪里开始？（第 171 页）
- 4.7.7 功能分解设计中的具体步骤有什么特征？（第 170 页）
- 4.7.8 如果给定一个功能分解设计，如何实现它？（第 171–173 页）

## 问题求解案例研究

### 以多种格式显示姓名

问题：你开始处理一个需要以多种格式输出姓名及其对应社会安全号码的问题。作为起点，你决定编写一个简短的 C++ 程序，将社会安全号码作为输入，并以不同格式显示它们，以便确保你的所有字符串表达式都正确。

输入：文件 name.dat 中的社会安全号码和三部分姓名，各部分之间由一个或多个空白字符分隔。

输出：姓名将以四种不同的格式写入文件 name.out：

- 1. 名、中间名、姓、社会安全号码
- 2. 姓、名、中间名、社会安全号码
- 3. 姓、名、中间名首字母、社会安全号码
- 4. 名、中间名首字母、姓

讨论：你可以轻松地在代码中将社会安全号码和姓名以四种格式作为字符串常量输入，但此练习的目的是开发和测试你为更大问题所需的字符串表达式。问题描述没有说明文件中姓名各部分的输入顺序，但确实说明它们由空白字符分隔。你假设它们按名、中间名或首字母、姓的顺序排列。因为数据在文件中，你不需要提示输入这些值。一旦你拥有了社会安全号码和姓名，就只需以各种格式将它们写出即可。

假设：文件中的姓名按名、中间名、姓的顺序排列。

### 主模块

- 打开文件
- 获取社会安全号码
- 获取姓名
- 以适当格式写入数据
- 关闭文件

### 打开文件

- 打开 inData
- 打开 OutData

“获取社会安全号码”步骤可以通过读取到字符串变量来直接实现。因此，它不需要在我们设计的第 1 层进行展开。

### 获取姓名

- 获取名
- 获取中间名或首字母
- 获取姓

## 问题求解案例研究

如果文件中包含的是首字母而不是中间名，读取中间名会带来问题吗？并不会。你只需假设输入了中间名，并在需要为第三和第四种格式提取首字母时从中间名中提取它。如果中间名处输入的是首字母，那么第二种和第三种输出形式将相同。

输出中的标点符号怎么办？如果姓在前，后面应跟一个逗号，中间名首字母后面应跟一个句号。因此，如果输入的是首字母而不是中间名，它后面必须跟一个句号。这必须添加到假设中。

> 假设：姓名按名、中间名、姓的顺序排列，如果输入的是首字母而不是中间名，则首字母后面必须跟一个句号。

### 以适当格式写入数据

- 写入名、空格、中间名、空格、姓、空格、社会安全号码
- 写入姓、逗号、空格、名、空格、中间名、空格、社会安全号码
- 写入姓、逗号、空格、名、空格、中间名首字母、句号、空格、社会安全号码
- 写入名、空格、中间名首字母、句号、空格、姓

剩下唯一需要定义的是中间名首字母。我们可以直接访问中间名中的第一个字符。

### 中间名首字母

```
Set Initial to middleName.at(0)
```

### 关闭文件

- 关闭 InData
- 关闭 OutData

### 模块结构图

![](img/2f70687b46b1c97cd2f65c31b526af4b_202_0.png)

下一页是程序。输入数据和输出紧随程序之后。

## 问题求解案例研究

```
// Format Names program
// This program reads in a Social Security number, a first name, a
// middle name or initial, and a last name from file inData.
// The name is written to file outData in three formats:
// 1. First name, middle name, last name, and Social Security
//    number.
// 2. Last name, first name, middle name, and Social
//    security number
// 3. Last name, first name, middle initial, and Social Security
//    number.
// 4. First name, middle initial, last name
// *********************************************************************
#include <fstream>    // Access ofstream
#include <string>     // Access string
using namespace std;

int main()
{
   // Declare and open files
   ifstream inData;
   ofstream outData;
   inData.open("inData.in");
   outData.open("name.out");

   // Declare variables
   string socialNum;    // Social Security number
   string firstName;    // First name
   string lastName;     // Last name
   string middleName;   // Middle name
   char initial;        // Middle initial

   // Read in data from file inData
   inData >> socialNum >> firstName >> middleName >> lastName;

   // Access middle initial and append a period
   initial = middleName.at(0);

   // Output information in required formats
   outData << firstName << ' ' << middleName << ' ' << lastName
           << ' ' << socialNum << endl;
   outData << lastName << ", " << firstName << ' ' << middleName
           << ' ' << socialNum << endl;
   outData << lastName << ", " << firstName << ' ' << initial
           << ' ' << socialNum << endl;
   outData << firstName << ' ' << initial << ". " << lastName;

   // Close files
   inData.close();
   outData.close();

   return 0;
}
```

输入文件：

```
333-55-3456 Clara Jones Jacoby
```

输出：

```
Clara Jones Jacoby 333-55-3456
Jacoby, Clara Jones 333-55-3456
Jacoby, Clara J. 333-55-3456
Clara J. Jacoby
```

## 测试与调试

实现程序的重要部分是对其进行测试（检查结果）。到现在你应该意识到，计算机本身并没有什么神奇之处。只有编写指令和输入数据的人是绝对可靠的，计算机才是绝对可靠的。在你亲自验证了足够多的答案并确信程序正常工作之前，不要轻信计算机给出的正确答案。

从现在起，这些“测试与调试”部分将提供关于如何测试程序以及如果程序不按预期工作该怎么办的提示。但不要等到发现错误才阅读“测试与调试”部分——预防错误比修复错误要容易得多。

当测试从文件接收数据值作为输入的程序时，输入操作可能会失败。并且在 C++ 中，当输入失败时，计算机不会发出警告消息或终止程序。相反，程序只是继续执行，忽略该文件上的任何进一步输入操作。输入失败的两个最常见原因是无效数据和文件结束错误。

当程序读取了文件中所有可用的输入数据，但还需要更多数据来填充输入语句中的变量时，就会发生文件结束错误。可能是数据文件根本没有准备好。也许它包含的数据项比程序要求的少。或者输入数据的格式不正确。例如，数值之间省略空白字符肯定会引起问题。

例如，假设我们希望数据文件包含三个整数值：25、16 和

```
2516 42
```

以及这段代码：

```
inFile >> i >> j >> k;
```

前两个输入操作用完了文件中的数据，使第三个操作没有数据可读。流 inFile 进入失败状态，因此它不会被赋予新值，计算机会悄悄地继续在程序的下一条语句处执行。

