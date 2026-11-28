

```cpp
pos = find_if (coll.begin(), coll.end(),      // range
               pred);                          // search criterion
```

你不会遇到行为细节写在别处，需要向上滚动才能找出 find_if() 到底在查找什么的问题，除非你有并信任相应的注释。此外，C++ 编译器对 lambda 的优化优于普通函数。

更何况，在这种情况下，访问 x 和 y 变得非常丑陋。在 C++11 之前，使用函数对象（参见第 6.10 节，第 233 页）的常用方案展示了这种方法的全部丑陋：

```cpp
class Pred
{
  private:
    int x;
    int y;
  public:
    Pred (int xx, int yy) : x(xx), y(yy) {
    }
    bool operator() (int i) const {
        return i > x && i < y;
    }
};
...
pos = find_if (coll.begin(), coll.end(),      // range
               Pred(x,y));                     // search criterion
```

- 与使用绑定器（在第 6.10.3 节，第 241 页介绍）相比：

  ```cpp
  pos = find_if (coll.begin(), coll.end(),      // range
                 bind(logical_and<bool>(),
                      bind(greater<int>(),_1,x),
                      bind(less<int>(),_1,y)));
  ```

  你不会在理解这里定义的表达式时遇到问题。

总而言之，lambda 提供了使用 STL 算法的第一种方便、可读、快速且易于维护的方法。

### 将 lambda 用作排序标准

作为另一个示例，让我们使用 lambda 表达式来定义对 Person 向量进行排序时的标准（有关使用函数定义排序标准的相应程序，参见第 6.8.2 节，第 228 页）：

```cpp
// stl/sort2.cpp
#include <algorithm>
#include <deque>
#include <string>
#include <iostream>
using namespace std;

class Person {
public:
    string firstname() const;
    string lastname() const;
    ...
};

int main()
{
    deque<Person> coll;
    ...
    // sort Persons according to lastname (and firstname):
    sort(coll.begin(), coll.end(),
        [] (const Person& p1, const Person& p2) { // sort criterion
            return p1.lastname()<p2.lastname() ||
                   (p1.lastname()==p2.lastname() &&
                    p1.firstname()<p2.firstname());
        });
    ...
}
```

### Lambda 的局限性

然而，lambda 并非在每种情况下都更好。例如，考虑使用 lambda 来指定关联容器的排序标准：

```cpp
auto cmp = [] (const Person& p1, const Person& p2) {
    return p1.lastname()<p2.lastname() ||
           (p1.lastname()==p2.lastname()&&
            p1.firstname()<p2.firstname());
};

std::set<Person,decltype(cmp)> coll(cmp);
```

因为你需要 lambda 的类型来声明 set，所以必须使用 decltype（参见 **第 3.1.11 节，第 32 页**），它会产生 lambda 对象的类型，例如 **cmp**。请注意，你还必须将 lambda 对象传递给 **coll** 的构造函数；否则，**coll** 将为传递的排序标准调用默认构造函数，而根据规则 lambda 没有默认构造函数 11 因此，对于排序标准，定义函数对象的类可能仍然更直观。

lambda 的另一个问题是，它们不能在多次调用 lambda 之间保留内部状态。如果你需要这样的状态，必须在外部作用域中声明一个对象或变量，并通过带有捕获的引用传递将其传入 lambda。相比之下，函数对象允许你封装内部状态（有关更多详细信息和示例，参见第 10.3.2 节，第 500 页）。

尽管如此，你也可以使用 lambda 来指定无序容器的哈希函数和/或等价标准。有关示例，参见第 7.9.7 节，第 379 页。

## 6.10 函数对象

算法的函数参数不必是函数。如同 lambda 所示，函数参数可以是表现得像函数的对象。这样的对象称为 *函数对象* 或 *仿函数*。12 与使用 lambda 相比，你可以将函数对象定义为提供 *函数调用运算符* 的类的对象。在 C++11 之前也可以这样做。

### 6.10.1 函数对象的定义

