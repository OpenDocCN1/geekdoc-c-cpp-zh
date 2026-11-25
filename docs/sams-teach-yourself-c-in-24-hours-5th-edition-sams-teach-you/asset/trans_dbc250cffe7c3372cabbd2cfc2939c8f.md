

## Q. 如果引用更容易，为什么还要使用指针？

A. 引用不能为 NULL，且不能重新赋值。指针提供了更大的灵活性，但使用起来稍微困难一些。

## Q. 迪士尼世界是否有一个物种灭绝了？

A. 位于佛罗里达州奥兰多市迪士尼世界的 Discovery Island 自然保护区曾是 Dusky Seaside Sparrow（暗色海滨雀）的最后家园，这是一种不迁徙的鸟类，其主要栖息地是佛罗里达州的 Merritt Island 和 St. Johns River。

DDT 杀虫剂的喷洒、为控制蚊虫而人为泛滥以及高速公路建设都严重破坏了该鸟类的栖息地，导致其种群在 20 世纪下半叶不断减少。到 1979 年，已知仅存六只海滨雀——且全部为雄性。

最后四只海滨雀被带到迪士尼的自然保护区，与 Scott's Seaside Sparrow 进行杂交繁殖计划，但未成功。

该物种于 1990 年被宣布灭绝。

## 工作坊

现在你已经有机会看到引用的实际应用，可以回答几个问题并完成一些练习来检查你的知识。

## 测验

- 1. 什么是引用？
- A. 别名
- B. 同义词
- C. 既是 a 也是 b

- 2. 创建引用使用什么运算符？
- A. ->
- B. &
- C. *

- 3. 在 C++ 中，向被调用函数传递变量的默认机制是什么？有哪些技术可以覆盖该机制？
- A. 按值传递
- B. 按引用传递
- C. 传沙拉

## 答案

- 1. C. 引用是另一个变量或对象的别名或同义词。

- 2. B. 声明引用时使用与符号（&）。引用在声明时必须初始化。你不能像使用指针那样拥有一个空引用。

- 3. A. 按值传递，即将变量的副本传递给函数，而不是原始变量——这防止了函数更改原始值。指针是绕过按值传递的一种方法，因为传递的是原始值的地址。引用是另一种方法，因为传递的是原始变量的别名。

## 活动

- 1. 修改 ReturnPointer 程序，使用引用而非指针。

- 2. 重写 ReferenceSwap 程序以交换三个数字。

要查看这些活动的解答，请访问本书的网站 http://cplusplus.cadenhead.org。

## 开发高级引用和指针

### 本小时你将学到：

- 如何使用按引用传递来提高程序效率
- 如何决定何时使用引用、何时使用指针
- 如何避免使用指针时的内存问题
- 如何避免使用引用时的陷阱

### 为提高效率而按引用传递

每次按值将对象传入函数时，都会创建该对象的副本。每次按值从函数返回对象时，也会创建另一个副本。

对于较大的用户自定义对象，这些副本的开销非常大。你会使用比需要更多的内存，程序运行也会更慢。

用户自定义对象在栈上的大小是其各成员变量大小之和。而这些成员变量本身也可能是用户自定义对象。通过将如此庞大的结构体复制到栈上来传递，在性能和内存消耗方面代价高昂。

还有另一种开销。对于你创建的类，每个这样的临时副本是在编译器调用特殊构造函数（即拷贝构造函数）时创建的。

在第 14 小时“调用高级函数”中，你将学习拷贝构造函数的工作原理以及如何自定义拷贝构造函数。目前，只需知道每次将对象的临时副本放入栈中时都会调用拷贝构造函数。当临时对象被销毁（即在函数返回时）时，会调用该对象的析构函数。如果按值返回对象，也必须创建并销毁该对象的副本。

对于大型对象，这些构造函数和析构函数的调用在速度和内存使用方面代价高昂。为了说明这一观点，清单 13.1 中的 ObjectRef 程序创建了一个精简的用户自定义对象：SimpleCat。实际对象会更大、开销更大，但这足以展示拷贝构造函数和析构函数被调用的频率。

该程序创建 SimpleCat 对象，然后调用两个函数。第一个函数按值接收 SimpleCat 并按值返回它。第二个函数按引用获取其参数，这意味着它接收对象的指针而非对象本身，并返回对象的指针。

按引用传递避免了创建副本和调用拷贝构造函数，因此通常更高效。另一方面，它也传递对象本身，从而使该对象在被调用函数中面临被修改的风险。

### 清单 13.1 ObjectRef.cpp 的完整文本

