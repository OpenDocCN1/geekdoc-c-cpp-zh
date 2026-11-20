

## 步骤 5

上面的代码非常适合打开只有一两行的文件，但如果有多行该怎么办？这里我们打开了罗伯特·E·霍华德（Robert E Howard）的诗歌《Cimmeria》的文本文件：

```cpp
string line;
ifstream newfile ("c:\\users\\david\\Documents\\Cimmeria.txt");
cout << "Cimmeria, by Robert E Howard: \n" << endl;
while (getline(newfile, line))
cout << line << endl;
newfile.close();
```

![](img/e4c13757d4e90165bf028d9da386af01_128_0.png)

## 步骤 6

你无疑可以看到，我们包含了一个 while 循环，这在几页后会介绍。这意味着，只要文本文件中还有可读取的行，C++ 就会使用 getline 读取它们。一旦所有行都被读取，输出就会显示在屏幕上，文件也会被关闭。

![](img/e4c13757d4e90165bf028d9da386af01_128_1.png)

## 步骤 7

你也可以看到，文本文件 Cimmeria.txt 的位置不在与 C++ 程序相同的文件夹中。当我们创建第一个 name.txt 文件时，它被写入到代码所在的同一文件夹；这是默认行为。要指定另一个文件夹，你需要使用双反斜杠，如字符常量/转义序列代码所示。

![](img/e4c13757d4e90165bf028d9da386af01_128_2.png)

## 步骤 8

正如你所料，你可以将几乎任何内容写入文件，以便在记事本中阅读，或通过 C++ 代码在控制台中读取：

```cpp
string name;
int age;
ofstream newfile;
newfile.open("name.txt");
cout << "Enter your name: " << endl;
getline(cin, name);
newfile << name << endl;
cout << "\nHow old are you: " << endl;
cin >> age;
newfile << age << endl;
newfile.close();
```

![](img/e4c13757d4e90165bf028d9da386af01_128_3.png)

![](img/e4c13757d4e90165bf028d9da386af01_128_4.png)

## 步骤 9

步骤 8 的代码再次有所不同，但仅在添加 age 整数时有所不同。请注意，我们使用了 cin >> age，而不是之前的 getline(cin, variable)。这样做的原因是 getline 函数处理字符串，而不是整数；因此，当你使用的数据类型不是字符串时，请使用标准 cin。

![](img/e4c13757d4e90165bf028d9da386af01_128_5.png)

## 步骤 10

这里有一个练习：看看你能否创建代码，将几个不同的元素写入文本文件。你可以包含用户的姓名、年龄、电话号码等。甚至可以是圆周率 Pi 的值和各种数学元素。这都是很好的练习。

![](img/e4c13757d4e90165bf028d9da386af01_128_6.png)

## 循环与决策

> "程序最重要的属性是它是否实现了用户的意图。"
> - C.A.R. Hoare（计算机科学家，Quicksort 的开发者）

![](img/e4c13757d4e90165bf028d9da386af01_129_0.png)

循环和重复是任何编程语言中最重要的因素之一。良好地使用循环将创建一个完全按照你意图运行的程序，并交付所需的结果，而不会出现问题或错误。

如果没有代码中的循环和决策事件，你的程序将永远无法为用户提供任何选择。正是这种对选择的理解，提升了你作为程序员的技能，并能编写出更好的代码。

- 130 While 循环
- 132 For 循环
- 134 Do... While 循环
- 136 If 语句
- 138 If... Else 语句

## While 循环

While 循环的功能是在某个条件保持为真时重复执行一条语句或一组语句。当 While 循环开始时，它会先测试循环的条件和其中的语句，然后再执行循环的其余部分。

### 真或假？

While 循环是 C++ 代码循环中最流行的形式之一。它们会在条件为真时反复运行循环内的代码。一旦条件为假，代码将正常继续。

### 步骤 1

清除你迄今所做的一切，创建一个新的 C++ 文件。目前不需要任何额外的头文件，因此按常规添加标准头文件：

