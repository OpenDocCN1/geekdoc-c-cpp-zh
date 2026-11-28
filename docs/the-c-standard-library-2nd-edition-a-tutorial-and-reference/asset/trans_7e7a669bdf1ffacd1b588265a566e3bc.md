

## 5.1.3 元组的 I/O

元组类最初在 Boost 库中公开（参见 Boost）。在那里，tuple 提供了将值写入输出流的接口，但 C++ 标准库不支持此功能。使用以下头文件，你可以使用标准输出运算符 << 打印任何元组。

```cpp
// util/printtuple.hpp

#include <tuple>
#include <iostream>

// helper: print element with index IDX of tuple with MAX elements
template <int IDX, int MAX, typename... Args>
struct PRINT_TUPLE {
    static void print (std::ostream& strm, const std::tuple<Args...>& t) {
        strm << std::get<IDX>(t) << ((IDX+1==MAX ? "" : ","));
        PRINT_TUPLE<IDX+1,MAX,Args...>::print(strm,t);
    }
};

// partial specialization to end the recursion
template <int MAX, typename... Args>
struct PRINT_TUPLE<MAX,MAX,Args...> {
    static void print (std::ostream& strm, const std::tuple<Args...>& t) {
    }
};

// output operator for tuples
template <typename... Args>
std::ostream& operator << (std::ostream& strm,
                           const std::tuple<Args...>& t)
{
    strm << "[";
    PRINT_TUPLE<0,sizeof...(Args),Args...>::print(strm,t);
    return strm << "]";
}
```

此代码大量使用模板元编程，在编译时递归遍历元组的元素。PRINT_TUPLE<>::print() 的每次调用都会打印一个元素，并为下一个元素调用相同的函数。一个偏特化，其中当前索引 IDX 与元组中的元素数量 MAX 相等，结束此递归。例如，程序

```
// util/tuple2.cpp
#include "printtuple.hpp"
#include <tuple>
#include <iostream>
#include <string>
using namespace std;
int main()
{
  tuple <int,float,string> t(77,1.1,"more light");
  cout << "io: " << t << endl;
}
```

具有以下输出：

io: [77,1.1,more light]

这里，输出表达式

```
cout << t
```

调用

```
PRINT_TUPLE<0,3,Args...>::print(cout, t);
```

## 5.1.4 元组和对之间的转换

如第 71 页的表 5.2 所示，你可以用对来初始化一个双元素元组。此外，你可以将对赋值给双元素元组。

请注意，pair<> 提供了一个特殊构造函数，用于使用元组初始化其元素。详情请参见第 63 页的 5.1.1 节。还要注意，其他类型可能提供类似元组的接口。事实上，类 pair<>（参见第 62 页的 5.1.1 节）和类 array<>（参见第 268 页的 7.2.5 节）确实如此。

## 5.2 智能指针

自 C 语言以来，我们知道指针很重要，但也是麻烦的根源。使用指针的一个原因是，在常规作用域边界之外拥有引用语义。然而，要确保指针的生命周期与其所引用对象的生命周期匹配可能非常棘手，尤其是当多个指针引用同一个对象时。例如，要在多个集合中拥有同一个对象（参见第 7 章），你必须将指针传入每个集合，理想情况下，当其中一个指针被销毁时不应出现问题（没有“悬空指针”或对引用对象的多次删除），并且当对象的最后一个引用被销毁时也不应出现问题（没有“资源泄漏”）。

避免这类问题的常用方法是使用“智能指针”。它们之所以“智能”，是因为它们支持程序员避免刚才描述的这类问题。例如，智能指针可以非常“智能”，以至于它“知道”自己是否是指向对象的最后一个指针，并利用这一知识仅在它作为对象的“最后所有者”被销毁时才删除关联对象。

但是，请注意，仅提供一个智能指针类是不够的。智能指针在不同方面可以“智能”，并可能满足不同的优先级，因为你可能需要为这种“智能”付出代价。请注意，即使使用特定的智能指针，仍然可能滥用指针或编程出现错误行为。

自 C++11 起，C++ 标准库提供两种智能指针：

- 1. 类 `shared_ptr` 用于实现_共享所有权_概念的指针。多个智能指针可以引用同一个对象，以便在对它的最后一个引用被销毁时释放该对象及其关联资源。为了在更复杂的场景中执行此任务，提供了辅助类，例如 `weak_ptr`、`bad_weak_ptr` 和 `enable_shared_from_this`。

- 2. 类 `unique_ptr` 用于实现_独占所有权_或_严格所有权_概念的指针。该指针确保同一时间只有一个智能指针可以引用此对象。但是，你可以转移所有权。该指针特别适用于避免资源泄漏，例如在使用 `new` 创建对象后或期间发生异常时未调用 `delete`。

历史上，C++98 只有 C++ 标准库提供的一个智能指针类，即类 `auto_ptr`，它旨在执行 `unique_ptr` 现在提供的任务。但是，由于缺少构造函数和赋值运算符的移动语义等语言特性以及其他缺陷，该类被证明难以理解且容易出错。因此，在类 `shared_ptr` 随 TR1 引入、类 `unique_ptr` 随 C++11 引入之后，类 `auto_ptr` 正式随 C++11 弃用，这意味着除非你需要编译旧有代码，否则不应使用它。

所有智能指针类都定义在 `<memory>` 头文件中。

### 5.2.1 类 shared_ptr

几乎每个非平凡的程序都需要能够在多个位置同时使用或处理对象。因此，你需要从程序的多个位置“引用”一个对象。虽然语言提供了引用和指针，但这还不够，因为你通常需要确保在对象的最后一个引用被删除时，对象本身也被删除，这可能需要一些清理操作，例如释放内存或释放资源。

因此，我们需要一种“当对象不再被任何地方使用时进行清理”的语义。类 shared_ptr 提供这种共享所有权语义。因此，多个 shared_ptr 可以共享或“拥有”同一个对象。对象的最后所有者负责销毁它并清理与其关联的所有资源。

默认情况下，清理是调用 delete，假设对象是用 new 创建的。但你可以（而且通常必须）定义其他清理对象的方式。你可以定义自己的销毁策略。例如，如果你的对象是用 new[] 分配的数组，你必须定义清理执行 delete[]。其他示例包括删除关联资源，例如句柄、锁、关联的临时文件等。

总之，shared_ptr 的目标是在对象不再需要时（但不是在此之前）自动释放与对象关联的资源。

### 使用类 shared_ptr

你可以像使用任何其他指针一样使用 shared_ptr。因此，你可以赋值、复制和比较共享指针，以及使用运算符 * 和 -> 来访问指针所引用的对象。

请考虑以下示例：

```
// util/sharedptr1.cpp

#include <iostream>
#include <string>
#include <vector>
#include <memory>

using namespace std;

int main()
{
    // two shared pointers representing two persons by their name
    shared_ptr<string> pNico(new string("nico"));
    shared_ptr<string> pJutta(new string("jutta"));

    // capitalize person names
    (*pNico)[0] = 'N';
    pJutta->replace(0, 1, "J");

    // put them multiple times in a container
    vector<shared_ptr<string>> whoMadeCoffee;
    whoMadeCoffee.push_back(pJutta);
    whoMadeCoffee.push_back(pJutta);
    whoMadeCoffee.push_back(pNico);
    whoMadeCoffee.push_back(pJutta);
    whoMadeCoffee.push_back(pNico);
}
```

