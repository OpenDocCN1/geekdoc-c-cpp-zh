

第 35 行和第 36 行，指针被赋予它们的返回值。第 37 行，value 被赋予成功值 0。第 39 行，value 被返回。

对该程序的一个改进可能是声明以下内容：

```
enum ERR_CODE { SUCCESS, ERROR };
```

然后，程序可以返回 SUCCESS 或 ERROR，而不是返回 0 或 1。除非另有说明，枚举常量根据其顺序被赋予整数值，因此第一个枚举值（SUCCESS）被赋予值 0，第二个被赋予值 1。

## 按引用返回值

虽然 ReturnPointer 程序可以工作，但通过使用引用而不是指针，可以使其更易于阅读和维护。清单 12.8 中的 ReturnReference 程序展示了同一程序的重写版本，该版本使用引用并包含了 ERR_CODE 枚举。

### 清单 12.8 ReturnReference.cpp 的完整文本

```
1: #include <iostream>
2:
3: enum ERR_CODE { SUCCESS, ERROR };
4:
5: ERR_CODE factor(int, int&, int&);
6:
7: int main()
8: {
9:     int number, squared, cubed;
10:    ERR_CODE result;
11:
12:    std::cout << "Enter a number (0 - 20): ";
13:    std::cin >> number;
14:
15:    result = factor(number, squared, cubed);
16:
17:    if (result == SUCCESS)
18:    {
19:        std::cout << "\nnumber: " << number << "\n";
20:        std::cout << "square: " << squared << "\n";
21:        std::cout << "cubed: " << cubed << "\n";
22:    }
23:    else
24:    {
25:        std::cout << "Error encountered!\n";
26:    }
27:    return 0;
28: }
29:
30: ERR_CODE factor(int n, int &rSquared, int &rCubed)
31: {
32:    if (n > 20)
```

### 清单 12.8 续

```
33: {
34:     return ERROR; // simple error code
35: }
36: else
37: {
38:     rSquared = n*n;
39:     rCubed = n*n*n;
40:     return SUCCESS;
41: }
42: }
```

以下是 ReturnReference 程序的示例输出：

Enter a number (0-20): 3
number: 3
square: 9
cubed: 27

ReturnReference 程序与 ReturnPointer 程序基本相同，只有两个例外。ERR_CODE 枚举使得第 34 行和第 40 行的错误报告以及第 17 行的错误处理更加明确。

然而，更大的变化是 factor() 现在被声明为接受 squared 和 cubed 的引用，而不是指针。这使得对这些参数的操作更加简单且易于理解。

## 总结

在这一小时中，你使用了引用，引用的用途与指针相似，有时会被误认为是指针。区别在于，指针是保存对象地址的变量，而引用是对象的别名。

理解指针和引用的区别很重要。

引用是另一个对象的别名，该对象称为目标。引用充当目标的替代名称。对引用执行的任何操作实际上都会影响目标。

引用提供了指针的功能，但语法更简单。

## 问答

Q. 如果指针可以完成引用能做的一切，为什么还要使用引用？

A. 引用更易于使用和理解。间接访问被隐藏，无需反复解引用变量。

### Q. 如果引用更易于使用，为什么还要使用指针？

A. 引用不能为 NULL，也不能重新赋值。指针提供了更大的灵活性，但使用起来稍微困难一些。

### Q. 迪士尼世界是否有一个物种灭绝了？

A. 位于佛罗里达州奥兰多市迪士尼世界的 Discovery Island 自然保护区曾是深色海滨雀的最后家园，这是一种不迁徙的鸟类，其主要栖息地是佛罗里达州的 Merritt Island 和 St. Johns River。

喷洒杀虫剂 DDT、为控制蚊子而故意泛滥以及高速公路建设都严重破坏了该鸟类的栖息地，导致其种群在 20 世纪下半叶不断减少。到 1979 年，已知仅存六只这种雀鸟——而且全部是雄性。

最后四只雀鸟被带到迪士尼的自然保护区，与 Scott's 海滨雀进行杂交繁殖计划，但未成功。

该物种于 1990 年被宣布灭绝。

## 研讨会

### 测验

