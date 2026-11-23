

```cpp
Buggy::Buggy(int inParam) : mParam(inParam)
{
    mGraphicDimension = new double;
}

Buggy::~Buggy()
{
    delete mGraphicDimension; // Avoid memory leak.
    mGraphicDimension = nullptr;
}

Buggy::Buggy(const Buggy& src)
{
    mParam = src.mParam;
    mGraphicDimension = new double;
    *mGraphicDimension = *(src.mGraphicDimension);
}

Buggy& Buggy::operator=(const Buggy& rhs)
{
    if (this == &rhs) {
        return *this;
    }

    mParam = rhs.mParam;
    delete mGraphicDimension;
    mGraphicDimension = new double;
    *mGraphicDimension = *(rhs.mGraphicDimension);
    return *this;
}

Buggy::Buggy(Buggy& src)
{
    mParam = src.mParam;
    mGraphicDimension = src.mGraphicDimension;
    src.mGraphicDimension = nullptr;
}

Buggy& Buggy::operator=(Buggy& rhs)
{
    if (this == &rhs) {
        return *this;
    }

    mParam = rhs.mParam;
    mGraphicDimension = rhs.mGraphicDimension;
    rhs.mGraphicDimension = nullptr;
    return *this;
}

double Buggy::fjord(double inVal)
{
    return inVal * mParam; // Changed data member name
}

void Buggy::turtle(int i, int j)
{
    std::cout << "i is " << i << ", j is " << j << std::endl; // Namespaces
}
```

对于此示例，你还应该提到建议使用智能指针，例如 C++11 的 shared_ptr，而不是原始的 mGraphicDimension 指针，并包含解释为什么推荐使用智能指针。

## 第 8 章：发现继承技术

关于继承的问题通常与关于类的问题采用相同的形式。面试官还可能要求你实现一个类层次结构，以证明你已经足够熟练地使用 C++，可以在不查阅书籍的情况下进行子类化。

### 需要记住的事项

- 子类化类的语法
- 从子类角度看 private 和 protected 的区别
- 方法重写和 virtual
- 析构函数应为 virtual 的原因
- 链式构造函数
- 向上转型和向下转型的方方面面
- 多态原则
- 纯虚方法和抽象基类
- 多重继承
- 运行时类型信息 (RTTI)
- C++11 继承的构造函数
- 类上的 C++11 final 关键字
- 方法上的 C++11 override 和 final 关键字

### 问题类型

继承问题中的许多陷阱都与把细节处理正确有关。在编写基类时，不要忘记将方法设为 virtual。如果将所有方法都标记为 virtual，请准备好为该决定辩护。你应该能够解释 virtual 的含义及其工作原理。另外，不要忘记在子类定义中在父类名称前加上 public 关键字（例如，class Sub : public Super）。在面试中不太可能要求你执行非公有继承。

更具挑战性的继承问题涉及超类和子类之间的关系。请确保你了解不同访问级别的工作原理，以及 private 和 protected 之间的区别。提醒自己注意所谓的对象切片（slicing）现象，即某些类型的强制转换会导致类丢失其子类信息。

## 第 9 章：理解 C++ 的怪癖和奇特之处

许多面试官倾向于关注更晦涩的案例，因为这样经验丰富的 C++ 程序员可以证明他们已经攻克了 C++ 中不寻常的部分。有时面试官难以想出有趣的问题，最终会问出他们能想到的最晦涩的问题。

### 需要记住的事项

- 引用在声明时必须绑定到一个变量，且绑定关系不能更改。
- 按引用传递相对于按值传递的优势
- const 的多种用途
- static 的多种用途
- C++ 中的不同类型的强制转换
- 右值和左值之间的区别
- typedef 的工作原理
- C++11 右值引用
- 带有移动构造函数和移动赋值运算符的 C++11 移动语义
- 使用模板别名特性的 C++11 类型别名
- C++11 统一初始化
- C++11 替代函数语法
- C++11 nullptr

### 问题类型

要求候选人定义 const 和 static 是一个经典的 C++ 面试问题。这两个关键字提供了一个评估标准，面试官可以据此评估答案。例如，一般的候选人会谈论静态方法和静态数据成员。优秀的候选人会给出静态方法和静态数据成员的良好示例。出色的候选人还会了解静态链接和函数中的静态变量。

本章描述的边界情况也以查找错误（bug）类型的问题出现。请注意引用的误用。例如，想象一个包含引用作为数据成员的类：

