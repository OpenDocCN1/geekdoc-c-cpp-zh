

类的数据成员可以是指向堆上对象的指针。内存可以在类构造函数或其函数之一中分配，并在析构函数中删除。

使用指针直接访问计算机内存的能力是 C++ 程序员可用的最强大的工具之一。

## Q&A

Q. 如果将对象声明为 const 会限制我对它的操作，那我为什么还要这样做？
A. 作为程序员，你希望借助编译器来帮助查找 bug。一种难以发现的严重 bug 是函数以调用函数不明显的方式修改对象。将对象声明为 const 可以防止此类更改。

Q. Java 没有指针。为什么我在 C++ 中需要它们？
A. 对于大多数任务，你不需要。你可以使用其他技术达到相同的结果。Java 创建者 James Gosling 认为指针对程序员来说太容易出错，因此他将该功能从他的语言中删除了。C++ 中的指针只有在直接使用硬件（例如设备驱动程序）时才完全必要。但一旦你掌握了指针，你就会发现可以用它们的强大功能做很多事情。

Q. 为什么人们在照片中会有红眼？
A. 相机的明亮闪光灯反射到视网膜上，暴露了滋养眼睛的血管的红色，使瞳孔呈现出恶魔般的外观。

一些相机提供“红眼消除”功能，通过发射两次闪光（一次在拍照前）来减少这种效果。第一次闪光会导致拍摄对象的瞳孔收缩，从而最大限度地减少红眼效果。

照片中出现白色瞳孔可能是眼病（如视网膜母细胞瘤）的可能指标，如果早期发现，这种癌症是高度可治疗的。如果照片显示白眼效果，拍摄对象应该去看眼科医生，以确保眼睛健康。

## Workshop

在过去的一小时里，我们提升了你对指针的了解，现在是时候回答几个问题并完成几个练习来巩固这些知识了。

## Quiz

- 1. 在 C++ 中，使用哪些关键字来分配和释放堆上的空间？
  - A. alloc 和 dealloc
  - B. public 和 private
  - C. new 和 delete

- 2. 如果你不亲自发出 delete，对象何时被删除（调用析构函数）？
  - A. 当程序结束时
  - B. 当对象的作用域结束时
  - C. 从不

- 3. 对指针执行 delete 后再次使用该指针，这种指针称为什么？
  - A. 空指针
  - B. 野指针
  - C. 零指针

## Answers

- 1. C. new 用于在堆上分配空间，delete 用于释放它。

- 2. B. 当退出对象的作用域时，该对象会被自动删除。如果对象在 main() 中创建且程序员未将其删除，则在退出 main() 时会调用析构函数。清单 11.1 的输出显示了这种情况。

- 3. B. 野指针。你并不真正知道该内存位置被用来做什么！

## Activities

- 1. 向 HeapCreator 程序添加一只名为 Spooky 的猫。

- 2. 修改 HeapAccessor 程序，使其不使用箭头运算符。

要查看这些活动的解答，请访问本书网站 http://cplusplus.codenhead.org。

## Creating References

### What You'll Learn in This Hour:

- 引用是什么
- 引用与指针有何不同
- 如何创建和使用引用
- 引用的局限性是什么
- 如何通过引用将值和对象传入和传出函数

### What Is a Reference?

在过去的 2 小时里，你学习了如何使用指针来操作堆上的对象以及如何间接引用那些对象。引用是本小时的主题，它为你提供了指针的几乎全部功能，但语法要简单得多。

引用是一个别名。当你创建引用时，用另一个对象（即目标）的名称对其进行初始化。从那时起，引用充当目标的替代名称，你对引用所做的任何操作实际上都是对目标进行的操作。

你可能在其他地方读到过引用就是指针，但这并不正确。虽然引用通常是使用指针实现的，但这只是编译器创建者需要关心的问题；作为程序员，你必须将这两个概念区分开来。

指针是保存另一个对象地址的变量。引用是对象的别名。

## Creating a Reference

创建引用的方法是写出目标对象的类型，后跟引用运算符 &，再后跟引用的名称。引用可以使用任何合法的变量名，但本书中所有引用名称都以 r 开头，第二个字母大写。因此，如果你有一个名为 someInt 的整数变量，可以通过编写以下内容来为该变量创建引用：
int &rSomeRef = someInt;

这读作“rSomeRef 是一个引用整数的引用，初始化为引用 someInt。”清单 12.1 中的 Reference 程序展示了如何创建和使用引用。

