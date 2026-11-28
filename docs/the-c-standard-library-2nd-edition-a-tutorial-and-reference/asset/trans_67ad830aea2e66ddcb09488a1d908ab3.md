

在本小节的其余部分，我将展示一些示例，演示函数对象如何比普通函数更“智能”。第 10 章仅涉及函数对象，提供了更多示例和细节。特别是，第 10 章展示了如何从将函数行为作为模板参数传递的能力中受益。

假设你想向集合中的所有元素添加某个值。如果在编译时知道要添加的值，可以使用普通函数：

```
void add10 (int& elem)
{
    elem += 10;
}
```

```
void f1()
{
    vector<int> coll;
    ...
    for_each (coll.begin(), coll.end(), // range
              add10); // operation
}
```

如果需要在编译时已知的不同值，可以改用模板：

```
template <int theValue>
void add (int& elem)
{
    elem += theValue;
}
```

```
void f1()
{
    vector<int> coll;
    ...
    for_each (coll.begin(), coll.end(), // range
              add<10>); // operation
}
```

如果在运行时处理要添加的值，事情就会变得复杂。你必须在函数被调用之前将该值传递给函数。这通常会导致一个全局变量，该变量既由调用算法的函数使用，也由算法调用以添加该值的函数使用。这种风格很混乱。

如果你需要两次这样的函数，分别添加两个不同的值，并且这两个值都在运行时处理，那么你无法用一个普通函数实现这一点。你必须传递一个标记或编写两个不同的函数。你是否曾经因为函数有一个静态变量来保持其状态而复制过函数定义，同时又需要同一个函数的另一个状态？这正是同一类问题。

使用函数对象，你可以编写一个更“智能”的函数，使其以所需的方式行为。因为它可能具有状态，所以对象可以由正确的值初始化。这是一个完整的示例：¹³

```
// stl/add1.cpp

#include <list>
#include <algorithm>
#include <iostream>
#include "print.hpp"
using namespace std;

// function object that adds the value with which it is initialized
class AddValue {
private:
    int theValue;     // the value to add
public:
    // constructor initializes the value to add
    AddValue(int v) : theValue(v) {
    }

    // the “function call” for the element adds the value
    void operator() (int& elem) const {
        elem += theValue;
    }
};

int main()
{
    list<int> coll;

    // insert elements from 1 to 9
    for (int i=1; i<=9; ++i) {
        coll.push_back(i);
    }

    PRINT_ELEMENTS(coll,"initialized:		");

    // add value 10 to each element
    for_each (coll.begin(), coll.end(), // range
              AddValue(10)); // operation

    PRINT_ELEMENTS(coll,"after adding 10: ");

    // add value of first element to each element
    for_each (coll.begin(), coll.end(), // range
              AddValue(*coll.begin())); // operation

    PRINT_ELEMENTS(coll,"after adding first element: ");
}
```

¹³ 辅助函数 **PRINT_ELEMENTS()** 在 **第 6.6 节，第 216 页** 中介绍。

初始化后，集合包含 1 到 9 的值：
initialized: 1 2 3 4 5 6 7 8 9

第一次调用 `for_each` 将 10 添加到每个值：

```
for_each (coll.begin(), coll.end(), // range
          AddValue(10)); // operation
```

在这里，表达式 `AddValue(10)` 创建一个类型为 `AddValue` 的对象，该对象用值 10 进行初始化。`AddValue` 的构造函数将此值存储为成员 `theValue`。在 `for_each` 内部，对 `coll` 的每个元素调用 "()"。同样，这是对传递的临时函数对象（类型为 `AddValue`）的 operator `()` 调用。实际元素作为参数传递。函数对象将其值 10 添加到每个元素。然后元素具有以下值：
添加 10 后：11 12 13 14 15 16 17 18 19

第二次调用 `for_each` 使用相同的功能，将第一个元素的值添加到每个元素。此调用使用集合的第一个元素初始化类型为 `AddValue` 的临时函数对象：
`AddValue(*coll.begin())`

