

间接访问指针所持地址处的值。指针提供了一种间接方式来获取该地址处持有的值。

## 间接运算符，或间接使用指针

间接运算符 * 也称为解引用运算符。当对指针进行解引用时，将检索指针所存储地址处的值。考虑以下将一个变量的值赋给另一个变量的语句：

```
unsigned short int howOld = 50;
unsigned short int yourAge;
yourAge = howOld;
```

指针提供了间接访问其所存储地址的变量的值的方式。要通过指针 pAge 将 howOld 中的值赋给新变量 yourAge，请编写以下内容：

```
unsigned short int howOld = 50;    // create the variable howOld
unsigned short int *pAge = &howOld; // pAge points to the address of howOld
unsigned short int yourAge;        // create another variable
yourAge = *pAge;                   // assign value at pAge (50) to yourAge
```

变量 pAge 前面的间接运算符 * 表示“存储于的值”。此赋值语句表示，“获取 pAge 地址处存储的值并将其赋给 yourAge。” 另一种思考方式是，“不要影响指针，而要影响指针地址处存储的项目。”

> 间接运算符 * 在指针中有两种不同的用途：声明和解引用。当声明指针时，星号表示它是一个指针，而不是普通变量。例如：
> unsigned short *pAge = NULL; // make a pointer to an unsigned short
> 当对指针进行解引用时，间接运算符表示要访问指针中存储的内存位置处的值，而不是地址本身：
> *pAge = 5; // assign 5 to the value at pAge
> 还需知道，同一字符 (*) 也用作乘法运算符。编译器根据上下文知道调用哪个运算符。

我们在日常生活中不断地进行间接访问。如果你想给当地披萨店打电话订晚餐，但不知道他们的电话号码，你会去电话簿查找。那个信息源不是披萨店，但它包含了披萨店的“地址”（电话号码）。当你这样做时，你就在进行间接访问！

## 指针、地址和变量

区分指针、指针所持的地址以及指针所持地址处的值非常重要。这是关于指针的许多混淆的根源。

考虑以下代码片段：

```
int theVariable = 5;
int *pPointer = &theVariable;
```

theVariable 被声明为一个初始化为值 5 的整型变量。

pPointer 被声明为一个指向整型的指针；它被初始化为 theVariable 的地址。pPointer 所持的地址是 theVariable 的地址。pPointer 所持地址处的值是 5。图 10.3 显示了 theVariable 和 pPointer 的示意图。

![](img/edf6bc96416225d5333d1b5ac6bd8347_155_0.png)

图 10.3 内存的示意图。

## 使用指针操作数据

在将指针赋予变量的地址后，你可以使用该指针访问该变量中的数据。清单 10.2 中的 Pointer 程序演示了如何将局部变量的地址赋给指针，以及指针如何操作该变量中的值。

## 清单 10.2 Pointer.cpp 的完整文本

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int myAge;        // a variable
6:     int *pAge = NULL; // a pointer
7:
8:     myAge = 5;
9: pAge = &myAge; // assign address of myAge to pAge
10: std::cout << "myAge = " << myAge << "\n";
11: std::cout << "*pAge = " << *pAge << "\n\n";
12:
13: std::cout << "*pAge = 7\n";
14: *pAge = 7; // sets myAge to 7
15: std::cout << "*pAge = " << *pAge << "\n";
16: std::cout << "myAge = " << myAge << "\n\n";
17:
18: std::cout << "myAge = 9\n";
19: myAge = 9;
20: std::cout << "myAge = " << myAge << "\n";
21: std::cout << "*pAge = " << *pAge << "\n";
22:
23: return 0;
24: }
```

该程序的输出如下：

```
myAge: 5
*pAge: 5

*pAge = 7
*pAge: 7
myAge: 7

