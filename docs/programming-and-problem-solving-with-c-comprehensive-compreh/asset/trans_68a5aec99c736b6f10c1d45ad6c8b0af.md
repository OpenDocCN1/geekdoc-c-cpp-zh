
编译器在循环底部插入。因此，你可以将 While 循环 `while (inputVal != 999) cin >> inputVal;` 写为等价的 For 循环 `for ( ; inputVal != 999; ) cin >> inputVal;`。

- 2. 根据语法模板，表达式1——即 While 条件——是可选的。如果省略它，则该表达式被视为真。循环 `for ( ; ; ) cout << "Hi" << endl;` 等价于 While 循环 `while (true) cout << "Hi" << endl;`。这两种结构都是无限循环，会无休止地打印 "Hi"。

- 3. 如这里所示，初始化语句 InitStatement 可以是带初始化的声明：`for (int i = 1; i <= 20; i++) cout << "Hi" << endl;`。

这里，变量 i 具有局部作用域，尽管该语句没有任何显式创建块的花括号。i 的作用域仅延伸到 For 语句的末尾。像任何局部变量一样，i 在其作用域之外（即 For 语句之外）不可访问。因为 i 是 For 语句的局部变量，所以可以编写如下代码：`for (int i = 1; i <= 20; i++) cout << "Hi" << endl; for (int i = 1; i <= 100; i++) cout << "Ed" << endl;`。

此代码不会生成编译时错误（例如 **重复定义的标识符**）。我们声明了两个名为 i 的不同变量，每个变量都局限于其自己的 For 语句。

到目前为止，你已经看到，C++ 中的 For 语句是一种非常灵活的结构。其用途可以从简单的计数控制循环到通用的“随心所欲”While 循环。有些程序员将大量工作塞进 For 语句的标题（第一行）中。例如，程序片段 `cin >> ch; while (ch != '.') cin >> ch;`。

可以压缩为以下 For 循环（高亮密度显示两个循环的对应部分）：`for (cin >> ch; ch != '.'; cin >> ch);`。

因为所有工作都在 For 标题中完成，循环体无事可做。循环体只是空语句。

在使用 For 语句时，我们的建议是保持简单。代码越复杂，其他人（或你自己！）就越难理解你的代码并查找错误。在本书中，我们仅将 For 循环用于计数控制循环。

以下程序同时包含 For 语句和 Switch 语句。它分析从标准输入设备读取的前 100 个字符，并报告其中有多少个字符是字母、句号、问号和感叹号。对于第一类（字母），我们使用库函数 isalpha，如果其参数是字母则返回真，否则返回假。

```
// CharCounts program
// This program counts the number of letters, periods, question
// marks, and exclamation marks found in the first 100 input
// characters
// Assumption: Input consists of at least 100 characters
/////////////////////////////////////////////////////////////////
#include <iostream>
#include <cctype>      // For isalpha()
using namespace std;
int main()
{
   char inChar;
   int loopCount;      // Loop control variable
   int letterCount = 0; // Number of letters
   int periodCount = 0; // Number of periods
   int questionCount = 0; // Number of question marks
   int exclamCount = 0; // Number of exclamation marks
   cout << " Enter your text: " << endl;
   for (loopCount = 1; loopCount <= 100; loopCount++)
   {
      cin.get(inChar);
      if (isalpha(inChar))
         letterCount++;
      else
      {
         switch (inChar)
         {
            case '.' : periodCount++;
            break;
            case '?' : questionCount++;
            break;
            case '!' : exclamCount++;
            break;
            default : ;   // Unnecessary, but OK
         }
      }
   }
   cout << endl;
   cout << " Input contained " << endl
   << letterCount << " letters " << endl
   << periodCount << " periods " << endl
   << questionCount << " question marks " << endl
   << exclamCount << " exclamation marks " << endl;
   return 0;
}
```

以下是示例运行的输出：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_441_0.png)

这里的总数看起来很奇怪：它们加起来只有 85 个字符。另外 15 个字符在哪里？嗯，数字没有计入总数，这样总共是 94 个。但这仍然无法解释 6 个字符。仔细检查数据显示，读取必须在第七行中途结束。啊！输入前 6 行中的行尾字符解释了其他缺失的字符！

现在我们发现代码实际上是正确的——只是我们对结果的期望有误。正如你所见，有时测试计划中的预期输出未能考虑到所有情况。测试并不总是一条单行道，即我们事先知道所有答案并简单验证代码。在某些情况下，我们会在测试计划中发现错误，并需要修复它。

## 软件维护案例研究：更改循环实现

维护任务：给你一个从未见过的程序，要求将循环从 While 循环更改为 For 循环。将一个循环转换为另一个循环的第一步是识别与循环控制相关的部分。

- 1. 识别循环控制变量 (LCV)。
- 2. 确定 LCV 在哪里声明。
- 3. 确定 LCV 在哪里初始化。
- 4. 确定 LCV 在哪里以及如何更新。
- 5. 识别循环终止条件。

在不熟悉的程序中如何做到这一点？我们首先阅读文档，了解程序应该完成什么。

```
// ***************************
// BMI Program
// This program calculates the body mass index (BMI) given a weight
// in pounds and a height in inches and prints a health message
// based on the BMI. Input in English measures.
// The user is prompted to enter the number of cases to be read.
// ***************************
```

这个计算听起来隐约熟悉，但关键是最后一条语句——程序提示用户输入要读取的数据案例数量。下一步是检查声明。

```
const int BMI_CONSTANT = 703; // Constant in non-metric formula
float weight; // Weight in pounds
float height; // Height in inches
float bodyMassIndex; // Appropriate BMI
int count; // Number of data sets
```

前四行不感兴趣，但第五行是。变量 count 将在循环中使用。接下来我们检查使用 count 的代码部分：

```
cout << "Enter the number of cases to run." << endl;
cin >> count;
while (count != 0)
{
    ...
    count--;
}
```

现在我们拥有所需的所有信息：

- count 是 LCV。
- count 通过提示并读取其值来初始化。
- count 通过将其值减 1 来更新。
- 循环终止条件是 count 等于 0。

以下是完整代码，其中 For 语句已高亮：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_442_0.png)

```
float weight; // Weight in pounds
float height; // Height in inches
float bodyMassIndex; // Appropriate BMI
int count; // Number of data sets
cout << "Enter the number of cases to run." << endl;
cin >> count;
for ( ; count != 0; count--)
{
    // Prompt for and input weight and height
    cout << "Enter your weight in pounds. " << endl;
    cin >> weight;
    cout << "Enter your height in inches. " << endl;
    cin >> height;
    // Calculate body mass index
    bodyMassIndex = weight * BMI_CONSTANT / (height * height);
    // Print message indicating status
    cout << "Your body mass index is " << bodyMassIndex
         << ". " << endl;
    cout << "Interpretation and instructions. " << endl;
    if (bodyMassIndex < 20)
        cout << "Underweight: Have a milk shake." << endl;
    else if (bodyMassIndex <= 25)
        cout << "Normal: Have a glass of milk." << endl;
    else if (bodyMassIndex <= 30)
        cout << "Overweight: Have a glass of iced tea." << endl;
    else
        cout << "Obese: See your doctor." << endl;
}
return 0;
}
```

## 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_443_0.png)

- 7.3.1 编写一个从 -10 计数到 10 的 For 语句。（第 314–316 页）
- 7.3.2 For 循环试图简化什么？（第 314 页）
- 7.3.3 将以下 While 循环转换为 For 循环：（第 315 页）