输出则如下：
添加第一个元素后：22 23 24 25 26 27 28 29 30

有关此示例的修改版本，请参见 **第 11.4 节，第 520 页**，其中 `AddValue` 函数对象类型是要添加的值的类型的模板。

使用此技术，两个不同的函数对象可以解决同一个函数同时具有两个状态的问题。例如，你可以简单地声明两个函数对象并独立使用它们：

AddValue addx(x); // 添加值 x 的函数对象
AddValue addy(y); // 添加值 y 的函数对象

```
for_each (coll.begin(), coll.end(), // add value x to each element
          addx);
...
for_each (coll.begin(), coll.end(), // add value y to each element
          addy);
...
for_each (coll.begin(), coll.end(), // add value x to each element
          addx);
```

同样，你可以提供额外的成员函数来查询或更改函数对象在其生命周期内的状态。请参见第 10.1.3 节，第 482 页，以获取示例。

请注意，对于某些算法，C++ 标准库未指定函数对象对每个元素被调用的次数，且可能会将函数对象的不同副本传递给元素。如果将函数对象用作谓词，这可能会产生一些不良后果。第 10.1.4 节，第 483 页，介绍了此问题。

## 6.10.2 预定义函数对象

C++ 标准库包含几个预定义函数对象，用于涵盖基本操作。使用它们，在多种情况下无需编写自己的函数对象。典型示例是用作排序条件的函数对象。operator < 的默认排序条件是预定义排序条件 less<>。因此，如果你声明

```
set<int> coll;
```

它将展开为

```
set<int, less<int> > coll;        // sort elements with <
```

从此，可以轻松按相反顺序对元素进行排序：

```
set<int, greater<int> > coll;     // sort elements with >
```

应用预定义函数对象的另一个地方是算法。请考虑以下示例：

```
// stl/fo1.cpp
#include <deque>
#include <algorithm>
#include <functional>
#include <iostream>
#include "print.hpp"
using namespace std;

int main()
{
    deque<int> coll = { 1, 2, 3, 5, 7, 11, 13, 17, 19 };
    PRINT_ELEMENTS(coll, "initialized: ");
    // negate all values in coll
    transform (coll.cbegin(), coll.cend(), // source
               coll.begin(), // destination
               negate<int>()); // operation
    PRINT_ELEMENTS(coll, "negated: ");

    // square all values in coll
    transform (coll.cbegin(), coll.cend(), // first source
               coll.cbegin(), // second source
               coll.begin(), // destination
               multiplies<int>()); // operation
    PRINT_ELEMENTS(coll, "squared: ");
}
```

首先，包含预定义函数对象的头文件：<functional>

```
#include <functional>
```

然后，使用两个预定义函数对象对 coll 中的元素求反和求平方。在

```
transform (coll.cbegin(), coll.cend(), // source
           coll.begin(), // destination
           negate<int>()); // operation
```

表达式 `negate<int>()` 创建预定义类模板 `negate<>` 的一个函数对象，该对象仅返回其调用的 int 类型元素的否定值。`transform()` 算法使用该操作将第一个集合的所有元素转换为第二个集合。如果源和目标相同（如本例所示），则返回的否定元素会覆盖自身。因此，该语句对集合中的每个元素求反。

同样，函数对象 `multiplies` 用于对 coll 中的所有元素求平方：

```
transform (coll.cbegin(), coll.cend(), // first source
           coll.cbegin(), // second source
           coll.begin(), // destination
           multiplies<int>()); // operation
```

在这里，`transform()` 算法的另一种形式使用指定操作组合两个集合的元素，并将结果元素写入第三个集合。同样，所有集合都相同，因此每个元素都乘以其自身，结果会覆盖旧值。

因此，程序的输出如下：

```
initialized: 1 2 3 5 7 11 13 17 19
negated: -1 -2 -3 -5 -7 -11 -13 -17 -19
squared: 1 4 9 25 49 121 169 289 361
```

