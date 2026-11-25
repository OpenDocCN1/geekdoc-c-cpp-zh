

## 清单 20.8 续

```
56: break;
57: case 3:
58: ptr = new Horse;
59: break;
60:
61: default:
62: Quit = true;
63: break;
64: }
65: if (fQuit)
66: break;
67:
68: std::cout << "(1) Speak (2) Move: ";
69: std::cin >> method;
70: switch (method)
71: {
72: case 1:
73: pFunc = &AMammal::speak;
74: break;
75: default:
76: pFunc = &AMammal::move;
77: break;
78: }
79:
80: (ptr->*pFunc)();
81: delete ptr;
82: }
83: return 0;
```

该程序要求用户选择一种对象类型，然后选择要在该对象上调用的行为（函数）。以下是一次运行：

```
(0) Quit (1) Dog (2) Cat (3) Horse: 1
(1) Speak (2) Move: 1
Woof!
(0) Quit (1) Dog (2) Cat (3) Horse: 2
(1) Speak (2) Move: 1
Meow!
(0) Quit (1) Dog (2) Cat (3) Horse: 3
(1) Speak (2) Move: 2
Galloping
(0) Quit (1) Dog (2) Cat (3) Horse: 0
```

在第5-14行，抽象数据类型Mammal被声明为带有两个纯虚成员函数speak()和move()。Mammal被子类化为Dog、Cat和Horse，它们各自重写了speak()和move()。

main()函数要求用户选择要创建哪种动物，然后创建一个Animal的新子类，并在第49-63行的switch块中将其分配给ptr。

随后系统提示用户选择要调用的函数，并将该函数赋给指针pFunc。在第79行，所选函数由创建的对象调用，方法是使用指针ptr访问对象，使用pFunc访问函数。

最后，在第80行，对指针ptr调用delete，以将为对象预留的内存返回到堆中。

> 没有理由对pFunc调用delete，因为这是指向代码的指针，而不是指向堆上对象的指针。事实上，尝试这样做会生成编译时错误。

## 成员函数指针数组

与函数指针一样，成员函数指针可以存储在数组中。数组可以用各种成员函数的地址进行初始化，并可以通过数组偏移量调用它们。清单20.9说明了这种技术。

## 清单 20.9 MPFunction.cpp的完整文本

```
1: #include <iostream>
2:
3: class Dog
4: {
5: public:
6:   void speak() const { std::cout << "Woof!\n"; }
7:   void move() const { std::cout << "Walking to heel...\n"; }
8:   void growl() const { std::cout << "Growling...\n"; }
9:   void whine() const { std::cout << "Whining...\n"; }
10: void whimper() const { std::cout << "Whining noises...\n"; }
11: void rollover() const { std::cout << "Rolling over...\n"; }
12: void playDead() const
13:   { std::cout << "Is this the end of Little Caesar?\n"; }
14: };
15:
16: typedef void (Dog::*PDF)() const;
17:
18: int main()
19: {
20:   const int maxFuncs = 7;
21:   PDF dogFunctions[maxFuncs] =
22:   {
23:     &Dog::speak,
24:     &Dog::eat,
25:     &Dog::growl,
26:     &Dog::whimper,
27:     &Dog::whimper,
28:     &Dog::rollover,
29:     &Dog::playDead
30:   };
31:
31:   Dog* pDog = 0;
```

## 清单 20.9 续

```
int method;
bool fQuit = false;

while (!fQuit)
{
    std::cout << "(0) Quit (1) Speak (2) Move (3) Eat (4) Growl";
    std::cout << " (5) Whimper (6) Roll Over (7) Play Dead: ";
    std::cin >> method;
    if (method == 0)
    {
        fQuit = true;
        break;
    }
    else
    {
        pDog = new Dog;
        (pDog->*dogFunctions[method - 1])();
        delete pDog;
    }
}
return 0;
```

在第3-14行，创建了Dog类，其中包含七个共享相同返回类型和签名的成员函数。在第16行，typedef声明PDF为指向Dog的成员函数的指针，该函数不接受参数、不返回值，并且是const的。这是Dog的七个成员函数的签名。

在第21-29行，声明了数组dogFunctions以容纳七个这样的成员函数，并用这些函数的地址对其进行初始化。

在第37-39行，系统提示用户选择一个函数。除非用户输入0退出，否则在堆上创建一个新的Dog，并在第48行在数组上调用正确的函数。

