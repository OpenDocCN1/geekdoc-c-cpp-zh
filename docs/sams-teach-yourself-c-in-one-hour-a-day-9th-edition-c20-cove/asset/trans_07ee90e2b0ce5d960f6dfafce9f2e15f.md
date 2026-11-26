

SomeFunc(smartPtr); // 所有权转移给 SomeFunc
// 不要再在调用者中使用 smartPtr！

这种机制显然不易于使用。然而，破坏性拷贝智能指针提供的优势在于，它们确保在任一时刻，只有一个活动指针指向一个对象。因此，破坏性拷贝是从函数返回指针的良好机制，你可以利用智能指针的“破坏性”特性来获益。

破坏性拷贝指针的实现与其他指针的实现有所不同，如清单 26.3 所示。

> **注意**
> std::auto_ptr 是迄今为止最流行（或臭名昭著，取决于你如何看待）的遵循破坏性拷贝原则的指针。这种智能指针在被传递给函数或复制到另一个指针后就无用了。
> 
> std::auto_ptr 在 C++11 中已被弃用。请改用 std::unique_ptr。

## 输入

## 清单 26.3 破坏性拷贝智能指针示例

```
template <typename T>
class destructivecopy_ptr
{
private:
    T* object;
public:
    destructivecopy_ptr(T* input) : object(input) {}
    ~destructivecopy_ptr() { delete object; }

    // copy constructor
    destructivecopy_ptr(destructivecopy_ptr& source)
    {
        // Take ownership on copy
        object = source.object;

        // destroy source
        source.object = 0;
    }

    // copy assignment operator
    destructivecopy_ptr& operator=(destructivecopy_ptr& source)
    {
        if (object != source.object)
        {
            delete object;
            object = source.object;
            source.object = 0;
        }
    }
};

int main()
{
    destructivecopy_ptr<int> num(new int);
    destructivecopy_ptr<int> copy = num;

    // num is now invalid
    return 0;
}
```

## 输出

此代码片段不产生任何输出

## 分析

清单 26.3 演示了破坏性拷贝智能指针的实现。第 10 至 17 行和第 20 至 28 行分别包含拷贝构造函数和拷贝赋值运算符。这些函数在拷贝时会使源失效；也就是说，拷贝构造函数在拷贝后将源中包含的指针设置为 NULL —— 因此得名破坏性拷贝。赋值运算符也做同样的事情。因此，num 在第 34 行被赋值给另一个指针时实际上已失效。这种行为与赋值这一行为相悖。

## 注意

> 清单 26.3 中对破坏性拷贝智能指针实现至关重要的拷贝构造函数和拷贝赋值运算符也招致了大量批评。与大多数 C++ 类不同，此智能指针类不能让拷贝构造函数和赋值运算符接受 const 引用，因为它需要在拷贝后使源失效。这偏离了传统的拷贝构造函数和赋值运算符语义，也使得使用此智能指针类反直觉。很少有程序员期望在拷贝或赋值步骤后，拷贝源或赋值源会被损坏。此类智能指针会销毁源的事实，也使它们不适合用于 std::vector 等 STL 容器，或你可能使用的任何其他动态集合类。这些容器需要在内部复制你的内容，并最终使指针失效。

因此，出于多种原因，建议你在程序中避免使用破坏性拷贝智能指针。

> **提示**
> 
> 请使用 `std::unique_ptr` 代替已弃用的 `std::auto_ptr`。
> 但是请注意，由于其私有拷贝构造函数和拷贝赋值运算符，`std::unique_ptr` 不能按值传递。它只能作为引用参数传递。

## 使用 std::unique_ptr

`std::unique_ptr` 引入于 C++11，与 `auto_ptr` 的不同之处在于它不允许拷贝或赋值。

> **提示**
> 
> 要使用类 `std::unique_ptr`，请包含此头文件：
> 
> `#include <memory>`

`unique_ptr` 是一个简单的智能指针，类似于清单 26.1 中所示的内容，但带有显式删除（即禁用）的拷贝构造函数和赋值运算符。因此，按值作为参数传递给函数或通过赋值时，无法创建副本。清单 26.4 演示了 `unique_ptr` 的用法。

## 输入

## 清单 26.4 使用 std::unique_ptr

```
#include <iostream>
#include <memory> // include this to use std::unique_ptr
using namespace std;

class Fish
{
public:
    Fish() { cout << "Fish: Constructed!" << endl; }
    ~Fish() { cout << "Fish: Destructed!" << endl; }

    void Swim() const { cout << "Fish swims in water" << endl; }
};

void MakeFishSwim(const unique_ptr<Fish>& inFish)
{
    inFish->Swim();
}

int main()
{
    unique_ptr<Fish> smartFish(new Fish);

    smartFish->Swim();
    MakeFishSwim(smartFish); // OK, as MakeFishSwim accepts reference

    unique_ptr<Fish> copySmartFish;
    // copySmartFish = smartFish; // error: operator= is disabled

    return 0;
}
```

## 输出

Fish: Constructed!
Fish swims in water
Fish swims in water
Fish: Destroyed!

## 分析

请遵循输出中可见的构造和销毁序列。请注意，尽管由 `smartFish` 指向的对象在 `main()` 中构造，如预期，它在未调用 `delete` 运算符的情况下也被（自动）销毁了。这就是 `unique_ptr` 的行为。超出作用域的指针通过析构函数释放其拥有的对象。请注意在第 23 行，如何将 `smartFish` 作为参数传递给 `MakeFishSwim()`。这不是拷贝步骤，因为 `MakeFishSwim()` 按引用接受参数，如第 13 行所示。如果你从第 13 行中删除引用符号 `&`，你会立即遇到由私有构造函数导致的编译错误。同样，如第 26 行所示，将一个 `unique_ptr` 对象赋值给另一个 `unique_ptr` 对象是不允许的，原因是私有拷贝赋值运算符。

简而言之，`unique_ptr` 比 `auto_ptr` 更安全，因为它在拷贝或赋值期间不会使源智能指针对象失效。然而，它通过在销毁时释放对象，允许简单的内存管理。

## 提示

清单 26.4 演示了 `unique_ptr` 不支持拷贝：

```
copySmartFish = smartFish; // error: operator= is private
```

然而，它确实支持移动语义。因此，一个可行的选项是

```
unique_ptr<Fish> sameFish(std::move(smartFish));
// smartFish is empty henceforth
```

如果你要编写一个需要捕获 `unique_ptr` 的 lambda 表达式，你会在 lambda 捕获中使用 `std::move()` 函数（引入于 C++14）：

```
std::unique_ptr<char> alphabet(new char);
*alphabet = 's';
auto lambda = [capture = std::move(alphabet)]() { std::cout <<
// alphabet is empty henceforth as contents have been 'moved'
lambda();
```

如果前面的代码看起来太过晦涩，请不要沮丧；它很复杂，并涵盖了大多数专业程序员可能永远不会遇到的用例。

## 提示

编程多线程应用程序时，请将 `std::shared_ptr` 与 `std::atomic<>` 一起用于对共享数据进行线程安全操作。C++20 通过 `std::atomic<std::shared_ptr<T>>` 引入了偏模板特例化，用于使用智能指针进行线程安全的对象共享。

## 流行的智能指针库

很明显，随 C++ 标准库提供的智能指针版本无法满足每位程序员的要求。这正是为什么外面有许多智能指针库的原因。

Boost (www.boost.org) 提供了一些经过良好测试和文档完善的智能指针类，以及许多其他有用的实用程序类。你可以查找有关 Boost 智能指针的信息