```cpp
#include <iostream>

class SimpleCat
{
public:
    SimpleCat();          // constructor
    SimpleCat(const SimpleCat&); // copy constructor
    ~SimpleCat();         // destructor
};

SimpleCat::SimpleCat()
{
    std::cout << " Simple Cat Constructor ...\n";
}

SimpleCat::SimpleCat(SimpleCat&)
{
    std::cout << " Simple Cat Copy Constructor ...\n";
}

SimpleCat::~SimpleCat()
{
    std::cout << " Simple Cat Destructor ...\n";
}

SimpleCat FunctionOne(SimpleCat theCat);
SimpleCat& FunctionTwo(SimpleCat &theCat);

int main()
{
    std::cout << " Making a cat ...\n";
    SimpleCat Frisky;
    std::cout << " Calling FunctionOne ...\n";
    FunctionOne(Frisky);
    std::cout << "Calling FunctionTwo ...\n";
    FunctionTwo(&Frisky);
    return 0;
}

// FunctionOne, passes by value
SimpleCat FunctionOne(SimpleCat theCat)
{
    std::cout << "Function One. Returning ...\n";
    return theCat;
}

// functionTwo, passes by reference
SimpleCat* FunctionTwo (SimpleCat *theCat)
{
    std::cout << "Function Two. Returning ...\n";
    return theCat;
}
```

将显示以下输出：

1: 正在创建一只猫 ...
2: Simple Cat 构造函数 ...
3: 正在调用 FunctionOne ...
4: Simple Cat 拷贝构造函数 ...
5: Function One. 正在返回 ...
6: Simple Cat 拷贝构造函数 ...
7: Simple Cat 析构函数 ...
8: Simple Cat 析构函数 ...
9: 正在调用 FunctionTwo ...
10: Function Two. 正在返回 ...
11: Simple Cat 析构函数 ...

此处显示的行号不会实际显示。它们仅添加用于帮助文本中的分析。

在第 3-9 行声明了一个非常简化的 SimpleCat 类。构造函数、拷贝构造函数和析构函数都会打印一条信息性消息，以便你知道它们何时被调用。

在第 31 行，main() 打印一条消息；你可以在输出第 1 行看到它。在第 32 行，实例化一个 SimpleCat 对象。这会导致调用构造函数，构造函数的输出显示在输出第 2 行。

在第 33 行，main() 报告正在调用 FunctionOne()，这会生成输出第 3 行。因为 FunctionOne() 是按值传递 SimpleCat 对象来调用的，所以在栈上作为被调用函数的局部对象创建了一个 SimpleCat 对象的副本。这会导致调用拷贝构造函数，从而生成输出第 4 行。

程序执行跳转到被调用函数中的第 43 行，该行打印一条信息性消息（输出第 5 行）。然后函数返回，按值返回 SimpleCat 对象。这会再次创建对象的副本，调用拷贝构造函数并生成第 6 行。

FunctionOne() 的返回值未赋给任何对象，因此为返回创建的临时对象被丢弃，调用析构函数，从而生成输出第 7 行。由于 FunctionOne() 已结束，其局部副本超出作用域并被销毁，调用析构函数并生成第 8 行。

程序执行返回到 main()，并调用 FunctionTwo()，但参数是按引用传递的。不会产生副本，因此没有输出。FunctionTwo() 打印显示为输出第 10 行的消息，然后再次按引用返回 SimpleCat 对象，因此再次不会调用构造函数或析构函数。

最后，程序结束，Frisky 超出作用域，导致最后一次调用析构函数并打印输出第 11 行。

对 FunctionOne() 的调用，因为它按值传递了猫，产生了两次拷贝构造函数调用和两次析构函数调用，而对 FunctionTwo() 的调用则没有产生任何调用。

### 传递 const 指针

虽然向 FunctionTwo() 传递指针更高效，但也很危险。FunctionTwo() 本不应该修改传递给它的 SimpleCat 对象，但它却得到了 SimpleCat 的地址。这使对象面临不可接受的更改，并失去了按值传递所提供的保护。

按值传递就像把你的杰作的照片而不是真迹交给博物馆。如果破坏者在上面涂鸦，原件不会受到任何损害。按引用传递就像把你的家庭住址发给博物馆，并邀请客人过来观看真迹。

如果你想同时获得按值传递的安全性和按引用传递的效率，解决方案是传递一个指向 SimpleCat 的 const 指针。这样做可以防止在 SimpleCat 上调用任何非 const 成员函数，从而保护对象免受更改。清单 13.2 中的 ConstPasser 程序演示了这一想法。