## 总结

本小时介绍了几种使函数更强大的方法。

静态成员变量用于存储关于整个对象类的信息。它们也可作为一种技术，用于同一类的对象之间交换信息。

静态成员函数为适合某个类但不需要该类特定对象来操作的行为提供了位置。

友元函数使得一个类可以将其私有成员变量和函数暴露给另一个原本无权访问的类。虽然通常这些事情通过基类和派生类之间的继承来处理，但使用友元函数可以给予继承层次结构外的类特殊访问权限。

## 问答

Q. 既然可以使用全局数据，为什么还要使用静态数据？

A. 静态数据的作用域限于类。因此，它只能通过类的对象来访问——如果数据是公有的，则通过使用类名的显式完整调用，或者通过使用静态成员函数来访问。然而，静态数据的类型是类类型，受限的访问和强类型使得静态数据比全局数据更安全。

Q. 既然可以使用全局函数，为什么还要使用静态成员函数？

A. 静态成员函数的作用域限于类，只能通过使用类的对象或显式完整规范（例如ClassName::FunctionName()）来调用。

Q. 为什么不让所有使用的类都成为所有类的友元？

A. 将一个类设为另一个类的友元会暴露实现细节并降低封装性。理想情况是尽可能将每个类的尽可能多的细节对所有其他类隐藏。

Q. 伍迪·海耶斯在70年代为什么要打对方球队的一名球员？

A. 海耶斯是一位脾气火爆的教练，曾率领俄亥俄州立大学猎鹰队获得三次全国冠军，他打了一名克莱姆森老虎队球员，因为该球员刚在一场碗赛后期拦截了一次传球。在1978年鳄鱼碗赛中，猎鹰队持球，落后克莱姆森队17-15，还剩不到2分钟。查理·鲍曼拦截了阿特·施利希特的一传，并被击出界外，落在俄亥俄州立队边线。海耶斯打了他的脖子，还打了一名试图阻止他的队友。他一天后被解雇，并于1987年去世。这位教练曾这样解释他的竞争性：“没有人比我更痛恨失败。多年来正是这一点给我惹上了麻烦，但它也让一个能力平平的人成为了一名相当出色的教练。”

## 研讨会

### 测验

- 1. 一个类的静态成员变量存在多少个副本？
  - A. 没有
  - B. 一个
  - C. 类的每个对象一个

- 2. 哪个关键字使成员函数成为静态？
  - A. static
  - B. friend
  - C. const

- 3. 使用完函数指针后，何时应该调用delete？
  - A. 总是
  - B. 从不
  - C. 有时

### 答案

- 1. C. 该类的所有对象只实例化一个版本。

- 2. A. static关键字使整个类的成员变量和函数都成为静态。

- 3. B. 与持有内存地址（不再需要时应将其删除）的指针不同，函数指针指向代码，无法使用delete释放。

## 活动

- 1. 移除清单20.3中包含代码的注释。重新运行清单20.4中的Employee程序，以揭示这些函数被调用的频率。

- 2. 修改清单20.6中的ArrayFunction程序，以拒绝不适当的输入。

要查看这些活动的解答，请访问本书网站 http://cplusplus.cadenhead.org。

## 使用C++0x的新特性

### 本小时你将学到：

- 如何创建更安全的空指针
- 如何创建常量表达式
- 如何为自动类型变量赋值
- 如何使用新的基于范围的for循环

## C++的下一个版本

自1979年Bjarne Stroustrup创建C++编程语言以来，它经历了多次重大修订。

1983年，其名称从C for Classes改为C++，并添加了虚函数、运算符重载和引用等众多特性。两年后，Stroustrup的《C++程序设计语言》第一版出版，为一种尚未成为官方标准的语言提供了完整参考。

1989年，C++ 2.0版发布，包含多重继承、静态成员函数和抽象类等特性。

九年后，C++标准委员会发布了该语言的标准化版本，该版本非正式地被称为C++98。

在编写本书时，对下一个C++版本的工作仍在继续。它最初预计将在2008年或2009年完成，这些日期使其获得了C++0x的绰号。（0x代表年份的最后两位数字。）

尽管C++0x尚未发布，但在其漫长的孵化期间，领先的C++工具已经添加了一些特性。你可以今天就开始利用该语言的几项重大改进。