```
class Gwenyth
{
public:
    int& mCaversham;
};
```

因为 mCaversham 是一个引用，它需要在构造类时绑定到一个变量。为此，你需要使用构造函数初始化列表。该类可以将要引用的变量作为构造函数的参数：

```
class Gwenyth
{
public:
    Gwenyth(int i);
    int& mCaversham;
};

Gwenyth::Gwenyth(int i) : mCaversham(i)
{
}
```

## 第 10 章：处理错误

经理们有时会避免雇佣应届毕业生或新手程序员担任关键（且高薪）的工作，因为人们认为他们无法编写生产质量的代码。你可以通过在面试中展示你的错误处理技能，向面试官证明你的代码不会随机崩溃。

### 需要记住的事项

- 异常的语法
- 以 const 引用捕获异常。
- 对于生产代码，异常层次结构优于少数几个通用异常。
- C++ 中的异常规范与 Java 中的不同。
- 抛出异常时，智能指针有助于避免内存泄漏。
- 抛出异常时栈展开的工作原理基础
- 如何在构造函数和析构函数中处理错误
- 为什么你永远不应该在 C++ 中使用 C 函数 setjmp() 和 longjmp()

### 问题类型

面试官会留意你如何报告和处理错误。当要求你编写一段代码时，请确保实现适当的错误处理。

你可能会被要求给出异常抛出时栈展开工作原理的高层概述，而无需实现细节。

当然，并非所有程序员都理解或欣赏异常。有些人甚至可能出于性能原因对它们抱有完全毫无根据的偏见。如果面试官要求你不使用异常来做某事，你将不得不回归到传统的 nullptr 检查和错误代码。那将是展示你对 nothrow new 知识的好时机。

面试官还可能以“你会使用这个吗？”的形式提问。一个示例问题可能是：“你会在 C++ 中也使用 setjmp()/longjmp() 吗，因为它们比异常更高效？”你的答案应该是坚决的否定，因为 setjmp()/longjmp() 在 C++ 中根本无法工作，因为它们绕过了作用域析构函数，而且异常有巨大性能惩罚这一事实是一种误解。在现代编译器中，异常的开销接近于零。

## 第 11、12、13 和 17 章：标准模板库

如你所见，STL 的某些方面可能难以使用。除非你自称是 STL 专家，否则很少有面试官会期望你背诵 STL 类的细节。如果你知道你应聘的工作大量使用 STL，你可能希望在面试前一天写一些 STL 代码来刷新记忆。否则，回顾 STL 的高层设计及其基本用法应该就足够了。

### 需要记住的事项

- 不同类型的容器及其与迭代器的关系
- `vector` 的基本用法，它可能是最常用的 STL 类
- 关联容器的用法，例如 `map`
- C++11 无序关联容器的用法，例如 `unordered_map`，以及与关联容器的区别
- STL 算法的目的及一些内置算法
- 扩展 STL 的方式（细节大概率不需要）
- 与 STL 算法结合使用的 C++11 lambda 表达式
- remove-erase 惯用法
- 你对 STL 的个人看法。

### 问题类型

如果面试官执意要问详细的 STL 问题，他们可能问的问题类型没有界限。不过，如果你对语法感到不确定，应该在面试中说明显而易见的事情——“当然，在实际生活中，我会在《Professional C++》中查询这一点，”但我相当确定它是这样工作的……” 至少这样可以提醒面试官，只要你掌握了基本思路，就应该原谅细节上的错误。

关于 STL 的高层问题通常用于评估你使用 STL 的程度，而无需让你回忆所有细节。例如，普通的 STL 用户熟悉关联容器和非关联容器。稍微高级一点的用户能够定义迭代器并描述迭代器如何与容器一起工作。更高级的用户应该熟悉 remove-erase 惯用法，并能够解释在哪些情况下可以使用它以及其优势是什么。面试官还可能评估你对 C++11 中新引入的 lambda 表达式的了解。其他高层问题可能会询问你对 STL 算法的经验，或者你是否定制过 STL。

## 第 14 章：使用字符串和正则表达式

字符串在各种应用中都非常重要。面试官很可能会至少问一个与 C++ 中字符串处理相关的问题。

### 需要记住的事项

- `std::string` 类
- C++ `std::string` 类与 C 风格字符串之间的区别，包括应避免 C 风格字符串的原因

