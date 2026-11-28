

```
// assignment operator
// - inserts a value into the container
asso_insert_iterator<Container>&
operator= (const typename Container::value_type& value) {
    container.insert(value);
    return *this;
}

// dereferencing is a no-op that returns the iterator itself
asso_insert_iterator<Container>& operator* () {
    return *this;
}

// increment operation is a no-op that returns the iterator itself
asso_insert_iterator<Container>& operator++ () {
    return *this;
}
asso_insert_iterator<Container>& operator++ (int) {
    return *this;
};

// convenience function to create the inserter
template <typename Container>
inline asso_insert_iterator<Container> asso_inserter (Container c)
{
    return asso_insert_iterator<Container>(c);
}
```

asso_insert_iterator 类派生自迭代器类，其中定义了相应的类型。传递的第一个模板参数是 output_iterator_tag，用于指定迭代器类别。第二个参数是迭代器所引用的值的类型，即容器的 value_type。由于输出迭代器只能用于写入内容，因此此类型定义不是必需的，所以你可以在这里传递 void。但是，如这里所示传递值类型适用于任何迭代器类别。

在创建时，迭代器将其容器存储在其容器成员中。任何被赋值的值都会通过 insert() 插入到容器中。运算符 * 和 ++ 是空操作，只返回迭代器本身。因此，迭代器保持控制权。如果使用通常的迭代器接口 *pos = value，则 *pos 表达式返回 *this，新值被赋给它。该赋值被转换为对容器的 insert(value) 调用。

在定义插入器类之后，通常的便捷函数 `asso_inserter` 被定义为便捷函数，用于创建和初始化插入器。以下程序使用这样的插入器将一些元素插入到无序集合中：

```cpp
// iter/ass0iter1.cpp
#include <iostream>
#include <unordered_set>
#include <vector>
#include <algorithm>
#include "print.hpp"
#include "ass0iter.hpp"

int main()
{
    std::unordered_set<int> coll;

    // create inserter for coll
    // - inconvenient way
    asso_insert_iterator<decltype(coll)> iter(coll);

    // insert elements with the usual iterator interface
    *iter = 1;
    iter++;
    *iter = 2;
    iter++;
    *iter = 3;

    PRINT_ELEMENTS(coll);

    // create inserter for coll and insert elements
    // - convenient way
    asso_inserter(coll) = 44;
    asso_inserter(coll) = 55;

    PRINT_ELEMENTS(coll);

    // use inserter with an algorithm
    std::vector<int> vals = { 33, 67, -4, 13, 5, 2 };
    std::copy (vals.begin(), vals.end(),     // source
               asso_inserter(coll));           // destination

    PRINT_ELEMENTS(coll);
}
```

`asso_inserter` 的常规应用演示了 `copy()` 调用：

```cpp
std::copy (vals.begin(), vals.end(),       // source
          asso_inserter(coll));              // destination
```

在这里，`asso_inserter(coll)` 创建一个插入器，将任何传递的参数插入到 `coll` 中，调用 `coll.insert(val)`。

其他语句详细演示了插入器的行为。程序的输出如下：

```
1 2 3
55 44 1 2 3
-4 33 55 44 67 1 13 2 3 5
```

请注意，此迭代器也可用于关联容器。因此，如果在包含指令和 `coll` 的声明中都将 `unordered_set` 替换为 `set`，程序仍然可以工作（尽管容器中的元素将被排序）。

## 第 10 章 STL 函数对象和使用 Lambda

本章详细讨论了将特定功能传递给算法和成员函数的特性，*函数对象*，简称 *仿函数*（在 6.10 节，第 233 页中介绍）。它涵盖了预定义函数对象、函数适配器和绑定器的完整集合以及函数组合的概念，提供了自定义函数对象的示例，并介绍了 lambda 的应用细节（在 3.1.10 节，第 28 页，和 6.9 节，第 229 页中介绍）。

因此，你将了解算法 `remove_if()` 和 `for_each()` 的细节和令人惊讶的行为。

### 10.1 函数对象的概念

函数对象，或 *仿函数*，是定义了 operator () 的对象，因此在以下示例中

```cpp
FunctionObjectType fo;
...
fo(...);
```

表达式 `fo()` 是对函数对象 `fo` 的 operator () 的调用，而不是对函数 `fo()` 的调用。起初，你可以将函数对象视为一种以更复杂方式编写的普通函数。与在函数体内编写所有函数语句不同：

```cpp
void fo() {
  statements
}
```

你将它们写在函数对象类的 operator () 函数体内：

```cpp
class FunctionObjectType {
 public:
 void operator()() {
 statements
 }
};
```

这种定义更复杂，但有三个重要优势：

- 函数对象可能更智能，因为它可能具有状态（影响函数对象行为的关联成员）。事实上，你可以拥有同一函数对象类的两个实例，它们可能同时具有不同的状态。这对于普通函数是不可能的。
- 每个函数对象都有自己的类型。因此，你可以将函数对象的类型传递给模板以指定某个行为，并且具有不同函数对象的容器类型也不同这一优势。
- 函数对象通常比函数指针更快。

有关这些优势的更多详细信息以及显示函数对象如何比普通函数更智能的示例，请参见 6.10.1 节，第 235 页。

在接下来的两个小节中，我将介绍另外两个关于函数对象的更详细示例。第一个示例演示如何利用每个函数对象通常都有自己的类型这一事实。第二个示例演示如何利用函数对象的状态，并导致 for_each() 算法的一个有趣属性，该属性将在 10.1.3 节，第 482 页中介绍。

#### 10.1.1 作为排序条件的函数对象

程序员通常需要一个带有特殊类的元素的有序集合（例如，Person 集合）。但是，你可能不想或无法使用通常的 operator < 来对对象进行排序。相反，你根据基于某个成员函数的特殊排序条件对对象进行排序。在这方面，函数对象可以提供帮助。考虑以下示例：

```cpp
// fo/sort1.cpp
#include <iostream>
#include <string>
#include <set>
#include <algorithm>
using namespace std;

class Person {
 public:
 string firstname() const;
 string lastname() const;
...
};

// class for function predicate
// - operator () returns whether a person is less than another person
class PersonSortCriterion {
public:
    bool operator() (const Person& p1, const Person& p2) const {
        // a person is less than another person
        // - if the last name is less
        // - if the last name is equal and the first name is less
        return p1.lastname() < p2.lastname() ||
               (p1.lastname() == p2.lastname() &&
                p1.firstname() < p2.firstname());
    }
};

int main()
{
        // create a set with special sorting criterion
    set<Person, PersonSortCriterion> coll;
    ...

        // do something with the elements
    for (auto pos = coll.begin(); pos != coll.end(); ++pos) {
        ...
    }
    ...
}
```

集合 coll 使用特殊的排序条件 PersonSortCriterion，该条件定义为函数对象类。PersonSortCriterion 以这种方式定义 operator ()，即它根据姓氏比较两个 Person，如果姓氏相同，则根据名字比较。coll 的构造函数会自动创建 PersonSortCriterion 类的一个实例，以便元素根据此排序条件进行排序。

请注意，排序条件 PersonSortCriterion 是一个类型。因此，你可以将其用作 set 的模板参数。如果将排序条件实现为普通函数（如在 6.8.2 节，第 228 页中所做），则这是不可能的。

所有使用此排序条件的集合都有自己的类型。你不能合并或赋值带有“正常”或其他用户定义排序条件的集合。因此，你不能通过任何操作破坏集合的自动排序；但是，你可以设计表示不同排序条件但具有相同类型的函数对象（参见 7.8.6 节，第 351 页）。