myAge = 9
myAge: 9
*pAge: 9
```

该程序声明了两个变量：一个 `int` 类型的 `myAge`，以及一个指针 `pAge`，它是指向 `int` 的指针并持有 `myAge` 的地址。`myAge` 在第 8 行被赋值为 5；第 10 行的显示验证了这一点。

在第 9 行，`pAge` 被赋予 `myAge` 的地址。在第 11 行，`pAge` 被解引用并显示，表明 `pAge` 所存储地址处的值是存储在 `myAge` 中的 5。在第 14 行，值 7 被赋给 `pAge` 所存储地址处的变量。这将 `myAge` 设置为 7，第 15 行和第 16 行的显示证实了这一点。

在第 19 行，值 9 被赋给变量 `myAge`。该值在第 20 行直接获取，并在第 21 行通过解引用 `pAge` 间接获取。

## 检查指针中存储的地址

指针使你能够操作地址而无需知道其实际值。学完本节后，你会深信不疑：当你将变量的地址赋给指针时，指针的值确实就是该变量的地址。但就这一次，为什么不验证一下以确保万无一失呢？清单 10.3 中的 PointerCheck 程序将对指针进行测试。

## 清单 10.3 PointerCheck.cpp 的完整文本

```
#include <iostream>
int main()
{
    unsigned short int myAge = 5, yourAge = 10;
    unsigned short int *pAge = &myAge; // a pointer
    std::cout << "myAge:\t" << myAge;
    std::cout << "\t\tyourAge:\t" << yourAge << "\n";
    std::cout << "&myAge:\t" << &myAge;
    std::cout << "\t&yourAge:\t" << &yourAge << "\n";
    std::cout << "pAge:\t" << pAge << "\n";
    std::cout << "*pAge:\t" << *pAge << " \n\n";
    pAge = &yourAge; // reassign the pointer
    std::cout << "myAge:\t" << myAge;
    std::cout << "\t\tyourAge:\t" << yourAge << "\n";
    std::cout << "&myAge:\t" << &myAge;
    std::cout << "\t&yourAge:\t" << &yourAge << "\n";
    std::cout << "pAge:\t" << pAge << "\n";
    std::cout << "*pAge:\t" << *pAge << " \n\n";
    std::cout << "&pAge:\t" << &pAge << " \n";
    return 0;
}
```

该程序产生以下输出：

```
myAge: 5 yourAge: 10
&myAge: 1245066 &yourAge: 1245064
pAge: 1245066
*pAge: 5
myAge: 5 yourAge: 10
&myAge: 1245066 &yourAge: 1245064
pAge: 1245064
*pAge: 10
&pAge: 1245060
```

你的输出会有所不同，因为每台计算机在不同地址存储变量，具体取决于内存中还有什么以及可用内存有多少。

在第 5 行，myAge 和 yourAge 被声明为无符号短整型变量。在第 6 行，pAge 被声明为指向无符号短整型的指针，并初始化为变量 myAge 的地址。

第 8–11 行打印 myAge 和 yourAge 的值及其地址。第 13 行显示 pAge 的内容，即 myAge 的地址。第 14 行显示解引用 pAge 的结果，即显示 pAge 处的值——myAge 中的值，也就是 5。

这就是指针的精髓。第 13 行显示 pAge 存储 myAge 的地址，第 14 行展示了如何通过解引用指针 pAge 获取存储在 myAge 中的值。在继续之前，请确保你完全理解这一点。研究代码并查看输出。

在第 16 行，pAge 被重新赋值为指向 yourAge 的地址。值和地址再次显示。输出表明 pAge 现在具有变量 yourAge 的地址，并且解引用获取 yourAge 中的值。

第 26 行显示 pAge 本身的地址。像任何变量一样，它也有一个地址，该地址可以存储在指针中。（将指针的地址赋给另一个指针将在稍后讨论。）

## 为何使用指针？

迄今为止，你已经看到将变量的地址赋给指针的逐步细节。但在实际中，你永远不会这样做。毕竟，当你已经有一个可以访问该值的变量时，为什么还要费心使用指针呢？对变量进行这种指针操作的唯一原因是演示指针的工作原理。

现在你已经熟悉指针的语法，可以更好地使用它们。指针最常用于三项任务：

- 管理堆上的数据
- 访问类成员数据和函数
- 通过引用将变量传递给函数

本节的其余部分将重点介绍管理堆上的数据以及访问类成员数据和函数。在第 12 小时“创建引用”中，你将学习通过引用传递变量。

## 栈和堆

程序员通常处理五个内存区域：

- 全局命名空间
- 堆
- 寄存器
- 代码空间
- 栈