```
LISTING 12.1 The Full Text of Reference.cpp
1: #include <iostream>
2:
3: int main()
4: {
5:    int intOne;
6:   int &rSomeRef = intOne;
7:
8:   intOne = 5;
9:   std::cout << "intOne: " << intOne << "\n";
10:   std::cout << "rSomeRef: " << rSomeRef << "\n";
11:
12:   rSomeRef = 7;
13:   std::cout << "intOne: " << intOne << "\n";
14:   std::cout << "rSomeRef: " << rSomeRef << "\n";
15:   return 0;
16: }
```

Reference 产生以下输出：

```
intOne: 5
rSomeRef: 5
intOne: 7
rSomeRef: 7
```

在第 5 行，声明了一个局部 int 变量 intOne。在第 6 行，声明并初始化了一个指向 int 的引用 rSomeRef，使其引用 intOne。如果你声明了引用但没有初始化它，会得到编译器错误。引用必须初始化。

在第 8 行，intOne 被赋值为 5。在第 9 行和第 10 行，显示 intOne 和 rSomeRef 中的值，它们相同，因为 rSomeRef 只是 intOne 的引用。

> 引用运算符 & 与地址运算符使用的符号相同。在此情况下，它用于声明。
> 
> 请记住，在指针中，声明中的星号 (*) 表示该变量是一个指针。在语句中使用时，它与指针一起使用是间接运算符，在数学表达式中使用则是乘法运算符。

### Using the Address of Operator on References

如果你询问引用的地址，它将返回目标的地址。这就是引用的本质——它们是目标的别名。

清单 12.2 中的 Reference2 程序演示了这一概念。

```
LISTING 12.2 The Full Text of Reference2.cpp
1: #include <iostream>
2:
3: int main()
4: {
5: int intOne;
6: int &rSomeRef = intOne;
7:
8:
9: intOne = 5;
10: std::cout << "intOne: " << intOne << "\n";
11: std::cout << "rSomeRef: " << rSomeRef << "\n";
12:
13: std::cout << "&intOne: " << &intOne << "\n";
14: std::cout << "&rSomeRef: " << &rSomeRef << "\n";
15:
16: return 0;
17: }
```

以下是 Reference2 程序的输出：

```
intOne: 5
rSomeRef: 5
&intOne: 0xbff012ff7c
&rSomeRef: 0xbff012ff7c
```

再次，rSomeRef 被初始化为 intOne 的引用。这次显示了两个变量的地址，它们是相同的。C++ 不提供访问引用本身地址的方式，因为这没有意义，就像使用指针或其他变量时那样。引用在创建时初始化，并且始终充当其目标的同义词，即使应用了地址运算符也是如此。

例如，如果你有一个名为 President 的类，可以按以下方式声明该类的一个实例：
President BarackObama;

然后你可以声明一个指向 President 的引用，并用这个对象对其进行初始化：
President &Obama = BarackObama;

只有一位总统；这两个标识符都引用同一个类的同一个对象。你对 Obama 采取的任何操作也会对 Barack Obama 产生影响。

请注意区分清单 12.2 第 6 行上的 & 符号（它声明了一个名为 rSomeRef 的 int 引用）和第 12 行和第 13 行上的 & 符号（它们返回整数变量 intOne 和引用 rSomeRef 的地址）。

通常，当你使用引用时，不会使用地址运算符。你只需像使用目标变量一样使用引用。这在第 10 行中显示。

即使是经验丰富的 C++ 程序员，他们知道引用不能重新赋值并且始终是其目标的别名这一规则，也可能会对尝试重新赋值引用时发生的情况感到困惑：看似重新赋值，实际上是给目标赋予一个新值。

清单 12.3 中的 Assignment 程序演示了这一点。

LISTING 12.3 The Full Text of Assignment.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:   int intOne;
6:   int &rSomeRef = intOne;
7:
8:   intOne = 5;
9:   std::cout << "intOne\t= " << intOne << " \n";
10:   std::cout << "&rSomeRef\t= " << &rSomeRef << " \n";
11:   std::cout << "&intOne\t= " << &intOne << " \n";
12:   std::cout << "&rSomeRef\t= " << &rSomeRef << " \n";
13:
14:   int intTwo = 8;
15:   rSomeRef = intTwo; // not what you think!
16:   std::cout << "intOne\t= " << intOne << " \n";
17:   std::cout << "intTwo\t= " << intTwo << " \n";
```

