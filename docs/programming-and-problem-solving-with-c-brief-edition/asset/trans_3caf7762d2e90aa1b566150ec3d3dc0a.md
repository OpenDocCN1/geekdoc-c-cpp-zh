

下表总结了对逻辑表达式（由布尔变量 x 表示）应用 ! 运算符的结果：

| x 的值 | !x 的值 |
|---|---|
| true | false |
| false | true |

从技术角度讲，C++ 运算符 !、&& 和 || 的操作数不一定非要是逻辑表达式。它们的操作数可以是任何简单数据类型，甚至是浮点类型。如果操作数不是 bool 类型，其值将暂时强制转换为 bool 类型，规则如下：值为 0 时强制转换为 false，任何非零值强制转换为 true。例如，你有时会遇到如下形式的 C++ 代码：

```
float height;
bool badData;
.
.
.
cin >> height;
badData = !height;
```

该赋值语句表示：如果 height 强制转换后的值为 false，则将 badData 设置为 true。也就是说，该语句实际上是在说：“如果 height 等于 0.0，则将 badData 设置为 true。”虽然该赋值语句在 C++ 语言中运行正确，但下面的语句更易读：

```
badData = (height == 0.0);
```

在本教材中，我们仅将逻辑运算符应用于逻辑表达式，而不应用于算术表达式。

注意：很容易将逻辑运算符 && 和 || 与另外两个 C++ 运算符 & 和 | 混淆。我们在此不讨论 & 和 | 运算符，但会告诉你，它们用于操作内存单元中的单个位——这一角色与逻辑运算符截然不同。如果你不小心用 & 代替 &&，或用 | 代替 ||，编译器不会报错，但你的程序很可能会计算出错误的结果。有些程序员将 && 读作“and-and”，将 || 读作“or-or”，以避免出错。

前面的赋值语句也可以使用 if 语句来实现。

```
badData = (height == 0.0);
can be implemented as
if (height == 0.0)
    badData = true;
else
    badData = false;
```

如你所见，第一种形式更简单，而且经过少量练习后，更易读。

下面的应用程序根据外部温度和是否下雨，将布尔变量 walk、movie 和 book 设置为 true 或 false。随后使用 if 语句打印结果。

```
//********************************************************************
// Activity program
// This program outputs an appropriate activity
// for a given temperature.
//********************************************************************
#include <iostream>
#include <string>
using namespace std;

int main()
{
   int temperature; // The outside temperature
   bool raining;
   bool walk;
   bool movie;
   bool book;

   // Read and echo temperature
   cout << "Enter the outside temperature: " << endl;
   cin >> temperature;
   cout << "Enter 1 if it is raining and 0 if it is not. ";
   cin >> raining;
   cout << "The current temperature is " << temperature;
   if (raining)
      cout << " and it is raining." << endl;
   else
      cout << " and it is not raining." << endl;

   // Print activity
   walk = temperature > 60 && !raining;
   movie = temperature > 60 && raining;
   book = temperature < 60;
   if (walk)
      cout << "Go for a walk." << endl;
   else
      if (movie)
         cout << "Go to a movie." << endl;
      else
         cout << "Read a good book" << endl;

   return 0;
}
```

以下是程序在四组不同输入下的运行结果：

```
Enter the outside temperature:
50
Enter 1 if it is raining and 0 if it is not.
0
The current temperature is 50 and it is not raining.
Read a good book
```

```
Enter the outside temperature:
50
Enter 1 if it is raining and 0 if it is not.
1
The current temperature is 50 and it is raining.
Read a good book
```

```
Enter the outside temperature:
65
Enter 1 if it is raining and 0 if it is not.
0
The current temperature is 65 and it is not raining.
Go for a walk.
```

```
Enter the outside temperature:
65
Enter 1 if it is raining and 0 if it is not.
1
The current temperature is 65 and it is raining.
Go to a movie.
```

## 短路求值

考虑下面的逻辑表达式

```
i == 1 && j > 2
```

某些编程语言对逻辑表达式采用全求值。在全求值中，计算机首先对两个子表达式（即 i == 1 和 j > 2）都进行求值，然后再应用 && 运算符得出最终结果。

> 短路（条件）求值。按从左到右的顺序对逻辑表达式求值，一旦最终真值可以确定，即停止求值。

