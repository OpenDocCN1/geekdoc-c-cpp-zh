

## 测验

- 1. 在 C++ 中，用于从堆分配和释放空间的关键字是什么？
  - A. alloc 和 dealloc
  - B. public 和 private
  - C. new 和 delete

- 2. 如果你自己不执行 delete，当对象被删除（析构函数被调用）时是什么时候？
  - A. 当程序结束时
  - B. 当对象的作用域结束时
  - C. 永远不会

- 3. 对指针执行 delete 后仍使用该指针，这种指针叫什么？
  - A. 空指针
  - B. 悬垂指针
  - C. 指针姐妹

## 答案

- 1. C. new 用于在堆上分配空间，delete 用于释放空间。
- 2. B. 当对象的作用域退出时，该对象会自动被删除。如果程序员在 main() 中创建了对象且未删除，当 main() 退出时，析构函数会被调用。清单 11.1 的输出展示了这种情况。
- 3. B. 悬垂指针。你并不真正知道该内存位置被用来做什么！

## 活动

- 1. 向 HeapCreator 程序添加一只名为 Spooky 的猫。
- 2. 修改 HeapAccessor 程序，使其不使用箭头运算符。

要查看这些活动的解答，请访问本书网站 http://cplusplus.cadenhead.org。

## 本小时你将学到：

- 什么是引用
- 引用与指针有何不同
- 如何创建和使用引用
- 引用的局限性是什么
- 如何通过引用将值和对象传入和传出函数

## 什么是引用？

在过去两个小时里，你学习了如何使用指针操作堆上的对象并间接引用那些对象。引用，即本小时的主题，为你提供了几乎与指针相同的能力，但语法更加简单。

引用是一个别名。当你创建引用时，用另一个对象的名称（即目标）对其进行初始化。从那时起，引用充当目标的替代名称，你对引用所做的任何操作实际上都是对目标进行的操作。

你可能在其他地方读到过引用就是指针，但这并不正确。虽然引用通常是使用指针实现的，但这仅是编译器创建者需要关心的问题；作为程序员，你必须将这两个概念区分开来。

指针是保存另一个对象地址的变量。引用是对象的别名。

## 创建引用

你可以通过编写目标对象的类型，后跟引用运算符 &，再后跟引用名称来创建引用。引用可以使用任何合法的变量名，但本书中所有引用名称都以 r 开头，第二个字母大写。因此，如果你有一个名为 someInt 的整数变量，可以使用以下语句为该变量创建引用：

```
int &rSomeRef = someInt;
```

这句话读作“rSomeRef 是一个引用，指向一个初始化为引用 someInt 的整数。”清单 12.1 中的 Reference 程序展示了如何创建和使用引用。

### 清单 12.1 Reference.cpp 的完整文本

```
1: #include <iostream>
2:
3: int main()
4: {
5:   int intOne;
6:   int &rSomeRef = intOne;
7:
8:   intOne = 5;
9:   std::cout << "intOne: " << intOne << std::endl;
10: std::cout << "rSomeRef: " << rSomeRef << std::endl;
11:
12: rSomeRef = 7;
13: std::cout << "intOne: " << intOne << std::endl;
14: std::cout << "rSomeRef: " << rSomeRef << std::endl;
15:
16: return 0;
}
```

Reference 程序产生以下输出：

```
intOne: 5
rSomeRef: 5
intOne: 7
rSomeRef: 7
```

在第 5 行，声明了一个局部 int 变量 intOne。在第 6 行，声明并初始化了一个指向 int 的引用 rSomeRef，使其引用 intOne。如果你声明了一个引用但未对其初始化，将会得到编译器错误。引用必须初始化。

在第 8 行，intOne 被赋值为 5。在第 9-10 行，显示 intOne 和 rSomeRef 中的值，它们相同，因为 rSomeRef 只是 intOne 的引用。

在第 12 行，7 被赋值给 rSomeRef。因为这是一个引用，它是 intOne 的别名，因此 7 实际上被赋值给了 intOne，如第 13-14 行的显示所示。

### 注意

引用运算符 & 与地址运算符使用的符号相同。在此情况下，它用于声明中。
请记住，对于指针，声明中的星号 (*) 表示该变量是指针。在语句中，当与指针一起使用时，它是间接运算符；当在数学表达式中使用时，它是乘法运算符。

## 对引用使用地址运算符

如果你询问引用的地址，它将返回目标的地址。这就是引用的本质——它们是目标的别名。
清单 12.2 中的 Reference2 程序演示了这一概念。

