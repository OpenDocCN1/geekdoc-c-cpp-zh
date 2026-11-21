
跟随在一行上的 //。如果你想要一个跨越多行的注释，请在注释的每一行上放置一个 //。符号 // 是两个斜杠（它们之间没有空格）。

在本书中，注释将始终以斜体编写，以便它们从程序文本中脱颖而出。一些文本编辑器通过以不同于其余程序文本的颜色显示注释来指示注释。

在 C++ 程序中插入注释还有另一种方法。符号对 /* 和符号对 */ 之间的任何内容都被视为注释，并被编译器忽略。与 // 注释不同，// 注释要求每一行都有额外的 //，/* 到 */ 注释可以跨越多行，如下所示：

```
/*This is a comment that spans
three lines. Note that there is no comment
symbol of any kind on the second line.*/
```

/* */ 类型的注释可以插入到程序中允许空格或换行的任何位置。但是，它们不应插入到除了易于阅读且不会分散程序布局注意力的地方以外的任何位置。通常，注释只放在行尾或单独成行。

关于使用哪种注释最好，存在不同意见。任何一种类型（// 类型或 /* */ 类型）如果谨慎使用都可能有效。本书将使用 // 类型。

很难确切地说明一个程序应该包含多少注释。唯一正确的答案是“恰到好处”，这当然对初学者程序员来说意义不大。需要一些经验才能掌握何时最好包含注释。每当某事物重要且不明显时，它就值得添加注释。然而，注释太多和太少一样不好。一个每一行都有注释的程序会被注释淹没，以至于程序结构隐藏在一片显而易见的观察之中。像下面这样的注释对理解没有任何贡献，不应该出现在程序中：

```
distance = speed * time; // Computes the distance traveled
```

注意显示 2.17 中程序开头给出的注释。所有程序都应该以类似于所示的注释开始。它提供了关于程序的所有基本信息：程序所在的文件、谁编写了程序、如何联系编写程序的人、程序的功能、最后修改日期，以及任何其他适当的细节，例如，如果程序是课堂作业，则包括作业编号。你在此注释中包含的具体内容将取决于你的具体情况。本书其余部分的程序中不会包含如此长的注释，但你应始终以类似的注释开始你的程序。

## DISPLAY 2.17 注释与命名常量

```
//File Name: health.cpp (Your system may require some suffix other than cpp.)
//Author: Your Name Goes Here.
//Email Address: you@yourmachine.bla.bla
//Assignment Number: 2
//Description: Program to determine if the user is ill.
//Last Changed: September 23, 2014

#include <iostream>
using namespace std;

int main( )
{
  const double NORMAL = 98.6; // degrees Fahrenheit
  double temperature;

  cout << "Enter your temperature: ";
  cin >> temperature;

  if (temperature > NORMAL)
  {
    cout << "You have a fever.\n";
    cout << "Drink lots of liquids and get to bed.\n";
  }
  else
  {
    cout << "You don't have a fever.\n";
    cout << "Go study.\n";
  }

  return 0;
}
```

> 你的程序应始终以
> 类似于此的注释开始。

### 示例对话

```
Enter your temperature: 98.6
You don't have a fever.
Go study.
```

## 命名常量

计算机程序中的数字存在两个问题。首先，它们不带有助记值。例如，当在程序中遇到数字 10 时，它不会提示其意义。如果程序是银行程序，它可能是分支机构的数量或主办事处的出纳窗口数量。为了理解程序，你需要知道每个常数的意义。第二个问题是，当程序需要更改某些数字时，更改往往会引入错误。假设数字 10 在银行程序中出现了十二次，其中四次代表分支机构的数量，八次代表主办事处的出纳窗口数量。当银行开设新分支机构且程序需要更新时，很有可能有些应该改为 11 的 10 没有被更改，或者有些不应该被更改的 10 被更改了。避免这些问题的方法是为每个数字命名，并在程序中使用名称而不是数字。例如，银行程序可能有两个名为 BRANCH_COUNT 和 WINDOW_COUNT 的常量。这两个数字的值可能都是 10，但当银行开设新分支机构时，要更新程序，你只需更改 BRANCH_COUNT 的定义。

如何在 C++ 程序中为数字命名？一种方法是将变量初始化为该数值，如下例所示：

```
int BRANCH_COUNT = 10;
int WINDOW_COUNT = 10;
```

然而，这种命名数字常量的方法有一个问题：你可能会无意中更改其中一个变量的值。C++ 提供了一种标记已初始化变量的方法，使其不能被更改。如果你的程序尝试更改其中一个变量，它会产生错误条件。要标记变量声明，使变量值不能被更改，请在声明前加上单词 const（constant 的缩写）。例如：

```
const int BRANCH_COUNT = 10;
const int WINDOW_COUNT = 10;
```

如果变量的类型相同，可以将前面的行合并为一个声明，如下所示：

```
const int BRANCH_COUNT = 10, WINDOW_COUNT = 10;
```

然而，大多数程序员发现将每个名称定义放在单独的行上更清晰。单词 const 通常被称为修饰符，因为它修改（限制）正在声明的变量。

使用 const 修饰符声明的变量通常称为声明常量。C++ 语言不要求将声明常量全部写成大写字母，但这是 C++ 程序员中的标准做法。

以这种方式为数字命名后，名称可以在允许使用数字的任何地方使用，并且它将与其命名的数字具有完全相同的含义。要更改命名常量，只需更改 const 变量声明中的初始化值。例如，所有 BRANCH_COUNT 出现的含义可以通过更改 BRANCH_COUNT 声明中的初始化值 10，简单地从 10 更改为 11。

虽然程序中允许使用未命名的数字常量，但你应很少使用它们。对于众所周知、易于识别且不可更改的数量（例如，1 米中的 100 厘米），使用未命名数字常量通常很有意义。但是，所有其他数字常量都应按照我们刚才描述的方式命名。这将使你的程序更易于阅读和更改。显示 2.17 包含一个简单的程序，用于说明声明修饰符 const 的使用。

## 使用 const 修饰符命名常量

在声明中初始化变量时，可以标记该变量，使程序不允许更改其值。具体操作如下：在声明前放置单词 const，如下所述：

### 语法

```
const Type_Name Variable_Name = Constant;
```

### 示例

```
const int MAX_TRIES = 3;
const double PI = 3.14159;
```

### 自测练习

- 35. 以下 if-else 语句可以编译和运行，没有任何问题。然而，它的布局与我们在程序中使用的其他 if-else 语句不一致。重写它，使布局（缩进和换行）与本章使用的风格匹配。
  if (x < 0) {x = 7; cout << "x is now positive.";}
  else {x = -7; cout << "x is now negative.";}

- 36. 以下两行代码（在完整正确的程序中嵌入时）会产生什么输出？
  //cout << "Hello from";
  cout << "Self-Test Exercise";

- 37. 编写一个完整的 C++ 程序，提示用户输入加仑数，然后输出等效的升数。一加仑有 3.78533 升。使用声明常量。由于这只是一个练习，你的程序不需要包含任何注释。