相比之下，C++ 对逻辑表达式采用短路（或称条件）求值。求值过程从左到右进行，计算机会尽早停止对子表达式的求值——也就是说，一旦知道整个表达式的布尔值，就会停止。如果不检查所有子表达式，计算机如何知道一个冗长的逻辑表达式的结果是 true 还是 false 呢？让我们先来看与运算。

与运算只有在两个操作数都为 true 时才返回 true。在前面的表达式中，假设 i 的值恰好是 95。第一个子表达式的结果为 false，因此甚至不需要查看第二个子表达式。计算机停止求值，并得出最终结果 false。

对于或运算，从左到右的求值一旦发现某个子表达式结果为 true 就会停止。请记住，如果或运算的一个或两个操作数为 true，则结果为 true。假设我们有如下表达式：

```
c <= d || e == f
```

如果第一个子表达式为 true，求值停止，整个结果为 true。计算机不会浪费时间去对第二个子表达式进行不必要的求值。

## 让我们介绍一下 George Boole

![](img/2f70687b46b1c97cd2f65c31b526af4b_242_0.png)

布尔代因其发明者、英国数学家乔治·布尔（George Boole）而得名，他出生于 1815 年。他的父亲是个商人，从小就开始教乔治数学。但布尔起初更感兴趣的是古典文学、语言和宗教——这些兴趣他终生保持。到 20 岁时，他已自学了法语、德语和意大利语。他精通亚里士多德、斯宾诺莎、西塞罗和但丁的著作，自己也撰写了几篇哲学论文。

16 岁时，为了帮助家庭维持生计，布尔在一所私立学校担任教学助理。在那里的工作以及第二份教学工作几乎让他没有时间学习。几年后，他开办了一所学校，并开始自学高等数学。尽管缺乏正规训练，他第一篇学术论文在年仅 24 岁时就发表在《剑桥数学杂志》上。布尔随后发表了 50 多篇论文和几部重要著作，于 1864 年在事业巅峰时期去世。

布尔的《逻辑数学分析》出版于 1847 年。这本书最终成为数字计算机发展的基础。书中，布尔阐述了逻辑的形式公理（类似于几何公理），符号逻辑领域正是建立在这些公理之上的。

布尔在创建他的逻辑系统时，借鉴了代数的符号和运算。他将值 1 与全集（代表宇宙中一切的集合）相关联，将值 0 与空集相关联，并将他的系统限制在这两个量上。随后，他定义了与并集、加法和乘法类似的运算。该系统中的变量只有两个值：False（0）和 True（1）。P 表示所有植物的集合，那么表达式 1 - P 指的是所有非植物事物的集合。我们可以使用 -P 来简化该表达式，表示“不是植物”。（0 - P 仍然是 0，因为我们无法从空集中删除元素。）布尔系统中的减法运算符对应于 C++ 中的 |（非）运算符。在 C++ 程序中，当输入植物名称时，我们可能将布尔变量 plant 设置为 true，而输入其他任何名称时，plant 则为 false。

表达式 0 + P 与 P 相同。然而，0 + P + F（其中 F 是所有食物的集合）是所有要么是植物要么是食物的事物的集合。因此，布尔代数中的加法运算符与 C++ 中的 ||（或）运算符相同。

这一类比可以延伸到乘法：0 × P 等于 0，1 × P 等于 P。那么 P × F 是什么呢？它是既是植物又是食物的事物的集合。在布尔系统中，乘法运算符与 C++ 中的 &&（与）运算符相同。

1854 年，布尔出版了《思维定律研究：逻辑与概率数学理论的基础》。书中，他描述了基于其逻辑公理构建的定理，并扩展了代数，以展示如何在逻辑系统中计算概率。五年后，布尔出版了《微分方程论》，随后出版了《有限差分微积分论》。后一书是数值分析的基石之一，数值分析涉及计算的准确性。（在第 10 章中，我们将探讨数值分析在计算机编程中所起的重要作用。）

布尔的工作鲜有认可和荣誉。考虑到布尔代数在现代技术中的重要性，很难相信他的逻辑系统直到二十世纪初才被重视。乔治·布尔确实是计算机科学的创始人之一。