- 1. 什么是引用？
- A. 别名
- B. 同义词
- C. A 和 B 都是

- 2. 创建引用使用什么运算符？
- A. ->
- B. &
- C. *

- 3. 在 C++ 中，向被调用函数传递变量的默认机制是什么？有哪些技术可以覆盖该机制？
- A. 按值传递
- B. 按引用传递
- C. 传递沙拉

## 答案

1. C. 引用是另一个变量或对象的别名或同义词。

2. B. 声明引用时使用 & 符号。引用在声明时必须初始化。你不能像使用指针那样拥有一个空引用。

3. A. 按值传递，即将变量的副本传递给函数，而不是原始变量——这防止函数更改原始值。指针是绕过按值传递的一种方法，因为传递的是原始值的地址。引用是另一种方法，因为传递的是原始变量的别名。

## 活动

- 1. 修改 ReturnPointer 程序，使用引用而不是指针。

- 2. 重写 ReferenceSwap 程序以交换三个数字。

要查看这些活动的解答，请访问本书的网站 http://cplusplus.cadenhead.org。

## 第 13 小时

### 开发高级引用和指针

### 本小时你将学到：

- 如何使用按引用传递来提高程序效率
- 如何决定何时使用引用、何时使用指针
- 如何避免使用指针时的内存问题
- 如何避免使用引用的陷阱

### 为提高效率而按引用传递

每次按值将对象传递给函数时，都会创建该对象的副本。每次按值从函数返回对象时，也会创建另一个副本。

对于较大的用户自定义对象，这些副本的开销很大。你会使用比需要更多的内存，程序运行速度也会更慢。

用户自定义对象在栈上的大小是其各成员变量大小之和。这些成员变量反过来也可能是用户自定义对象。通过复制将如此庞大的结构放到栈上传递，在性能和内存消耗方面代价高昂。

还有另一种开销。对于你创建的类，每个这样的临时副本是在编译器调用特殊构造函数（即拷贝构造函数）时创建的。

在第 14 小时“调用高级函数”中，你将学习拷贝构造函数的工作原理以及如何创建自己的拷贝构造函数。目前，只需知道每次将对象的临时副本放入栈中时都会调用拷贝构造函数。当临时对象被销毁时（即函数返回时），会调用对象的析构函数。如果按值返回对象，也必须创建并销毁该对象的副本。

对于大型对象，这些构造函数和析构函数调用在速度和内存使用方面代价高昂。为了说明这一观点，清单 13.1 中的 ObjectRef 程序创建了一个精简的用户自定义对象：SimpleCat。实际对象会更大、开销更高，但这足以展示拷贝构造函数和析构函数被调用的频率。

该程序创建 SimpleCat 对象，然后调用两个函数。第一个函数按值接收 SimpleCat，然后按值返回它。第二个函数按引用获取其参数，这意味着它接收的是对象的指针而不是对象本身，并返回对象的指针。

按引用传递避免了创建副本和调用拷贝构造函数，因此通常更高效。另一方面，它也传递对象本身，从而使该对象在被调用函数中暴露于更改之中。

### 清单 13.1 ObjectRef.cpp 的完整文本

```
1: #include <iostream>
2:
3: class SimpleCat
4: {
5: public:
6: SimpleCat(); // constructor
7: SimpleCat(SimpleCat&); // copy constructor
8: ~SimpleCat(); // destructor
9: };
10:
11: SimpleCat::SimpleCat()
12: {
13: std::cout << "Simple Cat Constructor ...\n";
14: }
15:
16: SimpleCat::SimpleCat(SimpleCat&)
17: {
18: std::cout << "Simple Cat Copy Constructor ...\n";
19: }
20:
21: SimpleCat::~SimpleCat()
22: {
23: std::cout << "Simple Cat Destructor ...\n";
24: }
25:
26: SimpleCat FunctionOne(SimpleCat theCat);
27: SimpleCat* FunctionTwo(SimpleCat *theCat);
28:
29: int main()
30: {
31: std::cout << "Making a cat ...\n";
32: SimpleCat Frisky;
33: std::cout << "Calling FunctionOne ...\n";
34: FunctionOne(Frisky);
```