函数对象是泛型编程和纯抽象概念威力的另一个例子。你可以说，任何 *表现得* 像函数的东西 *就是* 函数。因此，如果你定义一个表现得像函数的对象，它就可以像函数一样使用。

那么，函数的行为是什么？函数行为是你可以使用圆括号并传递参数来调用的东西。例如：

```
function(arg1, arg2);    // a function call
```

如果你希望对象以这种方式表现，你就必须使它们可以使用圆括号并传递参数来“调用”。是的，这是可能的（在 C++ 中，很少有不可能的事情）。你所要做的就是使用适当的参数类型定义 operator()：

```cpp
class X {
    public:
        // define “function call” operator:
        return-value  operator()  (arguments) const;
        ...
};
```

现在你可以使用此类的对象来表现得像一个可调用的函数：

```cpp
X fo;
...
fo(arg1,arg2); // call operator() for function object fo
```

该调用等效于：

```cpp
fo.operator()(arg1,arg2); // call operator() for function object fo
```

以下是一个完整示例。这是前一个示例（参见第 6.8.1 节，第 224 页）的函数对象版本，该示例使用普通函数完成了相同的操作：

```cpp
// stl/foreach2.cpp

#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

// simple function object that prints the passed argument
class PrintInt {
public:
    void operator() (int elem) const {
        cout << elem << ' ';
    }
};

int main()
{
    vector<int> coll;

    // insert elements from 1 to 9
    for (int i=1; i<=9; ++i) {
        coll.push_back(i);
    }

    // print all elements
    for_each (coll.begin(), coll.end(), // range
              PrintInt());              // operation
    cout << endl;
}
```

类 PrintInt 定义了可以使用 int 参数调用 operator() 的对象。表达式

```
PrintInt()
```

在语句

```cpp
for_each (coll.cbegin(), coll.end(),
           PrintInt());
```

中创建此类的一个临时对象，该对象作为参数传递给 for_each() 算法。for_each() 算法的编写如下：

```cpp
namespace std {
template <typename Operation>
Operation for_each (Iterator act, Iterator end, Operation op)
{
    while (act != end) { // as long as not reached the end
        op(*act); // call op() for actual element
        ++act; // move iterator to the next element
    }
    return op;
}
}
```

for_each() 使用临时函数对象 op 对每个元素 act 调用 op(*act)。如果 op 是普通函数，for_each() 只需以 *act 作为参数调用它。如果 op 是函数对象，for_each() 则以 *act 作为参数调用其 operator()。因此，在此示例程序中，for_each() 调用：

```
PrintInt::operator() (*act)
```

你可能在想这一切有什么用。你甚至可能觉得函数对象看起来奇怪、令人不快或毫无意义。诚然，它们确实使代码复杂化。然而，函数对象不仅仅是函数，并且它们有一些优势：

- 函数对象是“有状态的函数”：表现得像指针的对象是智能指针。表现得像函数的对象同样如此：它们可以是“智能函数”，因为它们可能拥有 operator() 之外的能力。函数对象可能有其他成员函数和属性。这意味着函数对象具有状态。事实上，同一功能由同一类型的两个不同函数对象表示时，可能同时具有不同的状态。普通函数不可能做到这一点。函数对象的另一个优势是，你可以在使用/调用它们之前在运行时对其进行初始化。

- 每个函数对象都有自己的类型。普通函数只有在签名不同时才具有不同的类型。然而，即使签名相同，函数对象也可以具有不同的类型。事实上，函数对象定义的每种函数行为都有自己的类型。这对使用模板进行泛型编程是一项重大改进，因为你可以将函数行为作为模板参数传递。这样做使不同类型的容器能够使用同一种函数对象作为排序标准，确保你不会分配、合并或比较具有不同排序标准的集合。你甚至可以设计函数对象的层次结构，以便例如拥有一个通用标准的不同特殊类型。

- 函数对象通常比普通函数更快。模板的概念通常允许更好的优化，因为更多细节在编译时确定。因此，传递函数对象而不是普通函数通常会带来更好的性能。