```cpp
#include <iostream>
using namespace std;

int main ()
{

}
```

![](img/e4c13757d4e90165bf028d9da386af01_131_0.png)

### 步骤 3

首先你需要创建一个条件，因此使用一个名为 num 的变量并将其值设为 1。现在创建 while 循环，声明只要 num 小于 30，循环就为真。在循环中，num 的值会被显示并加 1，直到它大于 30。

![](img/e4c13757d4e90165bf028d9da386af01_131_1.png)

### 步骤 2

创建一个简单的 while 循环。输入以下代码，构建并运行（我们在屏幕截图中添加了注释）：

```cpp
{
 int num = 1;

 while (num < 30 )
 {
   cout << "Number: " << num << endl;
   num = num + 1;
 }

 return 0;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_131_2.png)

### 步骤 4

我们在这里介绍了一些新元素。第一个是 while 循环的开始和结束花括号。这是因为我们的循环是一个复合语句，即一组语句；请注意，while 语句后面没有分号。你现在还有 return 0，这是结束代码的一种简洁且首选的方式。

```cpp
int num = 1; // Create the condition

while (num < 30 ) // The condition remains true While num is less than 30
{
  cout << "Number: " << num << endl; // Displays the current value of num
  num = num + 1; // Adds 1 to the value of num
}

return 0; // Correctly closes the code and finishes the program
```

### 步骤 5

如果你不需要看到 num 值不断增加，你可以省略复合 while 语句，而是直接将 num 自身相加直到达到 30，然后显示该值：

```cpp
{
 int num = 1;

 while (num < 30 )
   num++;

 cout << "Number: " << num << endl;

 return 0;
}
```

## 步骤 6

重要的是要记住，不要在 while 语句末尾添加分号。为什么呢？嗯，正如你所知，分号代表 C++ 代码行的结束。如果你在 while 语句末尾放置一个分号，你的循环将永远卡住，直到你关闭程序。

![](img/e4c13757d4e90165bf028d9da386af01_132_0.png)

## 步骤 7

在我们的示例中，如果执行代码，num 的值将是 1，如 int 语句所设置。当代码遇到 while 语句时，它读取当 1 小于 30 的条件为真时，循环。分号关闭了该行，因此循环重复；但它永远不会给 num 加 1，因为它不会继续执行复合语句。

![](img/e4c13757d4e90165bf028d9da386af01_132_1.png)

## 步骤 8

你可以操纵 while 语句，根据循环内的代码显示不同的结果。例如，要逐字阅读诗歌《Cimmeria》，你将输入：

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
   string word;
   ifstream newfile ("C:\\users\\david\\Documents\\Cimmeria.txt");
   cout << "Cimmeria, by Robert E Howard: \n" << endl;
   while (newfile >> word)
   {
      cout << word << endl;
   }
   return 0;
}
```

## 步骤 9

你可以进一步扩展代码，使诗歌的每个单词每秒出现一次。为此，你需要引入一个新库 <windows.h>。这是一个仅适用于 Windows 的库，在其中你可以使用 Sleep() 函数：

```cpp
#include <iostream>
#include <fstream>
#include <windows.h>
using namespace std;
int main ()
{
   string word;
   ifstream newfile ("C:\\users\\david\\Documents\\Cimmeria.txt");
   cout << "Cimmeria, by Robert E Howard: \n" << endl;
   while (newfile >> word)
   {
      cout << word << endl;
      Sleep(1000);
   }
   return 0;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_132_2.png)

## 步骤 10

Sleep() 以毫秒为单位工作，因此 Sleep(1000) 是一秒，Sleep(10000) 是十秒，以此类推。将睡眠函数（及其所需的头文件）与 while 循环相结合，使你能够编写一些有趣的倒计时代码。

```cpp
#include <iostream>
#include <windows.h>
using namespace std;
int main ()
{
   int a = 10;
   while (a != 0)
   {
      cout << a << endl;
      a = a - 1;
      Sleep(1000);
   }
   cout << "\nBlast Off!" << endl;
   return 0;
}
```