### 清单 12.2 Reference2.cpp 的完整文本

```
1: #include <iostream>
2:
3: int main()
4: {
5:    int intOne;
6:    int &rSomeRef = intOne;
7:
8:   intOne = 5;
9:   std::cout << "intOne: " << intOne << std::endl;
10:  std::cout << "rSomeRef: " << rSomeRef << std::endl;
11:
12:  std::cout << "&intOne: " << &intOne << std::endl;
13:  std::cout << "&rSomeRef: " &rSomeRef << std::endl;
14:
15:   return 0;
16: }
```

以下是 Reference2 程序的输出：

```
intOne: 5
rSomeRef: 5
intOne: 0x60fe98
&rSomeRef: 0x60fe98
```

再次说明，rSomeRef 被初始化为 intOne 的引用。这次显示了两个变量的地址，它们相同。C++ 不提供访问引用本身地址的方法，因为这没有意义，就像使用指针或其他变量时那样。引用在创建时初始化，并且始终充当其目标的同义词，即使应用了地址运算符也是如此。

例如，如果你有一个名为 President 的类，你可以按如下方式声明该类的一个实例：

```
President Millard_Fillmore;
```

然后你可以声明一个指向 President 的引用，并用此对象对其进行初始化：

```
President &Fillmore = Millard_Fillmore;
```

只有一位总统；两个标识符引用同一个类的同一个对象。你对 Fillmore 采取的任何操作也会作用于 Millard_Fillmore。

请注意区分清单 12.2 第 6 行上的 & 符号（它声明了一个名为 rSomeRef 的指向 int 的引用）和第 12、13 行上的 & 符号（它们返回整数变量 intOne 和引用 rSomeRef 的地址）。

通常，当你使用引用时，不会使用地址运算符。你就像使用目标变量一样使用引用。这在第 10 行中有所体现。

即使是经验丰富的 C++ 程序员，他们知道引用不能重新赋值且始终是其目标的别名，也可能会对尝试重新赋值引用时发生的情况感到困惑。看似重新赋值的操作，实际上是将新值赋给了目标。

清单 12.3 中的 Assignment 程序演示了这一点。

### 清单 12.3 Assignment.cpp 的完整文本

```
1: #include <iostream>
2:
3: int main()
4: {
5:    int intOne;
6:   int &rSomeRef = intOne;
7:
8:   intOne = 5;
9:   std::cout << "intOne:\t" << intOne << std::endl;
10:  std::cout << "&rSomeRef:\t" &rSomeRef << std::endl;
11:  std::cout << "&intOne:\t" &intOne << std::endl;
12:  std::cout << "&rSomeRef:\t" &rSomeRef << std::endl;
13:
14:  int intTwo = 8;
15:  rSomeRef = intTwo; // not what you think!
16:  std::cout << "intTwo:\t" << intTwo << std::endl;
17:  std::cout << "intTwo:\t" << intTwo << std::endl;
18:     std::cout << "rSomeRef:\t" << rSomeRef << std::endl;
19:     std::cout << "intOne:\t" << intOne << std::endl;
20:     std::cout << "intTwo:\t" << intTwo << std::endl;
21:     std::cout << "rSomeRef:\t" << rSomeRef << std::endl;
22:     return 0;
23: }
```

程序显示以下输出：

intOne: 5
rSomeRef: 5
intOne: 0x60fe98
intTwo: 8
rSomeRef: 0x60fe98

intOne: 8
intTwo: 8
rSomeRef: 8
intOne: 0x60fe98
intTwo: 0x60fe94
rSomeRef: 0x60fe98

再次说明，在第 5-6 行声明了一个整数变量和一个指向整数的引用。在第 8 行，整数被赋值为 5，在第 9-11 行打印了值及其地址。

在第 14 行，创建并初始化了一个新变量 intTwo，值为 8。在第 15 行，程序尝试将 rSomeRef 重新赋值为 intTwo 的别名，但实际情况并非如此。

相反，rSomeRef 继续充当 intOne 的别名，因此此赋值完全等同于以下语句：

```
intOne = intTwo;
```

果然，当显示 intOne 和 rSomeRef 的值时（第 16-18 行），它们与 intTwo 相同。事实上，当在第 19-21 行打印地址时，你会看到 rSomeRef 继续引用 intOne 而不是 intTwo。

## 什么可以被引用？

任何对象都可以被引用，包括用户定义的对象。请注意，你是创建对象的引用，而不是类或 int 等数据类型的引用。你不应这样写：

```
int &intRef = int; // wrong
```

